# M02 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## APIs de IA e Prompt Engineering

**Semanas:** 2–3 · **Horas:** 14 (3 estudo · 8 prática · 3 avaliação e documentação)

**Problema real:** integrar um LLM a um sistema existente de forma que a resposta seja confiável (formato validado), a falha do provedor não derrube o sistema e o custo seja conhecido por requisição.

**Materiais:** os da v1 (Google Prompt Design Strategies, OpenAI Function Calling e Responses API). Complemento sugerido: a documentação de *structured outputs* e de *tool use* do provedor que você escolher no ADR-001.

### Do setup ao uso produtivo

- **E0 Preparação:** Projeto Node + TypeScript com `tsconfig` estrito, ESLint, Vitest, Zod e um framework HTTP (ex.: Fastify). Configuração por variáveis de ambiente validadas na inicialização. Primeiro workflow do GitHub Actions rodando lint e testes.
- **Teste de bypass:** Se você já construiu uma API REST em TypeScript com testes e CI, pule o E0 e comece pelo cliente LLM.
- **E4 Uso produtivo (checklist):** Logs estruturados (ex.: pino) com id de requisição; timeout em toda chamada externa; segredos só por variável de ambiente; testes na CI; custo por requisição exposto em log ou métrica; README com o passo a passo para rodar do zero.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: structured outputs vs "modo JSON" vs function calling; quando usar few-shot; quais erros devem ter retry (429, 5xx, timeout) e quais não (400, 401, 403); por que retry precisa de backoff exponencial com *jitter*; como estimar custo de uma chamada antes de fazê-la. |
| **N2** | API HTTP `POST /classify-incident` que recebe o texto de um incidente e devolve JSON validado por schema (ex.: Zod) com `severidade`, `componente`, `resumo` e `proximos_passos`. Tem timeout, retry com backoff e jitter, e log estruturado com tokens e custo por chamada. Testes unitários com o provedor simulado (mock) cobrindo sucesso, JSON inválido, 429 e timeout. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | Comparar 3 estratégias (zero-shot, few-shot, few-shot + schema estrito) em **15 casos rotulados**, o primeiro golden set do PDI. Medir acurácia de severidade, % de JSON válido, tokens médios e latência p50/p95. Registrar a escolha no ADR-002. |

### Desafio de adaptação (N3)

1. Criar uma **interface própria de provedor** (sem LangChain) e implementar 2 provedores. Quando o provedor A falhar (simule com injeção de falha configurável: 30% de 5xx e latência de 8 s), o sistema troca para o B automaticamente e registra a troca.
2. O schema muda: entra um campo obrigatório `categoria` com enum de 6 valores. O sistema precisa detectar saídas inválidas, pedir correção ao modelo **uma única vez** (*re-ask*) e expor a taxa de reparo em uma métrica.

### Evidência verificável

- `npm test` verde, incluindo os cenários de falha.
- `pnpm run eval:c02` gera `evidence/prompts-<data>.md` com a tabela comparativa.
- `eval/prompts-classificacao.jsonl` (15 casos) e `docs/adr/ADR-002-estrategia-de-prompt.md`.
- Log mostrando o fallback acontecendo sob falha injetada.

## Registro de status

| Nível | Status | Evidência (link) | Data |
| --- | --- | --- | --- |
| N1 | ⬜ | | |
| N2 | ⬜ | | |
| N3 | ⬜ | | |
| N4 | ⬜ | | |

## Fechamento

- [ ] N3 atingido (e N4, se for competência núcleo)
- [ ] README com instruções de reprodução testadas numa máquina limpa
- [ ] Código reaproveitável promovido para `packages/` (se aplicável)
- [ ] `PROGRESS.md` atualizado (incluindo etapas puladas por bypass)
- [ ] Tag `m02-concluido` criada
