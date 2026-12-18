# Pagamentos Internacionais: Stripe, PayPal e Webhooks

Trate todo fluxo de billing de forma defensiva contra falhas de rede, reenvio de eventos e fechamento precoce do navegador. Para gateways brasileiros e Pix (Mercado Pago, PagBank, Pagar.me, Asaas e AbacatePay), carregue `sub/21-pagamentos-pix-e-gateways-br.md`.

## 1. Padrões Universais de Billing Seguro

- **Fonte da verdade no servidor:** nunca libere plano, crédito ou acesso com base na URL de retorno (`/sucesso?paid=true`) ou estado do frontend. Libere acesso somente após confirmação autenticada via webhook ou consulta direta à API do provedor no backend.
- **Máquina de estados explícita:** modele assinaturas entre `pending`, `active`, `past_due`, `canceled` e `refunded`, bloqueando transições inválidas fora de ordem comparando timestamps ou versão do evento.
- **Entidades desacopladas e reconciliação:** salve `provider_customer_id`, `provider_subscription_id` e `provider_payment_id` indexados, desacoplados das regras internas de permissão (`entitlements`), e rode job diário reconciliando assinaturas ativas e cobranças pendentes contra a API do gateway.

## 2. Segurança, Idempotência e Receita de Webhook

- **Verificação criptográfica no `rawBody`:** leia o corpo bruto antes de qualquer `JSON.parse()` ou middleware global (`express.json()`), valide `bufA.length === bufB.length` (evita `RangeError` / `500`) e compare com `crypto.timingSafeEqual`. Isente a rota de CSRF.
- **Anti-replay e idempotência com Transactional Outbox:** rejeite timestamps fora da janela de 300s (mantendo NTP ativo). Crie `webhook_events` com `UNIQUE (provider, event_id)` e status `pending -> processed` gravado atomicamente antes de responder `200`. Em duplicidade, responda `200` sem reprocessar; em falha de persistência no banco, retorne `5xx` para o gateway retentar. Um worker outbox dedicado faz polling de `webhook_events WHERE status = 'pending'` com `FOR UPDATE SKIP LOCKED` (impedindo perda silenciosa caso a fila caia após o `INSERT`).

```ts
// Exemplo genérico HMAC hex; para Stripe use stripe.webhooks.constructEvent(rawBody, sigHeader, secret)
export async function handleWebhook(provider: string, rawBody: Buffer, sigHeader: string, secret: string) {
  const expected = crypto.createHmac("sha256", secret).update(rawBody).digest();
  const received = Buffer.from(sigHeader, "hex");
  if (expected.length !== received.length || !crypto.timingSafeEqual(expected, received)) {
    return { status: 401 };
  }
  const event = JSON.parse(rawBody.toString("utf8"));
  const inserted = await db.query(
    `INSERT INTO webhook_events (provider, event_id, payload, status)
     VALUES ($1, $2, $3, 'pending')
     ON CONFLICT (provider, event_id) DO NOTHING RETURNING id`,
    [provider, event.id, event]
  );
  if (inserted.rowCount === 0) return { status: 200 };
  // Outbox real: worker faz polling de status = 'pending' com FOR UPDATE SKIP LOCKED;
  // sinalização best-effort apenas acelera o consumo sem causar perda se a fila falhar.
  queue.enqueue("process-billing-event", { webhookEventId: inserted.rows[0].id }).catch(() => {});
  return { status: 200 };
}
```

## 3. Stripe (Global: Cartão, Checkout, Pix e Assinaturas)

- **General Sandboxes vs Legacy Test Mode:** use **General Sandboxes** (isolados, deletáveis, suporte completo a APIs v1/v2); evite o Test Mode legado porque telas compartilham configuração com live mode.
- **Verificação e testes locais:** use `stripe.webhooks.constructEvent(rawBody, sig, whsec)` (snapshot) ou `parseEventNotification()` (thin events) com tolerância padrão de 300s (**nunca passe `tolerance = 0`**). Teste com `stripe listen --all-snapshot --forward-to localhost:4242/webhooks/stripe`, `stripe trigger checkout.session.completed` e `stripe events resend <evt_id>` (em Connect use `--account=acct_...`, nunca `--stripe-account`).
- **`Idempotency-Key`:** envie UUID v4 (até 255 chars, sem PII) em criações e cobranças. Na API v1, chaves expiram após 24h e salvam respostas `500`; reutilizar a mesma chave com parâmetros diferentes gera erro.
- **Eventos críticos:**
  - **Checkout:** ouça `checkout.session.completed`, `checkout.session.async_payment_succeeded` e `checkout.session.expired` (para liberar estoque).
  - **Subscriptions:** ao receber `invoice.paid`, **recupere a assinatura e confirme `status === 'active'`** antes de estender o acesso (em `2025-03-31.basil+`, leia o ID em `parent.subscription_details.subscription`). Trate `invoice.payment_failed`, `customer.subscription.updated` e `customer.subscription.deleted`.
  - **Customer Portal:** upgrades/downgrades encerram trials imediatamente por padrão (configure `trial_update_behavior: 'continue_trial'` se precisar manter). Nunca use o e-mail de cobrança de `customer.updated` como credencial de login.

## 4. PayPal (Global: Orders API v2 e Carteira Digital)

- **Ambientes, OAuth 2.0 e Orders v2:** Sandbox em `https://api-m.sandbox.paypal.com` e Produção em `https://api-m.paypal.com` (`POST /v1/oauth2/token`). Use **Orders API v2** (`/v2/checkout/orders`, `payment_source` unificado para PayPal, cartões, Apple Pay e Google Pay) enviando `PayPal-Request-Id`. IPN (`notify_url`) foi aposentado na v2; use apenas Webhooks (`CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED`, `PAYMENT.CAPTURE.DENIED`, `PAYMENT.CAPTURE.REFUNDED`).
- **Verificação de Webhooks:** responda `2xx` rápido (em falha, o PayPal retenta até 25 vezes em 3 dias). Prefira **verificação criptográfica local** montando `transmissionId|timeStamp|webhookId|crc32` com os headers `paypal-transmission-id`, `paypal-transmission-time`, `paypal-transmission-sig`, `paypal-cert-url`, `paypal-auth-algo` e `WEBHOOK_ID`; como alternativa (não funciona para mock events), use `POST /v1/notifications/verify-webhook-signature` com o `webhook_event` bruto sem re-serializar.

## 5. Checklist Antes de Produção

- [ ] Assinatura validada sobre `rawBody` com `timingSafeEqual` (ou certificado PayPal) e sem `tolerance = 0`.
- [ ] `webhook_events` com `UNIQUE (provider, event_id)` impedindo processamento duplicado.
- [ ] Resposta HTTP `200` rápida após persistir/enfileirar e job diário de reconciliação agendado.
