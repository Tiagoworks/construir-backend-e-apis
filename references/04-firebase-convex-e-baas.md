# Firebase, Convex e BaaS Modernos

## Firebase (Google)

- **Firebase CLI e Emulators:** use `firebase login` (em CI, prefira Application Default Credentials em vez de `FIREBASE_TOKEN`), `firebase init`, `firebase apps:sdkconfig ANDROID [APP_ID]` para baixar `google-services.json`, `firebase emulators:start` (UI em `localhost:4000`; no emulador Android aponte o app para `10.0.2.2`) e `firebase deploy --only firestore:rules,functions` (em projetos com muitas funções, faça deploy em lotes de 10 ou menos para evitar HTTP 429/500).
- **Android nativo (SHA-1, SHA-256 e Credential Manager):**
  - **SHA-1 vs SHA-256:** cadastre o **SHA-1** para Google Sign-In e reCAPTCHA do Phone Auth, e o **SHA-256** para **Play Integrity** (App Check e Phone Auth). Após cadastrar o SHA-1 e ativar Google Sign-In, baixe novamente e substitua o `google-services.json`.
  - **Login com `androidx.credentials`:** em `GetGoogleIdOption` / `setServerClientId(...)`, informe sempre o **Web application OAuth 2.0 Client ID** (`R.string.default_web_client_id`), nunca o Android Client ID. No logout, execute `clearCredentialState` junto com `auth.signOut()`.
- **App Check com Play Integrity (contra abuso de cota):**
  - Para vincular Play Integrity no Play Console, a conta precisa de papel direto de **Owner** no projeto Cloud (pertencer a grupo Owner não basta).
  - Instalar o SDK não bloqueia tráfego automaticamente: monitore `Verified`/`Outdated client`/`Invalid` antes de ativar **Enforce** (leva até 15 min e quebra versões antigas sem SDK). Apps distribuídos fora da Play Store precisam ajustar vereditos (o padrão exige `PLAY_RECOGNIZED`). Use o **debug provider** em emuladores e CI. No **Firebase AI Logic** (Gemini API), o App Check já é aplicado automaticamente; ative tokens de uso único (`useLimitedUseAppCheckTokens: true`) e rate limit por usuário.
- **Cloud Firestore e Security Rules:**
  - Modele coleções pelos padrões de leitura da interface, evitando fan-out ilimitado.
  - **Rules não são filtros:** use `rules_version = '2'` (obrigatório para collection group queries). Se a query do cliente não incluir os mesmos filtros exigidos pela regra, a requisição inteira falha. Nunca publique `allow read, write: if true` nem confie apenas em `request.auth != null`; valide ownership (`resource.data.userId == request.auth.uid`), tipos e tamanho de payload. Lembre que Admin SDK / Server SDKs ignoram Rules e dependem de IAM.
- **Cloud Functions (v2 / Cloud Run):**
  - **Idempotência obrigatória:** triggers assíncronos têm entrega *at-least-once*. Com `retry: true`, erros não tratados retentam por até 7 dias; use `event.id` como chave de idempotência, valide estado em transação e capture erros permanentes com `catch`.
  - **Secrets e custos:** crie segredos com `firebase functions:secrets:set NOME` e declare `secrets: ["NOME"]` na função (sem isso, `process.env.NOME` chega `undefined`). Em `minInstances`, a concorrência no v2 exige pelo menos **1 CPU completa** (CPU fracionária desativa concorrência). Configure **Service-level spend caps** em Usage and billing para evitar surpresas.
- **Firebase SQL Connect e App Hosting:** **SQL Connect** (rebrand do Data Connect) oferece Postgres gerenciado no Cloud SQL com busca vetorial, operações GraphQL pré-declaradas (sem queries ad-hoc do cliente), SDKs tipados (Kotlin/iOS/Web) e emulador local PGlite (`10.0.2.2:9399`). **App Hosting** (plano Blaze) faz deploy full-stack/SSR (Next.js, Angular e outros) via GitHub -> Cloud Build -> Cloud Run + Cloud CDN + Secret Manager.
- **Cloud Storage e FCM:** proteja paths por usuário (`/users/{uid}/...`) validando `contentType`/tamanho, e use FCM para push iOS/Android limpando tokens inválidos retornados pela API.

## Convex

Backend reativo e transacional escrito 100% em TypeScript, onde banco, funções e realtime funcionam como unidade única.

- **Queries reativas:** funções puras de leitura que se inscrevem automaticamente nos documentos consultados; qualquer mutação relevante reexecuta a query e empurra o delta para os clientes conectados sem configurar canais manuais.
- **Mutations ACID:** executam com isolamento serializável (OCC). Leia, valide regras de negócio e grave no mesmo bloco sem gerenciar locks explícitos. Nunca faça chamadas HTTP externas dentro de uma mutation.
- **Actions:** camada destinada a efeitos colaterais externos (chamar Stripe, LLMs, e-mail, webhooks). Uma action busca dados via `ctx.runQuery` e persiste o resultado via `ctx.runMutation`.
- **Schema e recursos nativos:** declare tabelas e índices estritos com `defineSchema` e `defineTable` para inferência ponta a ponta no cliente. Conte com `vectorSearch` nativo para RAG/busca semântica, `crons.ts` para rotinas agendadas e File Storage integrado.

## PocketBase e Appwrite

Excelentes quando o objetivo é autonomia de infraestrutura, simplicidade operacional ou custo fixo previsível.

- **PocketBase:** binário único em Go com SQLite embarcado (modo WAL), autenticação, realtime via SSE, upload de arquivos e painel administrativo prontos em segundos. Ideal para MVPs rápidos, ferramentas internas e SaaS enxutos em uma única VPS de baixo custo. Avalie a troca quando precisar de escala horizontal multi-região ou escrita concorrente pesada.
- **Appwrite:** plataforma open source completa (self-hosted via Docker ou Appwrite Cloud) com Auth, Databases, Storage, Functions em múltiplos runtimes e Realtime. Boa escolha para equipes que querem experiência similar ao Firebase sem lock-in proprietário.

## Matriz Rápida de Decisão

| Plataforma | Modelo de Dados | Realtime e Offline | Melhor Cenário | Principal Ponto de Atenção |
| :--- | :--- | :--- | :--- | :--- |
| **Supabase** | Postgres relacional (SQL + RLS) | Realtime via WAL/Broadcast | SaaS B2B, consultas complexas, SQL padrão | Políticas RLS mal escritas e conexões em serverless |
| **Firebase** | NoSQL documental (Firestore) ou Postgres (SQL Connect) | Sync offline nativo + FCM | Apps mobile Android/iOS offline-first e push pesado | Custo por leitura mal modelada e App Check sem Enforce |
| **Convex** | Documental tipado em TS | Reatividade automática ponta a ponta | Apps colaborativos, IA/RAG e times Fullstack TS | Runtime acoplado ao Convex (source-available, sem SQL) |
| **PocketBase** | SQLite embarcado (Go) | SSE nativo leve | MVPs rápidos, custo fixo em VPS única | Escala vertical limitada a um nó principal |

## Regra Prática de Escolha

- **Precisa de SQL, joins complexos e portabilidade:** vá de Supabase ou Postgres dedicado.
- **App mobile nativo com offline-first, push FCM e App Check:** vá de Firebase.
- **Equipe TypeScript querendo velocidade máxima com realtime transacional:** vá de Convex.
- **MVP enxuto com orçamento fixo e zero burocracia de nuvem:** vá de PocketBase.
