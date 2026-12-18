# E-commerce, Marketplace, Estoque Concorrente e Ledger Financeiro

Aplique estas regras em **estoque anti-overselling, reservas com TTL, pricing/cupons idempotentes, split/escrow, chargebacks, estorno parcial, ledger de partidas dobradas e NF-e/NFS-e**. Para gateways e webhooks inbound, use `06` (Stripe/PayPal) ou `21` (Pix e split BR via Pagar.me/Asaas/Mercado Pago).

## 1. Estoque Anti-Overselling e Reserva com TTL

Nunca leia o estoque na aplicação para depois subtrair (TOCTOU clássico em promoções). Mantenha `inventory_items (sku_id, warehouse_id, available_qty CHECK >= 0, reserved_qty CHECK >= 0)` e `inventory_reservations (order_id, sku_id, warehouse_id, qty, status, expires_at, UNIQUE(order_id, sku_id, warehouse_id))`.

- **Item único (alta vazão):**
```sql
UPDATE inventory_items
SET available_qty = available_qty - $1, reserved_qty = reserved_qty + $1, updated_at = NOW()
WHERE sku_id = $2 AND warehouse_id = $3 AND available_qty >= $1
RETURNING available_qty;
```
- **Carrinho com múltiplos SKUs (anti-deadlock):** ordene os `sku_id` em ordem crescente e trave com `SELECT ... FROM inventory_items WHERE warehouse_id = $1 AND sku_id = ANY($2::uuid[]) ORDER BY sku_id ASC FOR UPDATE`, valide todos os itens na mesma transação e crie reservas com `expires_at` alinhado ao TTL do checkout/Pix (ex.: 15 min).
- **Worker de expiração:** rode a cada 60s selecionando lotes expirados com `FOR UPDATE SKIP LOCKED` e devolvendo a soma agrupada para `available_qty`. Se o webhook de pagamento chegar **após** a expiração da reserva, tente re-reservar atomicamente; se esgotou, marque `paid_out_of_stock`, dispare estorno automático e gere alerta operacional.

## 2. Pricing Snapshot, Frete e Cupons Idempotentes

- **Aritmética monetária:** armazene e calcule todos os valores em inteiros de menor unidade (`BIGINT` em centavos); nunca use `FLOAT`/`DOUBLE`.
- **Pricing Snapshot imutável:** congele `items_cents`, `shipping_cents`, `tax_cents`, `discount_cents`, `total_cents` e `quote_expires_at` na criação do checkout; a cobrança no gateway usa exclusivamente `total_cents` do snapshot.
- **Cupons atômicos:** insira em `coupon_redemptions` com `ON CONFLICT (coupon_id, order_id) DO NOTHING` e incremente `redeemed_count` na mesma transação exigindo `is_active = TRUE AND NOW() BETWEEN starts_at AND ends_at AND (max_redemptions IS NULL OR redeemed_count < max_redemptions)`. Para limite por usuário, crie índice único parcial `WHERE status IN ('reserved', 'applied')`.
- **Frete resiliente:** cacheie cotações no Redis (15 a 30 min) com timeout rígido de 2,5s e tabela de contingência para não derrubar o checkout se a transportadora oscilar.

## 3. Split de Marketplace, Escrow, Chargebacks e Estorno Parcial

- **Split e invariante de centavos:** armazene comissões em *basis points* (`platform_fee_bps`, onde `1250` = 12,50%), atribua restos de arredondamento de forma determinística e valide `SUM(seller_net_cents) + platform_fee_cents + gateway_fee_cents == order_total_cents`.
- **Agenda de recebíveis (`payout_schedules`) e regulação (Brasil):** controle estados `pending_hold -> available -> processing -> paid | blocked_dispute | clawback` com `available_at` respeitando prazo de entrega/CDC ou D+30. Prefira split nativo via PSP licenciado (Pagar.me, Asaas, Mercado Pago, Stripe Connect) para evitar custodiar saldo de terceiros sem licença do Banco Central.
- **Chargebacks e disputas:** ao receber webhook de disputa (idempotente por `dispute_id`), mova recebíveis pendentes para `blocked_dispute` ou gere `clawback` para compensação futura se já pagos; colete evidências (rastreio, NF-e, IP/fingerprint) antes do prazo.
- **Estorno parcial:** faça `SELECT captured_cents, refunded_cents FROM payments WHERE id = $1 FOR UPDATE`, valide `refunded_cents + $amount <= captured_cents`, exija `Idempotency-Key` e vincule aos `order_item_id` afetados para estornar proporcionalmente a comissão e o repasse do seller.

## 4. Ledger de Partidas Dobradas (Double-Entry)

Nunca controle saldo de carteira apenas com `UPDATE wallets SET balance = balance + X`. Modele `ledger_accounts` (`asset`, `liability`, `revenue`, `expense`, `allow_negative`), `ledger_account_balances`, `ledger_transactions (idempotency_key UNIQUE)` e `ledger_entries (transaction_id, account_id, direction, amount_cents CHECK > 0)`.

- **Invariantes obrigatórios:** (1) soma zero em toda transação (`SUM(debit) == SUM(credit)` validada por `CONSTRAINT TRIGGER ... DEFERRABLE INITIALLY DEFERRED`); (2) ordene `account_id ASC` antes do `SELECT ... FOR UPDATE` em `ledger_account_balances` para evitar deadlock; (3) revogue `UPDATE`/`DELETE` em `ledger_entries` (correções ocorrem apenas via lançamento de estorno *reversing entry*); (4) rode conciliação diária contra os arquivos de liquidação do gateway.

## 5. Emissão Assíncrona de NF-e e NFS-e

SEFAZ e prefeituras sofrem latência e quedas; nunca emita nota fiscal na rota HTTP ou dentro do webhook de pagamento.

1. Na mesma transação em que o pedido passa para `paid`, insira evento fiscal na tabela Outbox (`16`) e crie `fiscal_documents (order_id, doc_type, idempotency_key UNIQUE, status = 'queued')`.
2. O worker envia ao emissor (Focus NFe, Nuvem Fiscal, TecnoSpeed, eNotas) usando `idempotency_key` determinística (`order_id:NFE:v1`), muda para `processing` e aguarda webhook/polling de autorização.
3. Ao autorizar, baixe XML e DANFE/PDF para bucket privado S3/R2 (guarda legal de 5 anos) e notifique o cliente. Separe erros transitórios (timeout/SEFAZ fora -> retry exponencial) de rejeições fiscais permanentes (NCM/CFOP/CPF inválido -> `rejected` + alerta para correção operacional).

## Checklist Mínimo

- [ ] Estoque reservado atomicamente com TTL e liberação automática por expiração sem overselling.
- [ ] Checkout cobra exclusivamente `total_cents` do pricing snapshot e cupons têm controle de uso idempotente.
- [ ] Ledger de partidas dobradas com soma zero (`SUM(debit) == SUM(credit)`), entradas imutáveis e NF-e emitida em fila.
