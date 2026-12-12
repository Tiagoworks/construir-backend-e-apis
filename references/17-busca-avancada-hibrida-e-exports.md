# Busca Avançada, Busca Híbrida e Exports Pesados

Aplique estas regras em **Full-Text Search no Postgres, busca híbrida FTS + `pgvector` (RRF), Meilisearch/Typesense multi-tenant e exportação assíncrona em streaming (CSV, XLSX e PDF)**. Para tuning geral de Postgres/indices, use `03`; para presigned upload simples, use `07`.

## 1. Full-Text Search e Autocomplete no PostgreSQL

Fique no Postgres até alguns milhões de registros antes de adicionar um motor de busca separado.

- **Coluna gerada com `unaccent` + dicionário `portuguese`:** como `unaccent()` é `STABLE`, declare primeiro o wrapper `IMMUTABLE` com schema qualificado (`CREATE OR REPLACE FUNCTION public.unaccent_immutable(text) RETURNS text LANGUAGE sql IMMUTABLE PARALLEL SAFE STRICT AS $$ SELECT public.unaccent('public.unaccent', $1) $$;`) e só então crie a coluna `search_tsv tsvector GENERATED ALWAYS AS (setweight(to_tsvector('portuguese', public.unaccent_immutable(coalesce(title, ''))), 'A') || setweight(to_tsvector('portuguese', public.unaccent_immutable(coalesce(body, ''))), 'B')) STORED` com índice `GIN`.
- **Tolerância a erros de digitação e autocomplete:** ative `pg_trgm` com índice `GIN (title gin_trgm_ops)` e use `%` ou `word_similarity`.
- **Isolamento multi-tenant:** filtre sempre por `org_id = $1` e valide com `EXPLAIN (ANALYZE, BUFFERS)` se um índice `btree_gin` (`USING GIN (org_id, search_tsv)`) melhora a seletividade.

## 2. Busca Híbrida (FTS + `pgvector` com RRF)

Combine precisão exata de palavras/códigos (FTS) com relevância semântica (`pgvector`) usando **Reciprocal Rank Fusion** (`k = 60`), filtrando `org_id` em **ambas** as CTEs antes da fusão:

```sql
WITH fts AS (
  SELECT id, row_number() OVER (ORDER BY ts_rank_cd(search_tsv, q) DESC) AS r
  FROM documents, websearch_to_tsquery('portuguese', unaccent($2)) q
  WHERE org_id = $1 AND deleted_at IS NULL AND search_tsv @@ q
  ORDER BY ts_rank_cd(search_tsv, q) DESC
  LIMIT 40
),
vec AS (
  SELECT id, row_number() OVER (ORDER BY embedding <=> $3::vector) AS r
  FROM documents
  WHERE org_id = $1 AND deleted_at IS NULL
  ORDER BY embedding <=> $3::vector
  LIMIT 40
)
SELECT coalesce(fts.id, vec.id) AS id,
       coalesce(1.0 / (60 + fts.r), 0.0) + coalesce(1.0 / (60 + vec.r), 0.0) AS rrf_score
FROM fts FULL OUTER JOIN vec ON fts.id = vec.id
ORDER BY rrf_score DESC
LIMIT 20;
```

## 3. Meilisearch e Typesense Multi-Tenant

Migre para Meilisearch ou Typesense quando precisar de busca instantânea (< 30ms) com facetas dinâmicas (contagens por filtro), sinônimos gerenciáveis ou alívio de CPU no banco transacional.

- **Nunca exponha a chave admin no frontend:** emita **Tenant Tokens** (Meilisearch) ou **Scoped Search API Keys** (Typesense) no backend com filtro embutido `org_id = <id>` e TTL curto.
- **Sincronização sem downtime:** alimente em lotes assíncronos via `outbox_events` (`16`). Em mudanças de schema/ranking, reindexe em índice novo (`products_v2`) e faça swap atômico via alias.

## 4. Exports Pesados (CSV, XLSX e PDF) em Streaming O(1)

Nunca monte arquivos grandes na rota HTTP nem carregue `SELECT *` inteiro em memória.

1. **`POST /exports`:** valide filtros, imponha limite de exports simultâneos por `org_id` (ex.: máx. 2 ativos), grave `export_jobs (status = 'pending')` e retorne `202 Accepted` com `job_id`.
2. **Leitura paginada por cursor keyset:** o worker lê blocos de 1.000 linhas (`WHERE id > $lastId ORDER BY id LIMIT 1000`) e escreve em stream (`csv-stringify` ou `exceljs.stream.xlsx.WorkbookWriter`) plugado via `PassThrough` direto em um Multipart Upload no S3/R2 (memória constante). Para PDFs longos, use worker isolado (Typst, WeasyPrint ou Playwright com pool limitado e timeout).
3. **Proteção obrigatória contra CSV Injection:** neutralize qualquer célula string iniciada por `=`, `+`, `-`, `@`, `\t` ou `\r` prefixando `'` antes de serializar.
4. **Entrega temporária:** notifique a conclusão (`16`), entregue via presigned GET URL com TTL curto (15 min) e configure lifecycle no bucket para apagar o arquivo após 24h a 7 dias.
