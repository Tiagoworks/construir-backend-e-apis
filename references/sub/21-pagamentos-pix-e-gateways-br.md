# Pagamentos Brasil: Pix, Pix Automático e Gateways BR

Aplique estas regras quando cobrar via **Pix**, **boleto**, **parcelamento nacional** ou integrar **Mercado Pago**, **PagBank**, **Pagar.me**, **Asaas** ou **AbacatePay**. Para Stripe/PayPal e a receita completa em código de webhook, consulte `../06-pagamentos-stripe-e-paypal.md`.

## 1. Regras Universais de Pix e Billing BR

- **Fonte da verdade no servidor:** nunca libere plano, pedido ou acesso pelo retorno visual do QR Code ou URL de sucesso. Libere somente após webhook verificado sobre `rawBody` ou reconsulta autoritativa na API do gateway.
- **Idempotência dupla:** persista `webhook_events` com `UNIQUE (provider, event_id)` **e** valide a transição de estado da entidade (`pending -> paid -> refunded`), porque reenvios manuais no painel de alguns gateways geram novo `event_id`.
- **Valores em centavos e conciliação:** opere valores monetários em inteiros (`amount_cents`) para evitar erro de ponto flutuante e mantenha job diário de reconciliação para curar webhooks perdidos ou cobranças Pix expiradas.

## 2. Mercado Pago (E-commerce, Pix e Orders API)

- **Assinatura `x-signature` + `x-request-id`:** extraia `ts` e `v1` de `x-signature`, converta `data.id` alfanumérico para minúsculas (`.toLowerCase()`), monte o manifest `id:<data.id.toLowerCase()>;request-id:<x-request-id>;ts:<ts>;` (omitindo pares ausentes), calcule `HMAC-SHA256(secret, manifest)` em hex e compare com `v1` via `crypto.timingSafeEqual` (retorne `401` se divergir).
- **Ack em 22s e reconsulta obrigatória:** responda `HTTP 200` ou `201` em até **22 segundos** e consulte o estado autoritativo em `GET /v1/payments/{id}` (tópico `payment`) ou `GET /v1/orders/{id}` (tópico `order`) antes de liberar o acesso.

## 3. PagBank / PagSeguro (Parcelamento, Pix e Cartão)

- **Ambientes e autenticação:** Sandbox em `https://sandbox.api.pagseguro.com` e Produção em `https://api.pagseguro.com` com `Authorization: Bearer <TOKEN>`.
- **Assinatura assimétrica ECDSA + SHA-256:** o PagBank substituiu o modelo antigo (`x-authenticity-token`) pela validação com **chave pública ECDSA + SHA-256** no header **`x-payload-signature`** (consulte/renove a chave pública via `PUT /public-keys` com `{"type": "webhook"}`). Durante rotação, `x-payload-signature` pode trazer múltiplas assinaturas; valide contra todas e rejeite ausentes ou inválidas.

## 4. Pagar.me / Stone (Core API v5 e Split de Marketplace)

- **Core API v5 (`https://api.pagar.me/core/v5`):** mesma URL base diferenciando ambiente pelo prefixo da chave (`sk_test_...` vs `sk_live_...`) em HTTP Basic Auth. Indicado para split nativo de marketplace, 3DS 2.0, Pix, cartão e boleto.
- **Idempotência e Webhooks:** envie **`Idempotency-Key`** em pedidos, cobranças e transferências. Valide o webhook sobre `rawBody`, garanta `UNIQUE (provider, event_id)` e reconsulte o pedido na API v5 em transições críticas.

## 5. Asaas (SaaS BR, Pix Automático, Boleto e NF-e)

- **Ambientes e headers:** Sandbox `https://api-sandbox.asaas.com/v3` e Produção `https://api.asaas.com/v3` (chaves independentes). Envie sempre `access_token`, `Content-Type: application/json` e **`User-Agent`** identificando a aplicação.
- **Webhook, `HTTP 200` estrito e regra das 15 falhas:** cadastre `authToken` exclusivo (nunca reutilize a API Key) e valide `asaas-access-token` em tempo constante. Responda **`HTTP 200`** estritamente (`201`/`204`/`3xx`/`4xx`/`5xx` e timeouts disparam retry). Após **15 falhas consecutivas**, o Asaas pausa a fila do webhook (retendo eventos por 14 dias; retomada exige reativação manual).
- **Allowlist de IPs no WAF/Cloudflare:** libere os 4 IPs oficiais de produção do Asaas (`52.67.12.206`, `18.230.8.159`, `54.94.136.112` e `54.94.183.101`) para evitar `403 Forbidden`.
- **Pix avulso e Pix Automático:** avulso via `POST /v3/payments` (`billingType: "PIX"`) + `GET /v3/payments/{id}/pixQrCode`. Recorrência via **Pix Automático** (`POST /v3/pix/automatic/authorizations`, acompanhando ativação `ACTIVE` por webhook; assinaturas em `POST /v3/subscriptions` já ofertam Pix Automático por padrão salvo `pixAutomaticAuthorizationMode: "DISABLED"`).

## 6. AbacatePay (API v2 e Pix Transparente Indie/Micro-SaaS)

- **Autenticação e Pix v2:** use `Authorization: Bearer <token>` em `https://api.abacatepay.com/v2` (`abc_dev_...` vs produção). Crie Pix transparente em `POST /v2/transparents/create` (`{"method": "PIX", "data": {"amount": 10000}}` em centavos; retorna `brCode` e `brCodeBase64`) e simule em teste com `POST /v2/transparents/simulate-payment`.
- **Validação dupla de webhook e dupla idempotência:** responda `2xx` em até 30s (`410 Gone` desativa o webhook). Valide em tempo constante: (1) header `X-Webhook-Secret` (prefira ao query param para não vazar em logs) e (2) `X-Webhook-Signature` (Base64 de `HMAC-SHA256` sobre o `rawBody` com a chave pública fixa da AbacatePay). Aplique idempotência pelo `id` do evento (`log_...`) e pelo ID da entidade (atenção a reenvios manuais, `isUpSell: true` e `checkout.completed` de assinaturas).

## 7. Checklist Antes de Produção

- [ ] Assinatura/token do gateway validado em tempo constante sobre `rawBody` e sem `403` no WAF (IPs do Asaas liberados).
- [ ] Idempotência dupla (`event_id` + estado da cobrança) e ACK rápido (`HTTP 200` estrito no Asaas; até 22s no Mercado Pago).
- [ ] Job de reconciliação diária para cobranças Pix pendentes/expiradas e estornos.
