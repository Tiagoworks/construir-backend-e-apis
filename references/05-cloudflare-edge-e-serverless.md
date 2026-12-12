# Cloudflare Edge e Serverless

Respeite os limites estritos de CPU, memória, I/O e conexões persistentes de banco impostos por runtimes Edge e Serverless.

## Cloudflare Workers, Static Assets e Wrangler

Projete Workers para V8 Isolates (sem estado em memória de container).

- **Workers Static Assets vs Cloudflare Pages:** a recomendação oficial da Cloudflare para todos os novos projetos (estáticos, SPAs e fullstack) é **Cloudflare Workers Static Assets** (requisições a assets estáticos são gratuitas e dão acesso completo a Durable Objects, Workflows, Containers, Cron Triggers e Observability). Para Next.js em Workers, use **`vinext`** (plugin Vite recomendado, valide com `npx vinext check`) ou o adaptador **OpenNext** (`opennextjs-cloudflare`); para Vite/SPA/React Router/TanStack Start use `@cloudflare/vite-plugin`, e para Astro use `@astrojs/cloudflare`.
- **`wrangler.jsonc` como padrão:** prefira **`wrangler.jsonc`** sobre `wrangler.toml` (recursos mais novos do Wrangler ficam restritos a JSON, além de suportar `"$schema"` e auto-provisioning de bindings). O novo CLI `cf` (beta) cobre recursos de API, enquanto **Wrangler** segue padrão para dev local e deploy. Ative `nodejs_compat` apenas quando precisar de APIs Node específicas, preferindo Web Standards e **Hono**.
- **Configuração explícita de `assets` e pegadinhas de SPA:**

```jsonc
{
  "name": "my-app",
  "compatibility_date": "2026-12-12",
  "main": "./src/index.ts",
  "assets": {
    "directory": "./dist/",
    "binding": "ASSETS",
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api", "/api/*"]
  }
}
```

  - Sem script `main` (site só estático), remova `"binding": "ASSETS"`.
  - Com `single-page-application`, navegações sem match servem `/index.html` sem invocar o Worker; liste explicitamente `/api` e `/api/*` em `run_worker_first` (note que `/api/*` não casa `/api` puro). Crie `.assetsignore` na pasta de assets para excluir `_worker.js`, `node_modules` e `.git`.
  - **Custom Domains e Secrets:** configure `routes: [{ "pattern": "app.example.com", "custom_domain": true }]` (match exato, sem wildcard e sem `CNAME` conflitante; remover Custom Domain não apaga o Advanced Certificate sozinho). `npx wrangler secret put <KEY>` faz deploy imediato em produção (em deploys graduais, use `wrangler versions secret put`). Use `.dev.vars` localmente.
- **Limites de CPU, memória e `ctx.waitUntil`:** teto de 128 MB RAM por isolate. Use `ctx.waitUntil()` apenas para tarefas curtas pós-resposta (telemetria/logs), reservando fluxos críticos para Queues.

## Ecossistema de Dados e Mensageria na Cloudflare

- **D1:** limite de **10 GB** por banco (Paid) / 500 MB (Free), 100 bind params, 100 KB por SQL e 1.000 queries por invocação (uma chamada `db.batch()` conta como **1 query**). **Global Read Replication** só ativa se o código usar explicitamente a **D1 Sessions API** (`env.DB.withSession(bookmark)`). Aplique migrações remotas com `npx wrangler d1 migrations apply <DB> --remote`.
- **R2:** object storage compatível com S3 e **zero taxa de egress**. Limite de **1 escrita concorrente/s na mesma key** (acima disso retorna HTTP `429`). Nunca use `r2.dev` em produção (sofre throttling); conecte Custom Domain e use Workers Binding ou API S3 com presigned URLs curtas.
- **Workers KV:** consistência eventual com `cacheTtl` padrão de **60s**, inclusive para **buscas negativas** (uma chave recém-gravada pode continuar retornando `null` por até 60s em outros PoPs). Limite de 1 escrita/s por chave e 25 MiB por valor. Proibido para billing, locks ou contadores exatos.
- **Queues:** entrega *at-least-once*, até 128 KB por mensagem e 100 msgs (256 KB) por `sendBatch`. Sempre dê `message.ack()` individualmente; se uma mensagem falhar sem `ack` nas demais, **todo o lote é reentregue**.
- **Durable Objects (DO):** prefira **SQLite-backed DO** (10 GB/objeto, único disponível no Free). Nunca use um único DO como singleton global nem faça I/O externo dentro de `blockConcurrencyWhile()`. Para WebSockets, use a **Hibernation WebSocket API** (`acceptWebSocket` + `serializeAttachment`), lembrando que a RAM zera ao hibernar; descarte o `DurableObjectStub` após exceção e nunca dê retry quando `error.overloaded === true`.
- **Hyperdrive:** pooler transacional global para Postgres externo (não suporta D1). **Query caching** vem ligado por padrão (`max_age` 60s) e **não invalida após writes:** para leituras read-after-write (auth, sessões, billing), crie uma **segunda config Hyperdrive com cache desabilitado** no mesmo Worker. Configure `max_size` abaixo do limite do banco (é um soft limit).

## Tabela Rápida de Primitivos Cloudflare

| Serviço | Consistência | Caso de Uso Ideal | Quando Evitar |
| :--- | :--- | :--- | :--- |
| **KV** | Eventual (60s TTL) | Cache, flags, configs globais | Billing, locks distribuídos ou contadores exatos |
| **D1** | Forte (SQLite) | Dados relacionais até 10 GB/banco | Escrita concorrente global pesada ou banco único > 10 GB |
| **R2** | Forte | Uploads, mídia, backups S3 sem egress | Escritas > 1/s na mesma key ou tráfego prod via `r2.dev` |
| **Queues** | At-least-once | Webhooks, e-mails, jobs assíncronos | Resposta síncrona imediata ao usuário |
| **Durable Objects** | Forte (por objeto) | WebSockets hibernáveis, salas, rate limit exato | Singleton global ou consultas analíticas agregadas |
| **Hyperdrive** | Via Postgres | Conectar Workers ao Supabase ou Neon | Cache ligado em leituras transacionais/read-after-write |

## Vercel Functions, Fluid Compute e Produção

- **Fluid Compute e concorrência:** habilitado por padrão em projetos novos; múltiplas requisições compartilham o mesmo processo Node/Python. Nunca guarde estado de usuário em variáveis globais mutáveis. Limites de `maxDuration`: **300s** (Hobby) e até **800s GA / 1800s Beta por função** (Pro/Enterprise). Em Next.js 15.1+, prefira `after()` de `next/server` no lugar de `waitUntil()`; ambos respeitam o mesmo `maxDuration` (use `getDeadline()` de `@vercel/functions`).
- **Proteção contra vazamento de conexões Postgres:** chame **`attachDatabasePool(pool)`** de `@vercel/functions` logo após criar o pool (`pg`, `mysql2`, `ioredis`, `mongodb`) para liberar sockets ociosos antes da suspensão da instância Fluid Compute, sempre combinado com pooler externo em alto paralelismo.
- **Vercel Schedules vs Cron Jobs:** `crons` no `vercel.json` é legado em migração para **Vercel Schedules** (que envia `POST` por padrão, aceita fuso horário e Preview). Valide `Authorization: Bearer <CRON_SECRET>` (16+ chars sem quebra de linha), implemente idempotência com lock distribuído (entrega *best-effort*, sem retry automático) e lembre que **não segue redirects 3xx** (atenção a `trailingSlash: true`) e passa pelas regras do WAF.
- **WAF e Variáveis de Ambiente:** contadores de Rate Limiting do Vercel WAF são **por região** (não globais). Variáveis `Secret` só são redigidas nos build logs com **32+ caracteres**. Em Custom Environments (ex.: `staging`), `VERCEL_ENV` retorna `preview`; leia `VERCEL_TARGET_ENV` para o nome exato.

## Armadilhas Comuns em Edge e Serverless

- **Estado em memória global:** nunca guarde sessões, rate limits ou cache crítico em variáveis globais do módulo; isolates e instâncias Fluid são compartilhados ou reciclados sem aviso.
- **Subrequests em cascata:** evite chamadas N+1 para bancos remotos a partir do edge; consolide em batch, use Hyperdrive para Postgres ou aproxime a compute da região do banco.
- **Segredos e bindings:** use `wrangler secret put` ou `vercel env add NOME --type secret` (e `vercel env run` sem gravar segredos em disco); nunca versione tokens em `wrangler.jsonc` ou `.env`.
