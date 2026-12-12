# PostgreSQL, Supabase e Neon em Produção

## 1. Modelagem e Performance no PostgreSQL

- **Índices obrigatórios em chaves estrangeiras:** o PostgreSQL não cria índice automático em colunas de `FOREIGN KEY`. Crie índices em toda FK consultada em `JOIN`, filtros por pai ou tabelas com `ON DELETE CASCADE` para evitar varreduras completas e locks prolongados.
- **Ordem de colunas em índices compostos:** coloque primeiro as colunas filtradas por igualdade (`=`) com maior seletividade (ex.: `tenant_id`, `status`) e por último a coluna de faixa (`>`, `<`, `BETWEEN`) ou de ordenação (`ORDER BY`). Um índice `(tenant_id, created_at DESC, id DESC)` atende filtro por tenant e ordenação sem sort em memória.
- **Criação sem downtime (`CONCURRENTLY`):** em produção, crie e remova índices com `CREATE INDEX CONCURRENTLY` e `DROP INDEX CONCURRENTLY` para não bloquear escritas. Execute fora de blocos `BEGIN/COMMIT`, pois o Postgres não permite `CONCURRENTLY` dentro de transação.
- **Análise obrigatória com `EXPLAIN (ANALYZE, BUFFERS)`:** antes de aprovar queries críticas ou índices novos, rode `EXPLAIN (ANALYZE, BUFFERS)` com volume representativo. Investigue `Seq Scan` em tabelas grandes, diferença alta entre linhas estimadas e reais (`ANALYZE` desatualizado), `Sort Method: external merge Disk` e excesso de `shared read`.
- **Eliminação de N+1:** proíba queries dentro de `for`/`map`. Consolide com `JOIN`, consultas em lote usando `WHERE id = ANY($1)` ou agrupamento via DataLoader/preload explícito (`selectinload` no SQLAlchemy, queries relacionais planejadas no Drizzle).
- **Paginação keyset `(created_at, id)`:** substitua `OFFSET` por comparação de tupla determinística usando desempate por `id`:

```sql
SELECT id, title, created_at
FROM orders
WHERE tenant_id = $1
  AND (created_at, id) < ($2, $3)
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

## 2. Migrações Seguras Sem Lock em Produção

- **Timeouts obrigatórios em toda migração:** configure `SET lock_timeout = '3s';` e `SET statement_timeout = '15s';` no topo do script. Se uma tabela estiver ocupada, a migração falha rápido em vez de enfileirar todas as queries de leitura e escrita atrás de um `ACCESS EXCLUSIVE LOCK`.
- **Padrão expand-contract em duas fases:** nunca renomeie, altere tipo ou remova coluna em uso em um único deploy.
  - **Fase 1 (Expand):** adicione a nova coluna como `NULL` (ou com `DEFAULT` constante, instantâneo no Postgres 11+), implante código gravando na coluna antiga e na nova (dual-write) e faça backfill em lotes pequenos com pausa entre lotes. Adicione constraints com `NOT VALID` seguido de `VALIDATE CONSTRAINT` (não bloqueia escritas).
  - **Fase 2 (Contract):** após validar consistência dos dados, alterne as leituras para a nova coluna em um deploy, pare de gravar na antiga no deploy seguinte e só então execute `DROP COLUMN`.

## 3. Supabase em Produção

- **Grants + RLS performático:** adicionar RLS não revoga privilégios herdados no schema `public`. Na mesma migração, combine `ENABLE ROW LEVEL SECURITY`, `REVOKE ALL ON TABLE ... FROM anon, authenticated` e `GRANT` mínimo. Use `USING` em `SELECT`/`UPDATE`/`DELETE` e `WITH CHECK` em `INSERT`/`UPDATE` (lembre que `UPDATE` exige policy de `SELECT` correspondente). Envolva `auth.uid()` em subselect `(select auth.uid())` para avaliação única por statement (`initPlan`), declare explicitamente `TO authenticated` ou `TO anon` e indexe as colunas filtradas. Views criadas pelo usuário `postgres` furam RLS por padrão (`SECURITY DEFINER`); trate views explicitamente e valide policies com pgTAP (`supabase test db`).

```sql
ALTER TABLE public.documents ENABLE ROW LEVEL SECURITY;
REVOKE ALL ON TABLE public.documents FROM anon, authenticated;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE public.documents TO authenticated;

CREATE POLICY "tenant_isolation_rw" ON public.documents
FOR ALL TO authenticated
USING (user_id = (select auth.uid()))
WITH CHECK (user_id = (select auth.uid()));
```

- **Novas chaves de API (`sb_publishable_` e `sb_secret_`):** o Supabase está aposentando as chaves JWT legadas `anon` e `service_role`. Prefira `sb_publishable_...` no cliente (respeita RLS) e `sb_secret_...` estritamente no backend (ignora RLS, permite rotação independente e retorna HTTP `401` automaticamente se usada a partir de navegador).
- **Supavisor Connection Pooling (`:6543` vs `:5432`):**
  - **Conexão direta (`:5432`, `db.<ref>.supabase.co`):** exige IPv6 (ou add-on pago IPv4); use para migrações.
  - **Shared Pooler Session (`:5432`, usuário `postgres.<ref>`):** disponível em IPv4 para ambientes sem IPv6.
  - **Shared Pooler Transaction (`:6543`, usuário `postgres.<ref>`):** padrão para serverless e alta concorrência em IPv4. Não suporta prepared statements, query pipelining, cursores `WITH HOLD` nem estado de sessão (`SET`, advisory locks de sessão, `LISTEN`/`NOTIFY`, tabelas temporárias). Em serverless, crie o cliente no escopo de módulo, pool com `1` conexão, prepared statements desativados e `ssl=require`.
- **Supabase CLI v3 (local por padrão):** no CLI v3, comandos como `db push`, `db diff` e `gen types typescript` miram o stack local por padrão; para atingir produção/hospedado, passe `--remote` explicitamente (e `--yes` em CI). Fluxo essencial: `supabase start`, `supabase migration new <nome>`, `supabase db diff` (não captura DML nem buckets em `storage.buckets`), `supabase db push --remote`, `supabase functions deploy <nome>`, `supabase secrets set` e `supabase gen types typescript --remote="$REF" --schema public > database.types.ts`.
- **Edge Functions:** limites de 256 MB RAM, 2s CPU, 150s idle timeout (`504`) e 150s Free / 400s Pro+ de wall clock (`546 WORKER_RESOURCE_LIMIT`). Portas de saída 25 e 587 são bloqueadas. Webhooks externos, Auth Hooks e WebSockets exigem `--no-verify-jwt` com validação própria na função; em WebSockets, mantenha Promise pendente em `EdgeRuntime.waitUntil()` até `socket.onclose`.
- **Storage, Queues (`pgmq`) e `pgvector`:**
  - **Storage:** buckets privados com RLS em `storage.objects` e URLs assinadas curtas.
  - **Queues (`pgmq`):** fila transacional nativa no Postgres com *visibility timeout*; mensagens só somem após `delete`, `pop` ou `archive`. Exponha via `pgmq_public` quando precisar de acesso pela Data API sem permitir criação/exclusão de filas.
  - **`pgvector`:** prefira índice **HNSW** (nunca crie IVFFlat em tabela vazia) com a classe de operador correspondente (`vector_cosine_ops` para `<=>`). O tipo `vector` indexa até 2.000 dimensões; para embeddings maiores (ex.: 3.072), indexe via cast para `halfvec` (até 4.000 dimensões): `USING hnsw ((embedding::halfvec(3072)) halfvec_cosine_ops)`.

## 4. Neon Serverless Postgres

- **Branching por PR e CLI (`neon` / `neonctl`):** o padrão para projetos novos é **Postgres 18**. Crie branches isolados *copy-on-write* por PR com expiração automática (`neon branches create --name pr-42 --parent main --expires-at ... --no-secrets`), obtenha URIs com `neon connection-string pr-42 --pooled` (app) ou sem `--pooled` (migrações) e gerencie roles de menor privilégio via `neon roles create --access read_write`.
- **PgBouncer (`-pooler`) vs conexão direta:** o pooler roda em `pool_mode=transaction` (`max_client_conn=10000`, `default_pool_size` ~90% de `max_connections` do compute, `query_wait_timeout=120s`). Use **conexão direta (sem `-pooler`)** obrigatoriamente para migrações (Prisma/Drizzle/Django), `pg_dump`, `CREATE INDEX CONCURRENTLY`, `LISTEN`/`NOTIFY`, replicação lógica e tabelas temporárias.
- **`SET LOCAL` e prepared statements:** no modo transaction, `SET search_path` ou `SET statement_timeout` vazam para o próximo cliente do pool; propague contexto exclusivamente com `SET LOCAL` (ou `set_config(..., true)`) dentro de transação. O pooler suporta protocol-level prepared statements (até 1.000), mas não SQL `PREPARE`/`DEALLOCATE` (desative com `prepare: false` se o driver usar SQL `PREPARE`).
- **Driver `@neondatabase/serverless` (HTTP vs WebSocket):** instale sempre do npm (Node 19+). Use HTTP `neon()` para queries independentes e `sql.transaction([...])` (limite 64 MB; usa tagged template literal ou `sql.query()`). Reserve `Pool`/`Client` WebSocket para transações interativas; em Edge (Cloudflare Workers / Vercel Edge), **nunca** instancie `Pool` fora do handler e sempre finalize com `await pool.end()` no mesmo request.
- **Scale-to-zero e cold start:** suspende após 5 min de inatividade por padrão (computes até 16 CU). Mantenha app e banco na mesma região, configure `connect_timeout=30` (ex.: flag `--prisma` na CLI) com retry para evitar `P1001`, ou desative scale-to-zero em produção crítica.
- **Neon Auth e Data API:** **Managed Better Auth** (`@neon/auth`) grava usuários e sessões no schema `neon_auth` dentro do próprio Postgres e faz branch junto com os dados (restrição crítica: apenas regiões AWS e incompatível com IP Allow ou Private Networking). Para Clerk/Auth0/Cognito, use o **Neon Data API** (`pg_session_jwt` + `auth.user_id()` em políticas RLS; toda tabela exposta no Data API precisa de RLS e `GRANT` restritos).

## Checklist Mínimo

- [ ] FKs e filtros frequentes indexados, listagens grandes paginadas por cursor e queries quentes checadas com `EXPLAIN (ANALYZE, BUFFERS)`.
- [ ] Migrações usam `lock_timeout`, *expand-contract* e `CREATE INDEX CONCURRENTLY` sem travar produção.
- [ ] Pool configurado corretamente (Supavisor/PgBouncer) e RLS validado com testes de isolamento entre tenants.
