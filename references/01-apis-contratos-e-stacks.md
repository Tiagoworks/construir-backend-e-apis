# APIs, Contratos HTTP e Stacks Node/TS e Python

## 1. Contratos HTTP/REST Profissionais

- **OpenAPI como fonte da verdade:** documente rotas, payloads, headers e códigos de status em OpenAPI 3.1. Gere a especificação automaticamente a partir dos validadores de runtime (Zod, Pydantic, Swashbuckle) ou rode um teste de contrato/diff em CI que falhe diante de qualquer divergência entre spec e rotas.
- **Erros padronizados (RFC 9457):** retorne sempre `Content-Type: application/problem+json` com `type`, `title`, `status`, `detail` e `instance`. Em validação (`400`/`422`), inclua `errors` com `{ field, code, message }`. Em qualquer erro `5xx`, SQL ou de driver, retorne `detail` genérico e registre stack trace e causa raiz apenas nos logs internos correlacionados por `request_id`.
- **Validação estrita na borda:** valide `params`, `query`, `headers` e `body` antes de entrar na regra de negócio. Use **Zod** em Node/TypeScript (com `.strict()` para rejeitar chaves extras) e **Pydantic v2** em Python (com `extra="forbid"`). Nunca confie em tipos de compilação como validação em runtime.
- **Paginação por cursor (keyset):** proíba `OFFSET` em listagens com crescimento contínuo, pois degrada linearmente e gera duplicatas ou saltos em escrita concorrente. Use cursor opaco em Base64URL contendo `(created_at, id)` apoiado por índice composto e ordenação/comparação determinística de tupla, validando rigorosamente o payload decodificado (retornando `400`/`422` se malformado ou adulterado, com assinatura HMAC se o cursor expuser campos internos) e devolvendo `{ data, nextCursor, hasMore }`.
- **Versionamento disciplinado:** exponha versão no prefixo da rota (`/v1/orders`) para APIs externas. Evolua por mudanças aditivas (novos campos opcionais). Só crie `/v2/` em quebra inevitável e sinalize rotas obsoletas com headers `Deprecation` e `Sunset`.
- **CORS restritivo:** configure allowlist explícita de origens por ambiente. Jamais combine `Access-Control-Allow-Origin: *` com `Access-Control-Allow-Credentials: true`. Restrinja `methods`, `allowedHeaders` e `maxAge` ao mínimo necessário.
- **Idempotência e semântica HTTP:** use `POST` para criação, `PATCH` para atualização parcial, `DELETE` idempotente e `201`/`204`/`409` corretamente. Em cobranças e criação de recursos críticos, exija `Idempotency-Key` persistida com hash do payload.

## 2. Como Estruturar e Subir uma API do Zero (Passo a Passo)

Organize o projeto por domínio com camadas desacopladas e exponha uma *app factory* (`buildApp()` / `create_app()`) separada do `listen()` para testar rotas sem abrir porta fixa:

```text
src/
├── config/env.ts           # Valida process.env no boot (falha rápido se faltar variável)
├── app.ts                  # Registra middlewares (request_id, CORS, bodyLimit, errorHandler) e rotas
├── server.ts               # Chama buildApp(), abre porta e trata SIGTERM/SIGINT
└── modules/orders/
    ├── orders.schema.ts    # Schemas Zod/Pydantic (entrada estrita, query e resposta)
    ├── orders.routes.ts    # Adapter HTTP: lê sessão, valida DTO, chama service, devolve status
    ├── orders.service.ts   # Regra de negócio pura + checagem RBAC/tenant (sem Request/Response)
    └── orders.repo.ts      # Queries parametrizadas (Drizzle/Prisma/SQLAlchemy) + transações
```

1. **Valide o ambiente no boot:** carregue e valide `DATABASE_URL`, chaves e `CORS_ORIGINS` antes de subir o servidor.
2. **Crie um `AppError` tipado + error handler global:** converta erros de domínio (`NotFoundError`, `ConflictError`, `ForbiddenError`) e erros de validação em JSON RFC 9457; capture qualquer exceção desconhecida como `500` genérico com `request_id`.
3. **Aplique middlewares na ordem certa:** `request_id` -> logger estruturado -> segurança/CORS -> `bodyLimit` -> parser JSON (exceto rota de webhook que precisa de `rawBody`) -> autenticação -> rotas -> `errorHandler`.
4. **Teste antes de declarar pronto:** suba o app via `inject()` (Fastify/Hono/Express+Supertest) ou `httpx.AsyncClient` (FastAPI) contra banco isolado cobrindo `201`, `422`, `401`, `403`/`404` anti-IDOR e `409`.

```ts
// Padrão mínimo de error handler RFC 9457 (Node/TS)
export function toProblemDetails(err: unknown, requestId: string) {
  if (err instanceof AppError) {
    return { status: err.status, body: { type: err.type, title: err.title, status: err.status, detail: err.detail, instance: requestId, errors: err.errors } };
  }
  return { status: 500, body: { type: "about:blank", title: "Internal Server Error", status: 500, detail: "Erro interno inesperado.", instance: requestId } };
}
```

## 3. Stack Node.js / TypeScript (Mais Usada em Web e Startups)

- **Escolha do framework:**
  - **Express (v5):** use Express 5 (tratamento nativo de erros `async`), `helmet`, validação explícita com Zod e middleware global de erro RFC 9457.
  - **Next.js (Route Handlers e Server Actions):** padrão dominante em apps fullstack React/TS. Trate toda Server Action e `route.ts` como endpoint público: valide sessão, autorização (anti-IDOR) e schema Zod dentro de cada função, nunca confie apenas em `middleware.ts`.
  - **NestJS:** padrão corporativo em TypeScript para times médios/grandes com DI nativo, módulos isolados, `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`, Guards de autorização e adaptador Fastify quando precisar de maior vazão.
  - **Fastify:** alta vazão e baixo overhead, com validação/serialização via JSON Schema (`fastify-type-provider-zod`) e Pino nativo.
  - **Hono:** ideal para Edge, Cloudflare Workers, Bun e serverless, com roteamento tipado (`@hono/zod-validator`) e zero dependências pesadas.
- **Acesso a dados (Drizzle vs. Prisma):** use **Drizzle ORM** para controle direto de SQL e bundle mínimo em serverless/edge, ou **Prisma** para produtividade em CRUD corporativo (monitorando `include` profundos para evitar N+1).
- **Práticas obrigatórias em TS:** habilite `strict: true` e `noUncheckedIndexedAccess: true`, valide variáveis de ambiente no boot com Zod e centralize erros tipados (`AppError`) no error handler global.

## 4. Stack Python (FastAPI, Django/DRF e Flask)

- **FastAPI + Pydantic v2 (APIs modernas e IA/ML):** defina modelos separados para entrada, resposta e filtro. Use `async def` apenas com drivers assíncronos reais (`asyncpg`, `httpx`); operações síncronas bloqueantes devem usar `def` para rodar no threadpool. Com **SQLAlchemy 2.0 async**, use `async_sessionmaker(expire_on_commit=False)`, defina `lazy="raise"` (ou `lazy="raise_on_sql"`) nos relacionamentos para barrar `MissingGreenlet` por lazy loading oculto, carregue associações com `selectinload`/`joinedload` explícitos e injete dependências via `Annotated[..., Depends(...)]`.
- **Django + Django REST Framework (DRF):** escolha líder para sistemas administrativos, SaaS CRUD rápidos e times que querem baterias incluídas (ORM, migrações, Admin, Auth). Evite N+1 com `select_related` e `prefetch_related`, bloqueie IDOR sobrescrevendo `get_queryset()` filtrado por `request.user`/tenant e valide tudo em `Serializer` com `read_only_fields` explícitos.
- **Flask:** use em microserviços enxutos ou bases Flask legadas; padronize com Blueprints, Pydantic/Marshmallow na borda, Gunicorn/WSGI calibrado, desacoplamento do contexto global `request`, `DEBUG=False` em produção e `@app.errorhandler` global para `HTTPException` e `Exception` retornando JSON RFC 9457 sanitizado (nunca páginas HTML/Werkzeug brutas).

## 5. Checklist de Entrega de Endpoint

- **Contrato validado:** schema de entrada estrito, resposta tipada sem expor colunas internas (`password_hash`, segredos) e OpenAPI atualizado.
- **Limites explícitos:** teto máximo de tamanho de payload (`bodyLimit`), teto de itens por página (ex.: `limit <= 100`) e `request_id` propagado nos logs e no campo `instance` de erros.
- **Testes automatizados:** cubra caminho feliz, erro `422` (RFC 9457), `401` e `403`/`404` anti-IDOR, conflito `409` e paginação por cursor com banco real em container ou branch isolado.
