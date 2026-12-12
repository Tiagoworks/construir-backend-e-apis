# Stacks Mais Usadas (ASP.NET Core, Spring Boot, Laravel, Go) e Bancos Populares

## 1. C# / ASP.NET Core (.NET)

- **Como montar o bootstrap (`Program.cs`):** registre `AddProblemDetails()` para RFC 9457 nativo, `AddAuthentication().AddJwtBearer()` + `AddAuthorizationBuilder()` com policies por `tenant_id`, e `AddDbContext<AppDbContext>()` como `Scoped` (use `Singleton` apenas para serviços stateless/thread-safe).
- **Minimal APIs vs Controllers:** prefira Minimal APIs agrupadas por domínio (`MapGroup("/v1/orders").RequireAuthorization()`) para microserviços enxutos e menor overhead; use Controllers em sistemas grandes que já padronizam filtros e convenções MVC.
- **Acesso a dados (EF Core vs Dapper):** em **Entity Framework Core**, use `.AsNoTracking()` em toda leitura, projeções diretas com `.Select(...)` (evitando carregar entidades inteiras) e `AsSplitQuery()` quando múltiplos `Include` gerarem explosão cartesiana. Use **Dapper** em consultas analíticas ou rotas críticas de latência.
- **Cancelamento e segurança:** propague `CancellationToken` em todos os métodos assíncronos até o banco e clientes HTTP, valide entrada com FluentValidation/DataAnnotations e extraia `user_id`/`tenant_id` apenas de `ClaimsPrincipal`.

## 2. Java / Kotlin com Spring Boot

- **Como configurar para produção (`application.yml`):** ative `spring.threads.virtual.enabled=true` (Java 21+) para cargas I/O-bound sem WebFlux (cuidando para não prender threads de plataforma em blocos `synchronized`), fixe `spring.jpa.open-in-view=false` (proibindo OSIV) e `spring.jpa.hibernate.ddl-auto=validate` com migrações exclusivas via **Flyway** ou **Liquibase**.
- **Camadas e anti-N+1:** mantenha `@RestController` fino -> `@Service` com `@Transactional(readOnly = true)` em leituras -> `Repository` com DTOs/projeções e `@EntityGraph` ou `JOIN FETCH` para eliminar N+1.
- **Validação, erros e segurança:** use Bean Validation (`@Valid`, `@NotBlank`, `@Positive`), `@RestControllerAdvice` devolvendo `ProblemDetail` (RFC 9457 nativo no Spring) e **Spring Security** em modo `STATELESS` com OAuth2 Resource Server JWT e `@PreAuthorize`.

## 3. PHP / Laravel

- **Fluxo padrão de escrita segura:** `Route` (middleware `auth:sanctum`) -> `FormRequest` (validação + `$request->validated()`, nunca `$request->all()`) -> `Policy`/`Gate` (anti-IDOR verificando `$user->tenant_id === $model->tenant_id`) -> `Action`/`Service` com `DB::transaction()`.
- **Eloquent sem N+1 e mass assignment:** declare `$fillable` explícito nos Models, habilite `Model::preventLazyLoading(!app()->isProduction())` no `AppServiceProvider`, carregue relações com `with()`/`load()` e use `cursorPaginate()` em listas grandes.
- **Auth, Filas e Performance:** use **Laravel Sanctum** para SPAs (cookies) e tokens de API, **Laravel Queues** com Redis + **Horizon** para e-mails/webhooks/jobs assíncronos e **Laravel Octane** (FrankenPHP/Swoole) quando precisar de throughput elevado sem vazamento de estado entre requisições.

## 4. Go (`net/http`, Gin, Chi e Fiber)

Escolha de referência para APIs de baixíssima latência, microserviços cloud-native e alta concorrência com baixo uso de memória.

- **Estrutura idiomática:** separe `cmd/api/main.go` (boot, env, graceful shutdown) de `internal/http` (handlers/middlewares), `internal/service` (regras) e `internal/store` (`pgx` + código gerado pelo **`sqlc`** direto de arquivos `.sql`).
- **Roteamento:** desde Go 1.22+, `net/http` suporta métodos e parâmetros de rota nativamente (`"GET /v1/orders/{id}"`). Use **Chi** (idiomático, compatível com `net/http`) ou **Gin** (ecossistema amplo); adote **Fiber** apenas quando o ganho de `fasthttp` justificar incompatibilidade com middlewares padrão `net/http`.
- **Resiliência obrigatória no servidor:** configure os quatro timeouts no `http.Server`, propague `r.Context()` em queries e chamadas HTTP, use `log/slog` para logs JSON e compile binário estático rodando em imagem `distroless/static` sem root:

```go
srv := &http.Server{
    Addr: ":8080", Handler: router,
    ReadHeaderTimeout: 5 * time.Second, ReadTimeout: 15 * time.Second,
    WriteTimeout: 30 * time.Second, IdleTimeout: 60 * time.Second,
}
```

## 5. Bancos Mais Usados Além do PostgreSQL

- **MySQL / MariaDB:** use engine **InnoDB**, charset `utf8mb4` com collation unicode moderna, índices compostos respeitando a ordem de seletividade, `EXPLAIN` em queries críticas e `SELECT ... FOR UPDATE` dentro de transações explícitas contra corridas.
- **SQLite / Turso (libSQL):** excelente para apps single-node, edge e leitura intensa. Execute na abertura da conexão: `PRAGMA journal_mode = WAL;`, `PRAGMA busy_timeout = 5000;`, `PRAGMA synchronous = NORMAL;` e `PRAGMA foreign_keys = ON;`. Use pool de escrita serializado (1 escritor) para evitar `SQLITE_BUSY`.
- **MongoDB:** modele documentos pelos padrões de acesso da aplicação, imponha **JSON Schema Validation** na coleção, crie índices compostos seguindo a regra **ESR** (Equality, Sort, Range) e evite `$lookup` profundos que emulam joins relacionais pesados.
- **Microsoft SQL Server:** habilite `READ_COMMITTED_SNAPSHOT ON` para reduzir contenção entre leitores e escritores, use índices com colunas `INCLUDE` para covering queries e parametrize 100% das consultas para reaproveitamento de plano em cache.

## 6. Matriz Rápida de Escolha (Stacks Mais Usadas)

| Cenário | Stack Recomendada | Motivo Prático |
| :--- | :--- | :--- |
| **Fullstack Web / SaaS rápido** | Next.js (Route Handlers) ou Express/Fastify + Postgres | Mesmo idioma (TS) no front e back, ecossistema enorme |
| **Time médio/grande em TS** | NestJS + Drizzle/Prisma + Postgres | Estrutura modular, DI nativo e padronização entre squads |
| **APIs de IA, Dados e ML** | FastAPI + Pydantic v2 + SQLAlchemy 2.0 | Async nativo, ecossistema Python de IA e OpenAPI automático |
| **CRUD rápido com painel pronto** | Django/DRF ou Laravel | Produtividade máxima, auth, admin, ORM e filas prontas |
| **Corporativo / Fintech / Compliance** | ASP.NET Core (C#) ou Spring Boot (Java) | Tipagem forte, segurança madura, alta escala e governança |
| **Alta vazão / Microserviço leve** | Go (`net/http`/Chi/Gin + `sqlc`) ou Fastify/Hono | Baixíssima latência, baixo consumo de RAM e deploy simples |
