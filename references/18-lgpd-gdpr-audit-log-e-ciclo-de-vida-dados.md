# LGPD/GDPR Técnico, Audit Log Imutável e Ciclo de Vida de Dados

## 1. Audit Log Imutável (Append-Only)

Crie uma tabela dedicada `audit_logs` separada dos logs de aplicação com `org_id`, `actor_type` (`user`, `api_key`, `system`, `scim`), `actor_id`, `impersonator_id`, `action`, `resource_type`, `resource_id`, `metadata` (diff sanitizado sem senhas ou tokens), `ip_address`, `request_id` e `created_at`. Revogue `UPDATE`/`DELETE` da role da aplicação, particione por mês para arquivamento frio e proteja com trigger no banco:

```sql
CREATE OR REPLACE FUNCTION deny_audit_mutation() RETURNS trigger AS $$
BEGIN
  RAISE EXCEPTION 'audit_logs is append-only';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_no_mutate
BEFORE UPDATE OR DELETE ON audit_logs
FOR EACH ROW EXECUTE FUNCTION deny_audit_mutation();
```

## 2. Consentimento Versionado

Nunca reduza consentimento a um boolean `accepted_terms = true`. Mantenha uma tabela append-only `user_consents (user_id, purpose, policy_version, granted boolean, source, ip_address, user_agent, created_at)`. Toda revogação grava nova linha com `granted = false`, preservando prova jurídica do histórico completo.

## 3. Direito ao Esquecimento vs. Integridade Fiscal

Na LGPD (Art. 16) e GDPR (Art. 17), obrigações legais e fiscais prevalecem sobre exclusão física de faturas, notas fiscais e ledger contábil (guarda típica de 5 anos no Brasil).

- **Padrão Tombstone + Anonimização:**
  1. Em vez de `DELETE FROM users` (que quebra FKs financeiras e auditoria), substitua PII por valores irreversíveis (`email = 'deleted_' || id || '@anon.invalid'`, `name = 'Usuário Removido'`, `phone = NULL`, `cpf_cnpj = NULL`, `password_hash = NULL`, `anonymized_at = NOW()`).
  2. Revogue imediatamente sessões, tokens OAuth, `device_tokens` de push e API keys pessoais.
  3. Publique `user.anonymized` via Outbox (`16`) para remover documentos do Meilisearch/Typesense, limpar caches Redis e cancelar agendamentos futuros.
  4. Mantenha snapshots fiscais estritamente isolados em `fiscal_documents` com acesso restrito e TTL legal, sem reutilização para analytics ou marketing.
  5. Mascare CPF, e-mail e telefone no logger estruturado para não reter PII em texto puro nos arquivos de log.

## 4. Portabilidade (DSAR) e Retenção em Lotes

- **DSAR (Exportação do Titular):** exija reautenticação recente, enfileire job assíncrono que coleta apenas dados do titular (nunca dados de terceiros da mesma org), entregue ZIP com JSON estruturado + anexos próprios via presigned URL temporária e grave evento no Audit Log.
- **Retenção automatizada:** mantenha matriz de TTL por categoria (ex.: logs de webhook 30d, exports 7d, sessões expiradas 30d, contas soft-deleted 30d, fiscal 5 anos) e execute purge em lotes pequenos (`DELETE FROM ... WHERE id IN (SELECT id FROM ... WHERE expires_at < NOW() LIMIT 1000)`) para evitar locks longos.

## 5. Soft Delete vs. Hard Delete

- **Hard Delete:** use para dados técnicos efêmeros sem valor histórico ou referência fiscal (sessões expiradas, convites vencidos, cache, rate-limit buckets).
- **Soft Delete (`deleted_at timestamptz`):** use para entidades de negócio com histórico, faturamento ou lixeira (organizações, projetos, faturas, usuários antes da anonimização), definindo janela finita de retenção para purge/anonimização definitiva.
- **Armadilha de `UNIQUE` com Soft Delete:** nunca use `UNIQUE(org_id, slug)` puro (impede recriar o slug após exclusão); use sempre **índice único parcial:**

```sql
CREATE UNIQUE INDEX uq_projects_org_slug_active
ON projects (org_id, slug)
WHERE deleted_at IS NULL;
```
