# Tempo Real e IA no Backend

Limite conexões ativas, timeouts e cotas em qualquer fluxo de tempo real ou IA. Para logs estruturados, OpenTelemetry, Docker e plataformas de deploy, carregue `22-observabilidade-docker-e-deploy.md`.

## 1. Tempo Real: WebSockets vs Server-Sent Events (SSE)

- **Server-Sent Events (SSE):** escolha padrão para fluxos unidirecionais servidor -> cliente (streaming de tokens de LLMs, barras de progresso e feeds de notificação). Funciona sobre HTTP/1.1 e HTTP/2, reconecta nativamente com `Last-Event-ID`, atravessa proxies corporativos com facilidade e mantém menos estado no servidor.
- **WebSockets:** use apenas quando houver baixa latência bidirecional contínua (chat multiusuário ao vivo, edição colaborativa, presença ao vivo). Para jogos multiplayer, carregue `sub/13-jogos-multiplayer-tempo-real-web-indie.md`.
- **Infraestrutura recomendada:** **Cloudflare Durable Objects** (estado por sala na borda sem pub/sub manual), **Socket.io com Redis Adapter** (containers Node.js multi-réplica) e **Supabase Realtime** (broadcast, presença e mudanças do Postgres com RLS).
- **Higiene e backpressure:** autentique no handshake (nunca aceite token sensível em query string logada por proxy), use heartbeat/ping para limpar conexões zumbis, limite conexões por usuário e trate `AbortSignal` para encerrar streams imediatamente quando o cliente desconectar. Em SSE, envie `Cache-Control: no-cache` e `X-Accel-Buffering: no` para impedir proxies reversos de reter chunks, desconectando consumidores lentos que estourem o buffer.

```ts
// SSE para streaming de LLM sem retenção em proxy e encerramento imediato ao desconectar
res.writeHead(200, {
  "Content-Type": "text/event-stream",
  "Cache-Control": "no-cache",
  "X-Accel-Buffering": "no",
});
res.on("close", () => { if (!res.writableEnded) abortController.abort(); });
```

## 2. IA no Backend (Proxy LLM, Structured Outputs e RAG)

- **Proxy seguro no servidor:** chaves de API (Gemini, OpenAI, Anthropic) vivem exclusivamente no backend. O cliente nunca fala direto com o provedor nem envia *system prompts* confiáveis.
- **Structured Outputs validados:** quando a resposta alimenta lógica de negócio ou banco, force saída JSON estruturada via schema no provedor e valide novamente com **Zod** (ou Pydantic) no backend antes de persistir ou retornar.
- **Cotas, orçamento e abuso:** aplique limites por usuário e por tenant (RPM e teto diário/mensal de tokens), registre consumo real em tabela de auditoria e defina `max_output_tokens` e timeout explícito em toda chamada.
- **Fallback e resiliência:** isole o cliente de IA atrás de uma interface interna com roteamento por capacidade (modelo rápido vs raciocínio). Em `429`/`5xx` ou timeout, acione circuit breaker curto e degrade para modelo secundário ou provedor alternativo sem expor erro bruto.
- **RAG com `pgvector`:** mantenha embeddings no próprio Postgres com `pgvector` e índice `HNSW` (cosine ou inner product) até dezenas de milhões de vetores. Sempre filtre `tenant_id`/`org_id` na mesma query SQL para impedir vazamento entre clientes, e combine com busca lexical (`sub/17-busca-avancada-hibrida-e-exports.md`) quando termos exatos importarem.
- **Defesa contra prompt injection:** trate todo conteúdo externo (PDFs, páginas web, mensagens de terceiros) como dado não confiável e nunca execute ações destrutivas ou SQL sem autorização determinística no backend.

## 3. Checklist de Tempo Real e IA

- [ ] Streaming de LLM usa SSE com `AbortSignal`, `Cache-Control: no-cache` e `X-Accel-Buffering: no`.
- [ ] Chaves de IA ficam 100% no servidor, com cota por tenant, timeout e fallback em `429`/`5xx`.
- [ ] Saídas estruturadas de IA passam por validação de schema (Zod/Pydantic) antes de gravar no banco.
- [ ] Consultas RAG com `pgvector` aplicam filtro obrigatório de `tenant_id` na mesma query SQL.
