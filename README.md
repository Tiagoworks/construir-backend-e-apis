# Construir Backend e APIs

Pedir um backend genérico para uma IA costuma render código que roda bonito na máquina local e quebra na primeira semana em produção. Faltam validação na borda, filtro de `tenant_id` nas queries, chave de idempotência no webhook de pagamento e índice no banco. Na primeira rajada de tráfego ou reenvio do gateway, o estoque fica negativo, a cobrança Pix dispara duas vezes ou o servidor trava tentando gerar um export dentro da requisição HTTP.

A `construir-backend-e-apis` é uma **Skill Agent** em português do Brasil (padrão aberto `SKILL.md`) que projeta, constrói, provisiona em serviços externos e endurece backends prontos para produção. Ela cobre desde APIs web e SaaS B2B até apps mobile offline-first, e-commerce com Pix e servidores de jogos, otimizada para economia de janela de contexto (carregamento progressivo), carregando apenas os módulos exigidos pela tarefa.

**Tipo:** Skill Agent (opera em etapas obrigatórias com gates de validação e carregamento progressivo de referências para economizar janela de contexto).

## Por que entrega backends que aguentam produção

- **22 módulos especializados sob demanda:** em vez de despejar milhares de linhas de documentação genérica no contexto, a skill lê apenas os módulos do cenário atual. Se você vai subir uma API em Fastify com Postgres e Asaas, ela abre apenas esses arquivos e ignora o resto.
- **Oito invariantes aplicados em toda entrega:** toda rota nasce com validação tipada e erro padronizado em RFC 9457, autorização no servidor contra IDOR, escritas críticas atômicas e idempotentes contra TOCTOU, HTTP rápido delegando trabalho pesado para fila com DLQ, queries conferidas com `EXPLAIN` e paginação por cursor, segredos fora do Git, proteção contra prompt injection em payloads externos e prova mínima executada antes de encerrar.
- **Infraestrutura operada ponta a ponta:** provisiona bancos, variáveis e webhooks seguindo a ordem **MCP oficial conectado -> CLI/API -> Computer Use**, com catálogo de servidores MCP (Supabase, Neon, Firebase, Cloudflare, Vercel, Stripe, PayPal, Asaas, Mercado Pago e AbacatePay).
- **Prova real antes de declarar pronto:** o agente só encerra depois de rodar e mostrar build e typecheck sem erros, testes de contrato com cenários `401`/`403` anti-IDOR e idempotência, além de conectividade real com o banco ou `/readyz`.
- **Modo autônomo multi-agente opcional:** para construções grandes do zero, o módulo `09` ativa uma equipe com quórum unânime, dois ciclos cegos limpos, evidência executada e selo do Juiz Imparcial.

## Cenários e módulos cobertos

- **APIs, auth, bancos e nuvem (`01` a `05`, `07`, `08`, `10`, `22`):** Express 5, Next.js API, NestJS, Fastify, Hono, FastAPI, Django/DRF, Flask, ASP.NET Core, Spring Boot, Laravel e Go; Better Auth, Clerk, OAuth2/JWT, RBAC e proteção contra IDOR e SSRF; PostgreSQL, Supabase (CLI v3, chaves `sb_`, Supavisor), Neon (Postgres 18 e branching), MySQL, SQLite/Turso, MongoDB e SQL Server; Firebase (Android SHA-1/SHA-256, App Check, Functions v2, SQL Connect), Convex, PocketBase e Appwrite; Cloudflare Workers Static Assets, D1, R2, KV, Queues, Durable Objects, Hyperdrive e Vercel Fluid Compute; Redis/Upstash, BullMQ, QStash, SQS, S3/R2, Resend, WebSockets e SSE para IA/RAG com `pgvector`, OpenTelemetry, Docker multi-stage, Railway, Fly.io e Cloud Run.
- **Pagamentos internacionais e Pix no Brasil (`06`, `21`):** Stripe, PayPal, Mercado Pago, PagBank (verificação ECDSA `x-payload-signature`), Pagar.me, Asaas (Pix Automático, validação de IPs e regra de 15 falhas) e AbacatePay, sempre com webhook idempotente.
- **Operação em painéis via MCP, CLI e Computer Use (`11`):** comandos de CLI e catálogo de servidores MCP oficiais para criar projetos, aplicar migrações, gravar segredos e configurar webhooks sem passos manuais soltos.
- **Domínios de produto sob demanda (`15` a `20`):** SaaS B2B (organizações, convites, API keys, SSO SAML/OIDC, SCIM 2.0, entitlements e feature flags), Outbox + webhooks de saída (HMAC, anti-SSRF, circuit breaker) + notificações (Inbox, Push, WhatsApp, SMS), busca híbrida RRF com `pg_trgm`/Meilisearch/Typesense e exports em streaming O(1), LGPD/GDPR com Audit Log append-only e Soft Delete, mobile offline-first com Push FCM/APNs, Deep Links, `tus` e Play Integrity/App Attest, e e-commerce/marketplace (estoque anti-overselling, split/escrow, chargebacks, ledger de partidas dobradas e NF-e/NFS-e assíncrona).
- **Jogos em 3 faixas de escala (`12`, `13`, `14`):**
  - `12`: jogos casuais, hypercasual, idle e turnos (auth guest com upgrade, Cloud Save versionado, leaderboards anti-cheat/shadowban, AdMob SSV e IAP).
  - `13`: multiplayer em tempo real web, mobile e indie (Colyseus v0.18, Durable Objects, WebRTC/TURN, WebTransport, Nakama, EOS, UGS, PlayFab, Photon e Glicko-2).
  - `14`: FPS 60+ Hz, Battle Royale 60 a 100 jogadores, MMO e LiveOps (Agones, Open Match, Hathora, Edgegap, GameLift, UDP/ENet/QUIC, lag compensation, AOI, Zone Servers, anti-duping, Gacha com CSPRNG e anti-cheat em duas camadas).
- **Protocolo multi-agente (`09`):** acionado somente quando o pedido exige construção autônoma completa de backend em equipe.

## Exemplos de pedidos

- "Cria a API de assinaturas com Fastify, Drizzle, Postgres no Neon e Pix Automático no Asaas com webhook idempotente."
- "Configura Supabase com RLS multi-tenant, convites de organização e API keys para o meu SaaS B2B."
- "Monta o backend de um e-commerce com reserva de estoque por TTL, split de pagamento e emissão assíncrona de NF-e."
- "Estrutura um servidor multiplayer em Colyseus com matchmaking Glicko-2 e Cloud Save versionado."

## Quando não usar

Use `criar-sites-e-web-apps` para design e interface visual, `engenharia-e-codigo-limpo` para correções cirúrgicas ou TDD pontual, `cyclic-worker-team` para auditar e endurecer em ciclos um backend ou billing que já existe em produção, e `work-brainstorm` para ideação aberta antes de escolher a arquitetura.

## Estrutura da skill

```text
construir-backend-e-apis/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
└── references/
    ├── 01-apis-contratos-e-stacks.md
    ├── 02-autenticacao-e-seguranca.md
    ├── 03-postgres-supabase-e-neon.md
    ├── 05-cloudflare-edge-e-serverless.md
    ├── 06-pagamentos-stripe-e-paypal.md
    ├── 07-filas-cache-storage-e-email.md
    ├── 08-tempo-real-e-ia-no-backend.md
    ├── 22-observabilidade-docker-e-deploy.md
    └── sub/
        ├── 04-firebase-convex-e-baas.md
        ├── 09-protocolo-parada-subagentes.md
        ├── 10-stacks-enterprise-go-php-e-bancos.md
        ├── 11-computer-use-e-operacao-em-paineis.md
        ├── 12-jogos-casuais-turnos-e-economia.md
        ├── 13-jogos-multiplayer-tempo-real-web-indie.md
        ├── 14-jogos-complexos-frotas-mmo-e-liveops.md
        ├── 15-saas-b2b-orgs-api-keys-sso-e-flags.md
        ├── 16-webhooks-saida-e-notificacoes-multicanal.md
        ├── 17-busca-avancada-hibrida-e-exports.md
        ├── 18-lgpd-gdpr-audit-log-e-ciclo-de-vida-dados.md
        ├── 19-mobile-offline-first-push-e-attestation.md
        ├── 20-ecommerce-marketplace-estoque-e-ledger.md
        └── 21-pagamentos-pix-e-gateways-br.md
```

## Instalação e uso

Funciona em qualquer agente compatível com Agent Skills que tenha leitura/escrita de arquivos e terminal (com suporte opcional a servidores MCP, CLIs e Computer Use para provisionamento externo). Baixe `construir-backend-e-apis.zip` na aba Releases e importe pela interface de skills, ou copie a pasta `construir-backend-e-apis/` para o diretório de skills do seu agente:

- **Chats e apps com suporte a Agent Skills (upload do `.zip`):** Claude (Claude.ai), Gemini (web e Chrome), ChatGPT (planos com Skills) e Grok Build
- **Claude Code:** `~/.claude/skills/construir-backend-e-apis` ou `.claude/skills/construir-backend-e-apis`
- **Google Antigravity, Codex, Grok Build, OpenCode, Roo Code e padrão aberto:** `.agents/skills/construir-backend-e-apis`
- **Cursor:** `.cursor/skills/construir-backend-e-apis`
- **GitHub Copilot e VS Code:** `.github/skills/construir-backend-e-apis`
- **Gemini CLI:** `~/.gemini/skills/construir-backend-e-apis` ou `.gemini/skills/construir-backend-e-apis`

Se o repositório estiver vazio e você não escolher uma stack, a skill adota TypeScript, Fastify (ou Hono em edge), Drizzle e PostgreSQL, registra a escolha em uma linha e começa a construir.

## Licença

Distribuído sob a licença MIT por [Tiagoworks](https://github.com/Tiagoworks). Consulte [LICENSE](LICENSE).
