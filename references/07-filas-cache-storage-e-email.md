# Filas, Cache, Storage e E-mail Transacional

## Cache e Rate Limit (Redis vs Upstash)

- **Redis tradicional (TCP persistente):** escolha padrão para APIs long-lived em containers (Railway, Fly.io, ECS). Suporta pipelines, Lua scripts e streams com latência sub-milissegundo na mesma rede privada.
- **Upstash Redis (REST/HTTP):** escolha obrigatória para ambientes serverless e edge (Cloudflare Workers, Vercel Functions, AWS Lambda) onde conexões TCP tradicionais esgotam pools rapidamente. Excelente como *secondary storage* de sessões (ex.: Better Auth) e rate limit distribuído na borda.
- **Política de TTL obrigatório:** nenhuma chave entra no Redis sem expiração (`EX`/`PX`), salvo filas gerenciadas por biblioteca. Adicione jitter de 5% a 15% no TTL para evitar *cache stampede* (thundering herd) quando milhares de chaves expiram no mesmo segundo.
- **Invalidação segura:** prefira *cache-aside* com invalidação explícita após commit da transação SQL (nunca antes). Para coleções paginadas ou permissões sensíveis, versione o prefixo da chave (`tenant:{id}:v{n}:recurso`) em vez de rodar `KEYS *` em produção.
- **Rate limit em camadas:** aplique sliding window por IP nas rotas públicas de auth e por `user_id`/`tenant_id` nas rotas autenticadas. Em falha transitória do Redis, defina política explícita: *fail-closed* em login/pagamentos e *fail-open* com alerta em leitura pública.
- **Limites de memória e despejo:** configure `maxmemory` explícito e política `allkeys-lru` para instâncias exclusivas de cache. Nunca misture instância de cache com instância de fila (BullMQ exige `noeviction` para não perder jobs silenciosamente).

## Filas e Jobs Assíncronos

Todo trabalho acima de 300 ms ou sujeito a falhas externas (webhooks, PDFs, IA, sincronizações, e-mail) sai do ciclo HTTP e entra em fila.

| Ferramenta | Melhor Encaixe | Observação Operacional |
| :--- | :--- | :--- |
| **BullMQ** | Node.js/TypeScript com Redis TCP dedicado | Controle fino de concorrência, prioridades, jobs atrasados e fluxos pai-filho |
| **Upstash QStash** | Serverless/Edge sem worker persistente | Entrega via HTTP assinado com retry automático e agendamento cron |
| **Cloudflare Queues** | Workers no ecossistema Cloudflare | Consumo em lote (batch) com custo previsível e zero egress interno |
| **AWS SQS** | Arquiteturas AWS de alta escala | Padrão de mercado; use FIFO só quando ordem estrita justificar limite de throughput |
| **Supabase Queues (`pgmq`)** | Stack enxuta centrada em Postgres | Evita infra extra no início; mantenha payload leve para não inflar o banco |

- **Idempotência obrigatória:** todo job recebe `idempotency_key` determinística (ex.: `invoice:{id}:pdf:v1`). O worker verifica e grava a execução em tabela de controle ou chave atômica antes de aplicar efeito colateral externo.
- **Retry com backoff exponencial + jitter:** configure tentativas limitadas (ex.: 5 a 8) com atraso crescente e ruído aleatório (`base * 2^attempt + random`) para não derrubar APIs parceiras durante recuperação.
- **Dead-Letter Queue (DLQ):** jobs esgotados ou com erro 4xx não recuperável vão para a DLQ com payload, stack resumida e contagem de tentativas. Monitore tamanho da DLQ com alerta e tenha comando seguro de *replay*.
- **Locks distribuídos:** proteja rotinas críticas (cobrança recorrente, fechamento de estoque) com lock por chave de recurso e TTL maior que o tempo esperado do job, renovando ou validando *fencing token* no banco.
- **Payload enxuto:** passe IDs de referência e versão do evento na fila, nunca objetos gigantes ou PII completa. O worker busca o estado atualizado no banco ao processar e respeita `visibility timeout` maior que o tempo máximo de execução.

## Storage Seguro de Arquivos

Nunca faça streaming de uploads grandes atravessando a RAM do servidor da API.

- **Provedores recomendados:** **Cloudflare R2** (API compatível com S3 e zero custo de egress), **Amazon S3** (ecossistema maduro e políticas IAM granulares) e **Supabase Storage** (prático quando já usa Postgres/Auth do Supabase).
- **Fluxo com presigned URLs:** o cliente solicita permissão à API; o backend valida autenticação, cota do tenant, extensão e tamanho máximo, gera uma URL pré-assinada de vida curta (60 s a 300 s) com `Content-Length` e `Content-Type` restritos e retorna ao cliente para upload direto ao bucket.
- **Validação de MIME real (magic bytes):** nunca confie no header `Content-Type` enviado pelo navegador. Após o upload (via evento do bucket ou confirmação assíncrona), um worker inspeciona os primeiros bytes reais (*magic bytes*) do arquivo, rejeita falsificações (ex.: HTML/SVG disfarçado de PNG) e só então marca o anexo como ativo.
- **Isolamento por tenant e privacidade:** prefixe todas as chaves com `tenants/{tenant_id}/{entity}/{uuid}.{ext}` (nunca use o nome original do arquivo como chave). Buckets privados ficam bloqueados ao público e servem arquivos apenas via *presigned GET* temporária ou proxy autenticado com verificação de posse.
- **Limpeza de órfãos e entrega segura:** crie rotina periódica para apagar uploads iniciados e nunca confirmados após 24 h. Para downloads de arquivos enviados por usuários, force `Content-Disposition: attachment` e `X-Content-Type-Options: nosniff` para bloquear execução de script no domínio.

## E-mail Transacional

Para codificação visual de templates HTML responsivos (Outlook MSO/VML, dark mode e compatibilidade de clientes), delegue para `criar-sites-e-web-apps`; mantenha aqui apenas o disparo e a infraestrutura de entrega no servidor.

- **Provedores:** **Resend** (DX moderna, ótimo para times Node/TS), **Postmark** (entregabilidade transacional rigorosa e baixa latência) e **Amazon SES** (menor custo em alto volume com controle de IP/reputação).
- **Fora do caminho crítico síncrono:** enfileire todo disparo de e-mail para execução em worker. Se um fluxo exigir envio imediato (ex.: código OTP), imponha timeout curto (3 s a 5 s) com fallback para fila, sem nunca bloquear o cadastro ou pagamento por lentidão do provedor SMTP/HTTP.
- **Autenticação de domínio:** configure **SPF**, **DKIM** e **DMARC** (`p=quarantine` ou `p=reject` após validação) em subdomínio dedicado (ex.: `mail.dominio.com`) para proteger a reputação do domínio principal.
- **Webhooks de entrega e supressão:** processe webhooks de *hard bounce*, reclamação de spam (*complaint*) e descadastro. Marque imediatamente o endereço em lista de supressão no banco para interromper envios futuros e evitar bloqueio da conta no provedor.
- **Separação de fluxos:** nunca misture e-mails transacionais críticos (redefinição de senha, nota fiscal, alerta de segurança) com campanhas de marketing no mesmo remetente ou stream de envio.

## Checklist de Produção

- Redis de cache separado do Redis de filas (`noeviction` nas filas).
- Todo job possui `idempotency_key`, backoff exponencial com jitter e destino DLQ monitorado.
- Uploads passam direto do cliente ao bucket via *presigned URL* com validação posterior de *magic bytes*.
- E-mails transacionais rodam em fila com SPF/DKIM/DMARC ativos e webhook de supressão de bounces.
