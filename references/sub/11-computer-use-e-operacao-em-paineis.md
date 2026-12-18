# MCP, CLI e Computer Use em Painéis e Apps

## 1. Princípio de Execução Ponta a Ponta

Jamais assuma que o agente só pode editar código local e devolver uma lista de passos manuais para o usuário clicar. Quando o ambiente oferecer **servidores MCP oficiais conectados**, **CLI/APIs** ou **Computer Use** (controle de navegador ou desktop), opere diretamente os serviços e painéis para provisionar, configurar e validar o backend de ponta a ponta.

## 2. Hierarquia de Execução: MCP -> CLI/API -> Computer Use

1. **Servidores MCP oficiais conectados (1a escolha quando disponíveis):** chame primeiro as ferramentas MCP configuradas no ambiente. Elas são estruturadas, rápidas, tipadas e reduzem erro visual ao inspecionar schemas, aplicar migrações, consultar logs, criar recursos ou ler configurações.
2. **CLI e APIs oficiais (2a escolha ou complemento):** use as CLIs oficiais para deploys reprodutíveis, variáveis/segredos em lote, emuladores locais, túneis de webhook e automações não expostas no MCP.
3. **Computer Use nos painéis e apps (3a escolha ou quando exclusivo da UI):** use controle de navegador/desktop sempre que não houver MCP/CLI conectado ou a etapa exigir interface gráfica (onboarding de conta, consentimento OAuth, vinculação Play Console / App Check, painéis sem MCP oficial como PagBank/Pagar.me ou ativação de filas pausadas).
4. **Combine os três sem atrito:** exemplo típico: autenticar OAuth via Computer Use, aplicar schema/migração via MCP (Supabase/Neon) ou CLI, injetar segredos via CLI e validar o fluxo real com testes no terminal.

## 3. Catálogo Oficial de Servidores MCP

| Plataforma | Endpoint / Comando MCP Oficial | Autenticação | Trava de Segurança / Observação Crítica |
| :--- | :--- | :--- | :--- |
| **Supabase** | `https://mcp.supabase.com/mcp` (local: `http://localhost:54321/mcp`) | OAuth com Scoped Access | Passe `?project_ref=<ref>&read_only=true` para leitura segura; nunca dê escrita direta em produção sem revisão (risco de prompt injection via dados do banco). |
| **Neon** | `https://mcp.neon.tech/mcp` (setup: `npx neon@latest mcp`; evite `@neondatabase/mcp-server-neon` e `/sse`, aposentados) | OAuth ou `Bearer $NEON_API_KEY` | Suporta `?readonly=true`, `?projectId=<id>`, `?secrets=none` e `?category=...` (143 tools); use `prepare_database_migration` em branch temporário e evite produção/PII. |
| **Firebase** | `npx -y firebase-tools@latest mcp` (stdio local; flags `--dir` e `--only`) | Sessão `firebase login` ou ADC | Cria projeto, registra app Android/iOS/Web, cadastra SHA-1/SHA-256 (`firebase_create_android_sha`), válida Security Rules e faz deploy. |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` (substitui antigos `*.mcp.cloudflare.com/mcp` por produto; docs em `docs.mcp.cloudflare.com/mcp`) | OAuth ou `Bearer <API_TOKEN>` | Opera em Code Mode (`search`/`execute`/`docs`/`whoami`); exija aprovação humana em `execute` para `POST`/`PUT`/`PATCH`/`DELETE` e dê escopo Read-only em auditoria. |
| **Vercel** | `https://mcp.vercel.com` (setup: `npx -y add-mcp https://mcp.vercel.com -g`; CLI MCP em `/cli/mcp`) | OAuth por time (ou CIMD/EMA) | Inspeciona projetos, deployments, build/runtime logs, domínios/DNS e docs; auth do MCP é isolada da CLI e não cria chaves KMS/AI Gateway. |
| **Stripe** | `https://mcp.stripe.com` (setup: `stripe agent setup`; evite `@stripe/mcp`, descontinuado) | OAuth (expira em 14d) ou Agent API Key | Teste sempre em **General Sandbox**; a partir de 11/01/2027 chaves legadas `sk_`/`rk_` serão rejeitadas. Reembolsos e transferências exigem aprovação humana no Dashboard. |
| **PayPal** | `https://mcp.paypal.com/http` (Sandbox: `https://mcp.sandbox.paypal.com/http`, também `/sse`; local: `@paypal/mcp`) | OAuth (remoto) ou `PAYPAL_ACCESS_TOKEN` (local) | Aponte sempre para `mcp.sandbox.paypal.com` em testes; cobre orders, invoices, subscriptions, refunds e disputes (exija confirmação humana antes de `create_refund` ou `pay_order`). |
| **Asaas** | `https://docs.asaas.com/mcp` (índice `https://docs.asaas.com/llms.txt`) | Público (docs/OpenAPI) ou API Key Sandbox | Prefira chave de Sandbox com permissões limitadas para testes de endpoints. |
| **Mercado Pago** | `https://mcp.mercadopago.com/mcp` | OAuth | Busca docs, cria/lista apps e credenciais, configura e diagnostica webhooks, cria usuários de teste e avalia qualidade da integração. |
| **AbacatePay** | `https://mcp.abacatepay.com/mcp` (55 tools; stdio local open source em `AbacatePay/abacatepay-mcp`) | OAuth 2.0 ou `Bearer`/`X-API-Key` | Suporta v1 e v2 (tools v2 têm prefixo `v2`, ex.: `v2CreatePixPayment`); chaves v1 e v2 não são intercambiáveis. |

- **PagBank e Pagar.me (sem MCP oficial):** opere diretamente via API REST oficial (`sandbox.api.pagseguro.com` / `api.pagar.me/core/v5`) e Computer Use nos painéis.

## 4. Comandos Essenciais de CLI (Complemento ao MCP)

- **Supabase (CLI v3, local por padrão):** `supabase start`, `supabase migration new <nome>`, `supabase db diff`, `supabase db push --remote`, `supabase functions deploy <nome>`, `supabase secrets set --env-file .env.local`, `supabase gen types typescript --remote="$REF" --schema public > database.types.ts`.
- **Neon (`neon` / `neonctl`):** `neon branches create --name pr-42 --parent main --no-secrets`, `neon connection-string pr-42 --pooled`, `neon roles create --name app_rw --access read_write`, `neon projects get <id> --output json`.
- **Firebase:** `firebase login`, `firebase init`, `firebase emulators:start`, `firebase apps:sdkconfig ANDROID`, `firebase functions:secrets:set NOME`, `firebase deploy --only firestore:rules,functions`.
- **Cloudflare (`wrangler`):** `npx wrangler dev`, `npx wrangler deploy`, `npx wrangler secret put <KEY>` (ou `versions secret put`), `npx wrangler d1 migrations apply <DB> --remote`, `npx wrangler r2 bucket create <NAME>`, `npx wrangler tail`.
- **Vercel:** `vercel link`, `vercel env pull .env.local`, `vercel env add NOME --environment production --type secret`, `vercel env run -e development -- <cmd>`, `vercel --prod` (ou `--skip-domain` + `vercel promote`), `vercel logs runtime --query 'level:error' --since 1h`, `vercel domains verify <dom> --project <proj>`.
- **Stripe:** `stripe login`, `stripe listen --all-snapshot --forward-to localhost:4242/webhooks/stripe`, `stripe trigger checkout.session.completed`, `stripe events resend <evt_id>`.

## 5. Protocolo Seguro em 4 Etapas (MCP, CLI e Computer Use)

1. **Inspecionar antes de agir:** confirme conta, organização, projeto, região e ambiente (`Sandbox`/`Test` vs `Live`/`Production`) e cheque se o recurso já existe antes de qualquer mutação.
2. **Portões de confirmação humana obrigatórios:** pause e peça autorização explícita antes de:
   - Login manual, 2FA, passkey, CAPTCHA ou consentimento OAuth de um novo servidor MCP.
   - Compras, upgrades de plano ou ativação de recursos pagos fora da camada gratuita.
   - Exclusão de projeto, banco, tabela, bucket, DNS ativo ou rotação/revogação de chaves em produção.
   - Virada de gateway de pagamento de `Sandbox`/`Test` para `Live`/`Production`.
3. **Higiene rigorosa de segredos:** salve API keys, connection strings e signing secrets direto no cofre de variáveis (`wrangler secret`, `vercel env add --type secret`, `firebase functions:secrets:set`, `supabase secrets set` ou `.env.local` no `.gitignore`). Nunca grave segredos em código versionado, logs ou respostas no chat.
4. **Verificação real pós-configuração:** disparar um comando MCP/CLI ou salvar no painel não substitui teste real. Dispare um evento de teste de webhook verificando `200 OK` + gravação em `webhook_events`, execute o login OAuth, teste banco/Redis e valide `/healthz` e `/readyz`.

## 6. Fallback Automático entre Camadas

Se um servidor MCP retornar erro de permissão ou não cobrir uma operação, caia para a CLI oficial; se a CLI não cobrir, opere o painel via Computer Use; só peça ação manual do usuário diante de bloqueio real de autenticação, permissão administrativa ou faturamento.
