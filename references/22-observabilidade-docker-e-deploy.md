# Observabilidade, Docker e Deploy em Produção

## 1. Observabilidade em Produção

- **Logs estruturados em JSON:** use logger rápido (Pino em Node.js, structlog em Python, slog em Go) escrevendo JSON em `stdout`. Proíba `console.log` solto e aplique *redaction* automática para nunca registrar senhas, tokens JWT, cookies, chaves de API, CPF ou PII sensível.
- **Correlação distribuída:** gere ou propague `request_id` em toda entrada HTTP e injete `trace_id`/`span_id` via **OpenTelemetry** para correlacionar API, SQL, filas e chamadas externas no mesmo rastro. Use *tail sampling* ou taxa fixa em rotas quentes para controlar custo de ingestão.
- **Health checks distintos:**
  - **`GET /healthz` (liveness):** resposta imediata (`200 OK`) confirmando apenas que o processo está vivo e o event loop não travou. Nunca consulte banco externo para evitar reinícios em cascata.
  - **`GET /readyz` (readiness):** testa dependências críticas (ping em Postgres e Redis com timeout de 1s a 2s) e retorna `503` se o nó não puder receber tráfego do load balancer.
- **Métricas RED e alertas acionáveis:** monitore *Rate*, *Errors* (`5xx`) e *Duration* (p50/p95/p99), além de tamanho de filas/DLQ e saturação do pool de conexões. Dispare alerta apenas para sintomas acionáveis (`5xx` acima do SLO, fila parada, DLQ crescendo, disco/pool acima de 80%); erros `4xx` ficam em dashboard.

## 2. Empacotamento Docker e Graceful Shutdown

- **Docker multi-stage sem root:** compile TypeScript/Go/Rust em estágio `builder`, copie apenas artefatos finais e dependências de produção para imagem enxuta (`node:24-slim`, `distroless` ou `alpine` compatível), defina usuário sem privilégio (`USER node`, `USER nonroot` ou `useradd`), mantenha `.dockerignore` limpo (sem `.env`, `.git` ou testes) e fixe versões de imagem.
- **Graceful shutdown obrigatório:** intercepte `SIGTERM` e `SIGINT` para parar de aceitar novas conexões HTTP, aguardar requisições em voo dentro do prazo do orquestrador, drenar workers ativos e fechar pools de Postgres e Redis sem corromper transações.

## 3. Escolha de Plataforma de Deploy

| Plataforma | Quando Escolher | Trade-off Principal |
| :--- | :--- | :--- |
| **Railway** | Times enxutos, MVPs sérios e apps com API + Worker + Postgres/Redis | Excelente DX e setup rápido; menor controle fino de rede privada complexa |
| **Fly.io (Fly Machines)** | Baixa latência global, WebSockets stateful e deploy multi-região próximo ao usuário | Controle alto por máquina/região; exige atenção a volumes e roteamento |
| **Google Cloud Run** | APIs stateless, webhooks e picos imprevisíveis com escala a zero | Paga só por uso e integra fácil com GCP; cuidado com *cold start* e conexões SQL |
| **Render** | Serviços web simples, cron jobs e workers com operação previsível | Previsível e direto; menos flexível em multi-região que Fly.io |
| **AWS ECS / Lambda** | Governança corporativa, compliance rígido e ecossistema AWS já existente | Máximo controle (VPC, IAM, KMS); maior sobrecarga de IaC e operação |

## 4. Checklist de Deploy

- [ ] Logs JSON com redaction de PII/segredos, `request_id`/`trace_id` via OpenTelemetry e `/healthz` separado de `/readyz`.
- [ ] Container multi-stage sem root, `.dockerignore` bloqueando `.env`/`.git` e `SIGTERM` com drenagem limpa.
- [ ] Variáveis de produção no cofre do provedor e `/readyz` validado após o deploy.
