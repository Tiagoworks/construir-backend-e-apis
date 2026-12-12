# Protocolo Complexo de Parada de Subagentes

Aplique esta máquina de estados rígida ao construir ou integrar um backend com equipe de subagentes (para auditoria multi-domínio de repositório inteiro já existente, delegue para `cyclic-worker-team`). **Proíba parada prematura:** autorize a entrega somente quando todas as 6 condições comportamentais abaixo forem satisfeitas simultaneamente.

## Papéis e Segregação de Poder

- **Construtor Blue:** implementa rotas, schemas, migrações, filas e testes. Nunca valida o próprio código para fins de parada.
- **Auditor Red (Segurança/Dados):** ataca autenticação, autorização (IDOR/BOLA), isolamento multi-tenant, validação de entrada, segredos e integridade transacional.
- **Verificador de Contrato/Runtime (Oráculo):** executa build, typecheck, migrações, testes de contrato/integração e checks de runtime, anexando saídas reais no ledger.
- **Juiz Imparcial:** atua em modo estritamente **somente leitura** (nunca edita código). Audita o ledger completo, arbitra conflitos e é o único papel autorizado a emitir o selo `PARADA_AUTORIZADA`.

## Máquina de Estados do Ciclo Autônomo

```text
CONSTRUCAO -> VERIFICACAO_CEGA_1 -> VERIFICACAO_CEGA_2 -> AUDITORIA_JUIZ -> PARADA_AUTORIZADA
     ^                |                    |                    |
     | (qualquer VETO, achado >= Medio,    | (reabertura ou     | (falha em qualquer
     |  voto sem evidencia ou drift)       |  regressao zera    |  dos 6 criterios)
     +----------------+--------------------+--------------------+
     |                                     | (mesma regra/arquivo falha 2x)
     | (plano estrutural aprovado)         v
     +----------------------------- TRAVA_CAUSA_RAIZ --(2a entrada mesma causa)--> PARADA_BLOQUEADA_COM_PENDENCIAS
```

## As 6 Condições Obrigatórias de Parada (AND Lógico)

A transição para `PARADA_AUTORIZADA` só ocorre quando **C1 AND C2 AND C3 AND C4 AND C5 AND C6** forem verdadeiras no mesmo snapshot de código:

1. **Quórum Unânime Sem Veto (`VETO = 0`):** todos os 4 papéis (Construtor Blue, Auditor Red, Verificador/Oráculo e Juiz Imparcial) devem registrar status explícito no ciclo atual sem nenhum veto aberto. Qualquer `VETO` emitido por qualquer papel bloqueia a parada automaticamente até ser fechado com evidência.
2. **Convergência Cega em 2 Ciclos Consecutivos (`clean_streak >= 2`):** após a última alteração de código, schema ou configuração, duas rodadas consecutivas executadas por subagentes cegos (que não participaram da edição avaliada) precisam encerrar com **0 achados Críticos, Altos ou Médios**. Qualquer nova edição, hotfix ou bug reaberto zera imediatamente `clean_streak = 0`.
3. **Saturação de Evidência Executada e Anti-Fraude (Zero Aprovação por Leitura):** nenhum subagente pode aprovar apenas lendo arquivos ou parafraseando resultados. O Oráculo precisa anexar ao ledger o comando e o `stdout`/`stderr` literais com contagens explícitas (`passed`, `failed = 0`, `skipped = 0`) de: build e typecheck limpos, migração SQL aplicada sem lock destrutivo, testes de contrato/integração, teste explícito de `401` (sem auth) e `403`/`404` anti-IDOR entre tenants (conforme política de não enumeração) e teste de idempotência de webhook/job. Itens inexistentes no escopo (ex.: backend stateless sem SQL ou webhook) podem ser marcados como `N/A` no ledger apenas com justificativa factual aprovada pelo Juiz. Voto sem saída literal ou com deleção/enfraquecimento de testes (`.skip`/remoção de asserção no `git diff`) é descartado como **INVÁLIDO** e rebaixa o ciclo para `CONSTRUCAO`.
4. **Invariante Anti-Regressão e Zero Oscilação (Anti-Ping-Pong):** toda falha fechada entra no ledger com `id`, `arquivo`, `regra` e `teste_regressao`. Se uma correção reintroduzir falha já fechada ou se o mesmo arquivo/regra falhar 2 vezes por correções conflitantes, o fluxo entra em `TRAVA_CAUSA_RAIZ`: edições pontuais são suspensas, o Juiz exige plano estrutural antes de voltar a `CONSTRUCAO` e `clean_streak` volta a `0`. Se a mesma causa raiz disparar `TRAVA_CAUSA_RAIZ` pela 2a vez após o plano estrutural, o ciclo escala para `PARADA_BLOQUEADA_COM_PENDENCIAS` com escalonamento humano obrigatório.
5. **Concordância Estrutural Contrato-Código-Teste (Zero Drift):** o `git diff` real, o schema do banco/ORM, os schemas de validação (OpenAPI/Zod/Pydantic) e a suíte de testes devem estar 100% sincronizados. Qualquer campo documentado sem validação, coluna sem migração ou comportamento testado com mock divergente do contrato gera veto imediato por drift.
6. **Decisão Final do Juiz Imparcial:** cumpridas C1 a C5, o Juiz (sem histórico de escrita no repositório) confere o hash do snapshot, valida que todos os votos pertencem ao mesmo estado de código e emite o selo final `PARADA_AUTORIZADA`. Sem esse selo explícito no ledger, a entrega permanece bloqueada.

## Estrutura Mínima do Ledger de Auditoria

| Campo | Regra de Validação |
| :--- | :--- |
| `snapshot_hash` | Hash ou timestamp único do estado do código; muda a cada edição e invalida votos anteriores |
| `clean_streak` | Inteiro iniciado em `0`; só incrementa após rodada cega completa sem achados >= Médio |
| `vetos_abertos` | Lista de vetos ativos com papel autor e motivo; deve estar vazia (`0`) para parar |
| `evidencias_oraculo` | Comandos, `exit 0`, `stdout`/`stderr` literais (`failed = 0`, `skipped = 0`) ou `N/A` aprovado pelo Juiz |
| `falhas_fechadas` | Histórico imutável para detectar regressão e acionar `TRAVA_CAUSA_RAIZ` em recorrência |
| `selo_juiz` | `BLOQUEADO` durante os ciclos; muda para `PARADA_AUTORIZADA` (sucesso) ou `PARADA_BLOQUEADA_COM_PENDENCIAS` (bloqueio externo ou 2a trava de causa raiz) |

## Proibições Absolutas de Encerramento

- **Nunca encerrar por fadiga ou limite arbitrário:** falta de tempo ou cansaço de iteração não substitui `clean_streak >= 2`. Se um bloqueio externo impedir execução de testes (ex.: credencial ausente), o estado final é `PARADA_BLOQUEADA_COM_PENDENCIAS`, nunca `PARADA_AUTORIZADA`.
- **Nunca aceitar aprovação tácita:** silêncio de subagente ou resposta genérica ("parece bom") conta como voto ausente e mantém o loop ativo.
- **Nunca reaproveitar evidência antiga:** qualquer edição posterior invalida automaticamente os testes da rodada anterior e exige reexecução completa pelo Oráculo.
