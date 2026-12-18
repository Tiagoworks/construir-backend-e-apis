# Autenticação Moderna, Segurança e Resiliência

## 1. Provedores e Arquitetura de Autenticação

- **Better Auth (self-hosted open-source):** escolha preferencial quando você precisa de controle total sobre dados de identidade, custos previsíveis e compliance. Persiste usuários, contas, sessões e organizações diretamente no seu PostgreSQL (via Drizzle, Prisma ou Kysely). Configure `secondaryStorage` em **Redis** para leitura rápida de sessão e controle de rate limit sem sobrecarregar o banco principal.
- **Clerk (auth gerenciada):** ideal quando o time quer UI pronta (login, MFA, gestão de organizações) e menor manutenção operacional. Emita JWT com template customizado contendo `sub` e `org_id`; valide a assinatura via JWKS no backend (injetando `sub` e `org_id` via `SET LOCAL` na transação do PostgreSQL) ou na camada PostgREST/Supabase/Neon Authorize antes de expor claims nas políticas de **RLS**, pois o PostgreSQL não válida assinaturas JWT nativamente.
- **OAuth2 com PKCE:** obrigatório em SPAs, apps mobile e clientes públicos usando `code_challenge_method=S256`. Valide `state` (anti-CSRF) e `nonce` (em OpenID Connect) no callback, e armazene `code_verifier` em cookie `HttpOnly` de vida curta.
- **Magic Link:** gere token aleatório criptográfico de 256 bits, salve apenas o hash SHA-256 no banco, aplique expiração curta (10 a 15 minutos) e invalide imediatamente após o primeiro uso. Para impedir que scanners de e-mail (prefetch `GET` como Safe Links) consumam o link antes do usuário, faça o `GET` apenas renderizar uma tela de confirmação e consuma/invalide o token somente via ação explícita em `POST`. Proteja o endpoint de envio contra enumeração de contas retornando resposta genérica.
- **Passkeys (WebAuthn/FIDO2):** adote como método principal ou segundo fator resistente a phishing. Gere `challenge` único por tentativa com TTL curto no servidor, valide `origin`, `rpId` e contador de assinatura para detectar clonagem.

## 2. Sessões, Tokens e Senhas

- **Cookies de sessão em web apps:** prefira cookie com `HttpOnly; Secure; SameSite=Lax; Path=/` (e prefixo `__Host-` em produção HTTPS). Nunca armazene tokens de sessão ou refresh tokens em `localStorage` ou `sessionStorage`, pois qualquer falha de XSS exfiltra a credencial.
- **JWT de curta duração em APIs/mobile:** emita access token com TTL de 5 a 15 minutos assinado com `EdDSA` ou `RS256` (chave pública publicada via JWKS). Valide sempre `iss`, `aud`, `exp`, `nbf` e fixe explicitamente a lista de algoritmos aceitos (bloqueando `alg: none`).
- **Rotação de refresh token com detecção de reuso:** persista apenas o hash do refresh token vinculado a `family_id`, `user_id` e status (`active`, `rotated`, `revoked`).
  1. Ao renovar, emita novo par e marque o refresh token anterior como `rotated`.
  2. Se um token já marcado como `rotated` for reapresentado, considere a sessão comprometida e revogue imediatamente toda a `family_id`.
- **Hashing de senhas com Argon2id:** use sempre **Argon2id** (ex.: `memoryCost >= 64 MiB`, `timeCost >= 3`, `parallelism = 1` calibrado para ~200 ms no servidor) com salt aleatório único por senha. Proíba MD5, SHA-256 puro e `bcrypt` sem controle do limite de 72 bytes.

## 3. Autorização e Prevenção de Vulnerabilidades

- **Anti-IDOR / BOLA:** toda operação sobre recurso privado deve filtrar pelo `user_id` e `tenant_id` extraídos da sessão verificada no servidor, nunca por identificadores recebidos no body, query ou header customizado. Mantenha semântica consistente de status: `401` quando não autenticado, `403` quando autenticado sem permissão RBAC dentro do próprio tenant e `404` quando o recurso pertence a outro tenant ou não existe (evitando confirmar existência).
- **RBAC e isolamento multi-tenant:** modele papéis por organização (`owner`, `admin`, `member`, `viewer`) e verifique permissões explícitas no caso de uso. Combine autorização na camada de aplicação com **RLS** no PostgreSQL como defesa em profundidade.
- **Prevenção de SQL Injection:** use exclusivamente queries parametrizadas ou query builders/ORMs tipados. Para ordenação ou filtros dinâmicos (`ORDER BY`), mapeie a entrada contra uma allowlist fixa de colunas e direções (`asc`/`desc`), nunca interpole strings.
- **Prevenção de SSRF e DNS rebinding:** em webhooks de saída, importação de URLs ou pré-visualização de links, permita apenas `http`/`https`, bloqueie faixas privadas, reservadas, loopback, CGNAT, link-local, metadata cloud e IPv4 mapeado em IPv6 (`0.0.0.0/8`, `127.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `::1`, `fc00::/7`, `fe80::/10`, `::ffff:0:0/96`), conecte diretamente ao IP validado (DNS pinning ou hook customizado de `lookup`) e desative redirecionamentos automáticos ou revalide cada salto.
- **Proteção contra TOCTOU (`check-then-act`):** elimine o padrão inseguro de consultar com `SELECT` para depois decidir um `UPDATE`/`INSERT` fora de controle atômico:

```sql
-- Seguro: autoriza pelo tenant da sessão e evita corrida de saldo em uma única operação atômica
UPDATE wallets
SET balance_cents = balance_cents - $1
WHERE id = $2
  AND tenant_id = $3
  AND balance_cents >= $1
RETURNING balance_cents;
```

- **Constraints e locks transacionais:** use constraint `UNIQUE` no banco para unicidade de e-mail, slug, cupom e `Idempotency-Key` (tratando o código PostgreSQL `23505`), e `SELECT ... FOR UPDATE` dentro de transação quando múltiplas linhas exigirem coordenação.

## 4. Resiliência, Rate Limiting e Proteção de Bordas

- **Rate limiting por IP e usuário:** aplique sliding window ou token bucket em Redis. Defina políticas separadas: limites rígidos por IP e identificador em login, OTP, magic link e reset de senha; limites por `user_id`/`tenant_id` em rotas autenticadas. Retorne `429 Too Many Requests` com header `Retry-After`.
- **Timeouts explícitos:** defina timeout de conexão e de leitura em todo cliente HTTP (`fetch`/`httpx`), pool de banco e fila. Nenhuma chamada externa deve rodar sem prazo máximo; estabeleça orçamento de latência por requisição.
- **Circuit breaker e retries seguros:** aplique retry com backoff exponencial e jitter apenas em operações idempotentes diante de falhas transitórias (`502`, `503`, `504`, timeout de rede). Proteja dependências instáveis com **circuit breaker** (estados fechado, aberto e meio-aberto) para falhar rápido e evitar esgotamento de threads e conexões.
- **Higiene de segredos e webhooks:** nunca versione `.env`, valide assinaturas HMAC em webhooks com comparação em tempo constante (`timingSafeEqual`) e aplique `Strict-Transport-Security`, `X-Content-Type-Options: nosniff` e `Cache-Control: no-store` em respostas autenticadas.

## Checklist Mínimo

- [ ] Senhas em Argon2id, cookies `HttpOnly; Secure; SameSite=Lax` e sessões com rotação/revogação no servidor.
- [ ] Toda rota autenticada filtra por `user_id`/`tenant_id` no servidor (testada com `401` e `403`/`404` anti-IDOR).
- [ ] Rate limit aplicado em login/OTP/recuperação e URLs externas bloqueadas contra SSRF.
