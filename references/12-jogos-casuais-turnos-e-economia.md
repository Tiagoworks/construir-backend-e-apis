# Jogos Casuais, Turnos, Economia e Meta-Game

Aplique estas regras em jogos **puzzle, hypercasual, idle/clicker, cartas, xadrez, tabuleiro, estratégia por turnos** e na camada de **contas, cloud save, rankings, anúncios premiados (SSV) e IAP** de qualquer jogo (combine com `13` ou `14` quando houver multiplayer em tempo real).

## 1. Auth Anônimo (Guest) e Upgrade Sem Perda de Progresso

Todo jogo casual/mobile permite jogar em segundos sem tela de login, mas exige vínculo posterior sem perder progresso nem compras.

- **Identidade desacoplada:** separe `players (id UUID PK, shadow_banned BOOLEAN DEFAULT FALSE, created_at)` de `player_identities (id UUID PK, player_id UUID FK, provider TEXT, provider_subject TEXT, UNIQUE(provider, provider_subject))`. Providers: `guest_device`, `google_play_games`, `game_center`, `apple`, `google`, `email`.
- **Upgrade (`POST /auth/link`):**
  1. Valide o token do provedor alvo no servidor (Google Play Games OAuth, assinatura criptográfica do Apple Game Center ou Sign in with Apple/Google) autenticado com o JWT do guest atual.
  2. **Sem conflito (conta alvo nova):** insira o novo registro em `player_identities` apontando para o **mesmo `player_id`** do guest. Nenhum save, inventário ou recibo IAP precisa ser migrado.
  3. **Com conflito (`409 ACCOUNT_CONFLICT`):** a conta alvo já pertence a outro `player_id`. Nunca faça sobrescrita silenciosa. Gere um `conflict_token` (TTL 5 min) e devolva o resumo comparativo dos dois perfis (nível, moedas, última atividade, entitlements IAP) para o jogador escolher entre `KEEP_EXISTING_CLOUD` (transferindo entitlements IAP não consumíveis sem duplicar) ou `REPLACE_CLOUD_WITH_GUEST` (bloqueie ou exija confirmação reforçada se a conta antiga tiver compras pagas).

## 2. Cloud Save Versionado e Anti Time-Skip

- **Optimistic Locking obrigatório:** tabela `player_saves (player_id UUID, slot TEXT, revision BIGINT, schema_version INT, checksum_sha256 CHAR(64), payload BYTEA, updated_at TIMESTAMPTZ, PRIMARY KEY(player_id, slot))`. O cliente envia `base_revision` (ou `If-Match`), `schema_version`, `checksum_sha256` e `payload` (teto ex.: 256 KB):

```sql
UPDATE player_saves
SET revision = revision + 1,
    schema_version = $3,
    checksum_sha256 = $4,
    payload = $5,
    updated_at = NOW()
WHERE player_id = $1 AND slot = $2 AND revision = $6
RETURNING revision, updated_at;
```

- **Separação econômica estrita:** nunca guarde saldo de gemas, moedas premium ou remoção de anúncios dentro do blob do save; a economia vive exclusivamente em `wallet_ledger` e `player_entitlements` no servidor.
- **Resolução de conflito (`409 CONFLICT` com `server_revision` + `server_payload`):**
  - **Puzzle / Hypercasual:** merge monotônico (`max(highest_stage)`, `union(completed_levels)`, `max(stars)`).
  - **Idle / Clicker (anti time-skip):** ignore qualquer `client_timestamp`. Calcule ganhos offline exclusivamente no servidor com `clamp(server_now - last_claimed_at, 0, MAX_OFFLINE_SECONDS) * validated_rate`.
  - **Migração de `schema_version`:** aplique migradores incrementais (`v1 -> v2 -> v3`) sob demanda na leitura/escrita.

## 3. Leaderboards Anti-Cheat, Janelas e Shadowban

- **Redis Sorted Sets por janela:** use chaves `lb:{game}:{mode}:daily:YYYY-MM-DD`, `weekly:YYYY-Www` e `season:{id}`. Insira mantendo apenas o melhor score com `ZADD key GT score player_id`, consulte posição com `ZREVRANK` e faixa ao redor do jogador com `ZREVRANGE key max(0, rank-5) (rank+5) WITHSCORES` (evitando índice negativo no Top 5). Como o Redis usa IEEE 754 float64 (53 bits de mantissa), use `score + (1 - elapsed_s / 1e6)` apenas para scores inteiros até `10^8` em janelas curtas (até ~11 dias); para scores ou janelas maiores, faça o desempate secundário por `achieved_at ASC` em hash/banco.
- **Validação em 3 camadas:**
  1. **Run Token único:** `POST /runs/start` emite `{ run_id, seed, nonce, expires_at }`. No envio do score, valide uso único e `now - started_at >= min_possible_duration_ms(score)`.
  2. **Limites físicos e atestação:** valide pontos/segundo plausíveis e token de integridade (Play Integrity / App Attest).
  3. **Replay Hash assíncrono:** re-simule apenas submissões que entram no Top 100 ou disparam anomalia estatística.
- **Shadowban silencioso:** retornar `403 Cheater` ensina o bot qual limiar falhou. Marque `players.shadow_banned = TRUE`, continue respondendo `200 OK` gravando o score apenas em `lb:{game}:{mode}:shadow:{window}` e exclua contas shadowbanned do job de premiação (que usa `UNIQUE(season_id, player_id)`).

## 4. Monetização Casual: SSV de Anúncios, IAP e Remote Config

- **SSV (Server-Side Verification) de Rewarded Ads:** nunca credite recompensas pelo callback `onUserEarnedReward()` do cliente.
  - **Google AdMob SSV:** cacheie chaves públicas de `https://www.gstatic.com/admob/reward/verifier-keys.json` (TTL 24h + refresh sob demanda para novo `key_id`), extraia a query string bruta sem `&signature=...&key_id=...`, valide a assinatura ECDSA SHA-256, garanta `UNIQUE('admob', transaction_id)` e credite o valor configurado no servidor.
  - **Unity Ads / ironSource LevelPlay / AppLovin MAX:** padronize via adaptador `AdSsvVerifier` validando assinatura HMAC/secret do provedor e `event_id`/`sid` único. No cliente, faça polling curto em `GET /rewards/pending` (ou receba via SSE/WS) após fechar o anúncio.
- **Validação Server-Side de IAP:**
  - **Google Play:** valide `purchaseToken` na Google Play Developer API, chame `acknowledge` (em até 3 dias para evitar estorno automático) ou `consume` no servidor, assine RTDN (Pub/Sub) e consulte `voidedPurchases.list` diariamente.
  - **App Store Server API v2:** verifique o JWS (`signedTransactionInfo` com cadeia `x5c` até Apple Root CA G3), processe App Store Server Notifications V2 (`REFUND`, `REVOKE`, `DID_RENEW`) e responda a `CONSUMPTION_REQUEST`.
  - **Steamworks:** execute `InitTxn` -> confirmação no overlay -> `FinalizeTxn` + polling de `GetReport` para chargebacks.
  - **Idempotência obrigatória:** tabela `iap_transactions` com `UNIQUE(store, store_transaction_id)` e atualização atômica do `wallet_ledger`.
- **Remote Config e A/B Test:** sirva `GET /v1/config` com `ETag` e alocação determinística `sha256(player_id + ":" + experiment_id + ":" + salt) % 10000`, usando *sticky assignment* em testes de preço/economia e *kill switches* para desligar ofertas ou eventos sem publicar nova build.

## 5. Jogos por Turnos Assíncronos (Cartas, Xadrez, Estratégia)

- **Máquina de estados:** `WAITING_OPPONENT -> ACTIVE -> FINISHED | EXPIRED | FORFEITED | DRAW`.
- **Jogada atômica e idempotente:** mantenha `match_moves` com `UNIQUE(match_id, turn_number)` e atualize `matches` atomicamente exigindo `WHERE id = $1 AND status = 'ACTIVE' AND turn_number = $expected AND active_player_id = $player_id`. Em retry de rede com mesmo `idempotency_key`, devolva o resultado salvo.
- **Fog of War / Baralho oculto:** nunca envie o estado completo (mão do oponente, ordem do baralho) ao cliente; aplique `projectStateForPlayer(fullState, playerId)` no servidor antes de responder.
- **Timer de expiração e Push "sua vez":** expire turnos via BullMQ delayed job, worker `FOR UPDATE SKIP LOCKED` ou `ctx.storage.setAlarm()` em Durable Objects. Dispare push FCM/APNs com `collapse_key` / `apns-collapse-id = match_id`, suprimindo o push se o oponente estiver com presença ativa recente (< 30s).

## Checklist Mínimo

- [ ] Save versionado com trava otimista (`WHERE revision = $n`), nunca armazenando saldo premium no blob do save.
- [ ] Leaderboards com `max(0, rank-5)`, run token único e shadowban silencioso fora da premiação.
- [ ] Rewarded Ads validados via SSV e IAPs validados no servidor com `UNIQUE(store, store_transaction_id)`.
