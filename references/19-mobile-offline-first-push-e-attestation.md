# Backend para Apps Mobile Nativos (Offline-First, Push, Deep Links e Atestação)

## 1. Sync Offline-First (Delta Sync, Tombstones e Conflitos)

- **Nunca use `WHERE updated_at > $cursor` como cursor de pull:** *clock skew* e commits fora de ordem no MVCC do Postgres fazem registros sumirem da sincronização. Use cursor monotônico (`sync_seq BIGINT`) com exclusão lógica obrigatória (*tombstone* via `deleted_at`) e tabela `sync_mutations_log (tenant_id, mutation_id)` para idempotência de push com UUIDv7 gerado no cliente.
- **Retenção de Tombstones e Full Resync:** mantenha `deleted_at` por janela fixa (ex.: 60 dias) e registre `oldest_valid_sync_seq` após o expurgo. Se o cliente pedir `cursor < oldest_valid_sync_seq`, retorne `410 Gone` com `{"action": "full_resync"}` para o app reconstruir o SQLite local.
- **Estratégia de resolução de conflitos:**
  - **LWW com HLC (Hybrid Logical Clock):** preferências e registros de dono único (nunca confie no relógio puro do aparelho).
  - **Merge por campo (`field_clocks` JSONB):** formulários e checklists editados em campo (só gera `conflict` se a mesma chave mudou nos dois lados).
  - **Versionamento otimista (`WHERE version = $base_version`):** fluxos financeiros ou de aprovação.
  - **Engines dedicadas:** **PowerSync** (sync bidirecional Postgres <-> SQLite com Sync Rules), **ElectricSQL** (*read-path shapes* via Logical Replication) ou **Yjs/Automerge** (CRDT para edição colaborativa).

## 2. Push Notifications (FCM HTTP v1 e APNs HTTP/2)

Para preferências multi-canal, `quiet_hours` e inbox unificada, combine com `16-webhooks-saida-e-notificacoes-multicanal.md`.

- **Tabela `device_push_tokens`:** armazene `(user_id, device_id, platform, push_token UNIQUE, app_build, is_active)`. Em troca de conta no mesmo aparelho, faça `UPSERT` transferindo `user_id`; no logout, remova o vínculo.
- **Limpeza imediata de tokens mortos:** ao receber `UNREGISTERED` / `NotRegistered` (FCM) ou `410 Gone` / `BadDeviceToken` (APNs), marque `is_active = FALSE` imediatamente sem re-enfileirar.
- **Collapse keys e Silent Push:** use `android.collapse_key` / `apns-collapse-id` para notificações substituíveis. Para sync silencioso em background, envie no iOS `apns-push-type: background`, `apns-priority: 5` e `aps: { "content-available": 1 }`; no Android envie apenas bloco `data` com prioridade `normal` (reserve `high` para chamadas e alertas críticos). Envie sempre `data.deep_link` como URI HTTPS canônica.

## 3. App Links (Android) e Universal Links (iOS)

Sirva ambos na raiz do domínio principal sobre **HTTPS**, retornando **`200 OK` sem redirects `301`/`302`**, `Content-Type: application/json` e sem bloqueio de WAF/Bot Fight Mode:
- **Android (`/.well-known/assetlinks.json`):** use o SHA-256 da chave de **Google Play App Signing** em produção (não a chave de upload local).
- **iOS (`/.well-known/apple-app-site-association`, sem `.json`):** declare `appIDs: ["TEAMID.com.empresa.app"]` e exclua `/api/*` e `/admin/*` nos `components`.

## 4. Versionamento de API e Forced Update

- Exija os headers `X-App-Platform`, `X-App-Version` e **`X-App-Build` (inteiro monotônico)**; sempre compare versões pelo número de build inteiro, nunca por string SemVer.
- Exponha `GET /v1/app/config?platform=...&build=...` retornando `min_supported_build`, `recommended_build`, `force_update`, `maintenance_mode` e `store_url`.
- No middleware global, se `X-App-Build < min_supported_build`, responda **`426 Upgrade Required`** em RFC 9457 com `store_url`. Use headers `Deprecation` e `Sunset` para rotas em descomissionamento.

## 5. Upload Resiliente (S3/R2 Multipart e Protocolo `tus`)

Acima de 5 MB ou em 4G instável, presigned PUT único falha e reinicia do zero:
- **S3/R2 Multipart:** `POST /uploads/multipart/init` -> `POST /.../part-url` (partes >= 5 MB exceto a última) -> `POST /.../complete` + validação assíncrona de magic bytes. Configure regra de lifecycle **`AbortIncompleteMultipartUpload` (2 dias)** no bucket para evitar custo eterno de fragmentos órfãos.
- **Protocolo `tus` v1.0.0 (`tusd` / `@tus/server`):** preferível para vídeos longos e rede intermitente extrema (`POST` cria -> `HEAD` lê `Upload-Offset` após queda -> `PATCH` retoma com `Upload-Checksum: sha256`).

## 6. Atestação em Backend Próprio e Exclusão de Conta nas Lojas

- **Play Integrity (Android) e App Attest (iOS):** gere challenge único de 32 bytes em Redis (TTL 120s, consumo via `GETDEL`). No Android, valide `requestHash`, `PLAY_RECOGNIZED` e `MEETS_DEVICE_INTEGRITY` (ou `MEETS_STRONG_INTEGRITY` em finanças). No iOS, valide a cadeia de certificados CBOR no registro e exija `assertion.sign_count > stored.sign_count` nas requisições sensíveis. Lance primeiro em `enforce: false` para medir falsos positivos.
- **Exclusão de conta (Apple 5.1.1(v) e Google Play):** ofereça exclusão in-app **e** página web pública (para quem desinstalou o app). Exija reautenticação recente, chame obrigatoriamente **`POST https://appleid.apple.com/auth/revoke`** se o usuário entrou com Sign in with Apple (motivo comum de rejeição na App Store), revogue sessões/push tokens e anonimize PII preservando registros fiscais obrigatórios (`18`).
