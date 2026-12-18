# Webhooks de Saída e Notificações Multi-Canal

Aplique estas regras em **Transactional Outbox**, **webhooks de saída (outbound) para clientes** e **notificações multi-canal** (Inbox in-app, Push, SMS e WhatsApp). Para webhooks de entrada de gateways de pagamento, use `06` (Stripe/PayPal) ou `21` (Pix/BR); para infra de BullMQ e Resend/SES, use `07`.

## 1. Transactional Outbox (Base Confiável)

Nunca faça chamadas HTTP nem publique no Redis dentro de uma transação SQL esperando consistência. Grave o evento em `outbox_events` na **mesma transação** da mutação de domínio e processe com worker usando `FOR UPDATE SKIP LOCKED`:

```sql
CREATE TABLE outbox_events (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  org_id uuid NOT NULL,
  event_type text NOT NULL,
  dedupe_key text UNIQUE,
  payload jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  processed_at timestamptz
);
CREATE INDEX idx_outbox_pending ON outbox_events (id) WHERE processed_at IS NULL;
```

## 2. Webhooks de Saída (Outbound Webhooks)

- **Assinatura e anti-replay:** envie `X-Webhook-Id` (idempotência do cliente), `X-Webhook-Timestamp` (Unix seconds) e `X-Webhook-Signature` (`v1=<hex>`), calculando `HMAC-SHA256(secret, "${timestamp}.${rawBody}")`.
- **Rotação dupla de segredo:** guarde `secret_encrypted` (KMS) e `previous_secret_encrypted` com `previous_secret_expires_at`. Durante a janela de rotação (ex.: 24h), envie ambas as assinaturas no header (`v1=<nova>,v1=<antiga>`) para migração sem downtime.
- **Proteção anti-SSRF em tempo de entrega:**
  1. Aceite apenas `https://` em produção (bloqueie `http`, credenciais na URL e portas fora de 443).
  2. Resolva DNS antes de conectar, rejeite **todos** os IPs privados/reservados (`0.0.0.0/8`, `127.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `::1`, `fc00::/7`, `fe80::/10` e IPv4-mapped IPv6 `::ffff:0:0/96`, desembrulhando o IPv4 interno antes de validar) e abra o socket diretamente no IP validado (bloqueia DNS rebinding).
  3. Desative redirects (`redirect: 'error'`), fixe timeout curto (5 a 10s) e limite leitura do corpo de resposta a 4 KB para log.
- **Retry e Circuit Breaker por endpoint:** aplique backoff exponencial com jitter (1m, 5m, 30m, 2h, 6h, 12h) apenas para timeout, erro de rede, `429` e `5xx`. Trate demais `4xx` como falha permanente. Após falhas consecutivas prolongadas (ex.: 50 falhas ou 5 dias), marque o endpoint `disabled` e notifique o admin da organização por e-mail.

## 3. Motor de Notificações Multi-Canal

- **Pipeline de roteamento:** evento de domínio -> resolver destinatários -> checar preferências `(user_id, topic, channel)` e `quiet_hours` no timezone do usuário (ignorado apenas em alertas `critical` de segurança/billing) -> deduplicar por `dedupe_key` -> agrupar digest opcional (ex.: janela de 5 min) -> enfileirar por canal.
- **Inbox in-app:** tabela `notifications (id, org_id, user_id, topic, payload, read_at, archived_at, created_at)` paginada por cursor `(created_at, id)` com índice parcial `WHERE read_at IS NULL` para `unread_count` e ping leve via SSE/WebSocket (`08`).
- **WhatsApp (Cloud API oficial vs. Evolution API):** na Cloud API oficial, mensagens iniciadas pela empresa fora da janela de 24h **exigem** template pré-aprovado pela Meta e tratamento dos webhooks de status (`sent`, `delivered`, `read`, `failed`). Em Evolution API (self-hosted), isole em fila com rate limit estrito por instância, backoff em queda de sessão e fallback para e-mail/SMS.
- **SMS (anti-pumping):** restrinja a OTP e alertas críticos, com rate limit por telefone + IP + org e bloqueio de prefixos/países não atendidos contra *SMS Pumping* (toll fraud).
- **Push (roteamento multi-canal):** aplique preferências, `quiet_hours` e digest aqui; para entrega nativa mobile (FCM HTTP v1, APNs, collapse keys, silent push e limpeza de `device_tokens`), carregue `19-mobile-offline-first-push-e-attestation.md`.
