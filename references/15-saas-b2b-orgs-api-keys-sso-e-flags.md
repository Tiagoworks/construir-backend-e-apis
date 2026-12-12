# SaaS B2B: Organizações, API Keys, SSO/SCIM, Quotas e Feature Flags

Aplique estas regras na camada B2B/enterprise (**workspaces/organizações, convites, API keys de clientes, SSO SAML/OIDC, SCIM 2.0, entitlements/quotas, feature flags e impersonation de suporte**). Para auth base, JWT e RLS, use `02` e `03`.

## 1. Organizações, Convites e Troca de Workspace

- **Modelo multi-tenant limpo:** separe `users` (identidade global), `organizations` (tenant) e `org_memberships` (`UNIQUE(org_id, user_id)`, `role`, `status`).
- **Convites seguros:** salve apenas `token_hash` (SHA-256) no banco, `email` normalizado em lowercase, `role`, `expires_at` (ex.: 72h) e `accepted_at`. Ao aceitar, valide em transação que o convite está válido e marque `accepted_at` atomicamente para impedir reuso.
- **Troca de organização sem vazamento:** guarde `active_org_id` na sessão server-side ou receba via header `X-Org-Id` / rota `/orgs/:orgId/...`. Revalide em toda requisição (ou cache curto invalidado na revogação) que a `membership` segue ativa; nunca confie apenas em `org_id` gravado em JWT de longa duração.

## 2. API Keys de Clientes (`sk_live_...`)

- **Formato e armazenamento:** gere `sk_live_<prefix8>_<secret32>` (e `sk_test_...` para sandbox) e exiba a chave completa **uma única vez** na criação. Armazene `key_prefix` (lookup/UI), `key_hash` (`SHA-256` em `bytea UNIQUE`), `scopes text[]`, `expires_at` e `revoked_at`.
- **Validação e escala:** compare o hash com `crypto.timingSafeEqual`. Atualize `last_used_at` em batch/debounce via Redis (ex.: a cada 5 min) para não gerar contenção de escrita no Postgres a cada request.
- **Rotação sem downtime:** suporte até 2 chaves ativas simultâneas por integração ou janela `grace_expires_at` na chave antiga durante a migração.

```sql
CREATE TABLE api_keys (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id uuid NOT NULL REFERENCES organizations(id),
  name text NOT NULL,
  key_prefix text NOT NULL,
  key_hash bytea NOT NULL UNIQUE,
  scopes text[] NOT NULL DEFAULT '{}',
  last_used_at timestamptz,
  expires_at timestamptz,
  revoked_at timestamptz,
  created_by uuid NOT NULL REFERENCES users(id),
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_api_keys_org_active ON api_keys (org_id) WHERE revoked_at IS NULL;
```

## 3. SSO Enterprise (SAML 2.0 / OIDC) e SCIM 2.0

- **Verificação obrigatória de domínio:** exija registro DNS TXT (`_saas-verify.empresa.com`) antes de ativar `enforce_sso` para o domínio, bloqueando sequestro de contas de terceiros.
- **SAML/OIDC:** valide `Issuer`, `Audience`, `InResponseTo`, assinatura XML (protegendo contra *XML Signature Wrapping*) e `NotOnOrAfter`. Restrinja JIT provisioning a domínios verificados e nunca promova automaticamente a `owner` sem mapeamento explícito de grupos.
- **SCIM 2.0:** exponha `/scim/v2/Users` e `/scim/v2/Groups` com bearer token dedicado por org (armazenado em hash). Ao receber `PATCH` com `active: false`, revogue sessões, desative a membership e invalide API keys pessoais imediatamente.

## 4. Entitlements, Quotas, Feature Flags e Impersonation

- **Entitlements desacoplados do nome do plano:** resolva capacidades via `(plan_id + org_overrides) -> { max_seats, ai_credits_monthly, sso_enabled }` em vez de espalhar `if (plan === 'pro')`. Controle consumo concorrente atomicamente com `UPDATE org_usage SET used = used + $1 WHERE org_id = $2 AND period = $3 AND used + $1 <= quota_limit RETURNING used`.
- **Feature Flags determinísticas:** avalie no servidor usando `crc32(flag_key + ":" + org_id) % 100 < rollout_pct`, com precedência `kill_switch > org_override > rollout_pct > default` e invalidação via pub/sub Redis.
- **Impersonation para suporte:** exija permissão interna explícita + motivo obrigatório (`reason`), emita sessão curta (15 a 30 min) somente leitura por padrão, bloqueie ações destrutivas/billing/troca de senha e registre `impersonator_id` em todo evento de Audit Log.

## Checklist Mínimo

- [ ] Contexto de org validado em toda rota por `memberships` (nunca confiando em `org_id` solto do cliente).
- [ ] API keys salvas apenas em hash com prefixo/escopo e quotas atualizadas atomicamente (`used + $1 <= quota_limit`).
- [ ] Domínio SSO verificado via DNS TXT antes de `enforce_sso` e `impersonator_id` gravado no Audit Log.
