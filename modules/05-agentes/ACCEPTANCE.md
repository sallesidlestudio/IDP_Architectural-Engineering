# M05 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## Agentes autônomos e multiagentes

**Semanas:** 9–11 · **Horas:** 21 (4 estudo · 12 prática · 5 avaliação e documentação) · **Prioridade:** alta · **N4 obrigatório**

**Problema real:** automatizar a investigação de um incidente em vários passos (consultar status, buscar runbook, ler incidentes parecidos, propor ação) sem perder o controle: com limite de custo, rastreabilidade e aprovação humana para ações com efeito.

**Materiais:** os da v1 (Google Cloud Agent Design Patterns, LangGraph Overview e Persistence, LangChain Academy). Complemento sugerido: o artigo "Building effective agents" (Anthropic, 2024), pela distinção entre *workflow* e agente.

### Do setup ao uso produtivo

- **E0 Preparação:** LangGraph.js instalado, checkpointer em Postgres configurado e um visualizador de traces conectado (o mesmo backend que será usado no C07) para enxergar cada passo do agente.
- **Teste de bypass:** Se você já construiu um agente com tool calling, faça o teste N1 e comece pelo loop sem framework (N3).
- **E4 Uso produtivo (checklist):** Limites de passos e de custo; checkpoint persistente; HITL para ações com efeito; tools idempotentes; avaliação de cenários rodando por script.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: agent loop e ReAct; **quando não usar um agente** (workflow determinístico basta); memória de curto vs longo prazo; checkpoints; *interrupts* para aprovação humana; limites de passos e de orçamento; padrões routing, prompt chaining, orchestrator-workers e evaluator-optimizer. |
| **N2** (S9) | Agente único em LangGraph.js usando as tools do MCP server do C04, com estado tipado, checkpoint em Postgres, limite de passos e de custo, e registro de cada passo (pensamento resumido, tool chamada, argumentos, resultado). |
| **N3** (S10) | **Desafio de adaptação:** ver abaixo. |
| **N4** (S11) | Comparar agente único vs supervisor + 2 especialistas (logs e runbooks) em **10 cenários de incidente** com causa raiz esperada. Medir sucesso da tarefa, tool calls corretas, passos médios, tokens e latência. ADR-005: adotar multiagente só se houver ganho medido que pague o custo extra. |

### Desafio de adaptação (N3)

1. Reimplementar o mesmo fluxo **sem framework**: loop próprio (ordem de 200 linhas) usando o tool calling do provedor. Comparar com a versão LangGraph em código, legibilidade e comportamento nos mesmos cenários.
2. **HITL que sobrevive a reinício:** a tool `restart_service` exige aprovação. O processo é encerrado enquanto aguarda aprovação; ao subir de novo e aprovar, o agente retoma do checkpoint sem repetir os passos anteriores.

### Evidência verificável

- `eval/agent-scenarios.jsonl` (10 cenários) e `pnpm run eval:agent` gerando `evidence/agent-<data>.md`.
- Teste automatizado do fluxo de interrupção e retomada.
- `docs/adr/ADR-005-agente-unico-vs-multiagente.md` com a tabela comparativa.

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
- [ ] Tag `m05-concluido` criada
