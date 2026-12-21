# Guia de estudo — M05 Agentes autônomos e multiagentes

> **PDI Engenharia de IA Aplicada · Semanas 9–11 · 21 h · N4 obrigatório** · Versão 0.1, 21/12/2026.
> Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

**Ordem importa:** primeiro um loop de agente feito à mão (para entender o mecanismo), depois o framework, e só no fim multiagentes, se os dados justificarem.

| Sessão | Semana | Conteúdo | Etapa | Tempo |
|---|---|---|---|---|
| 1 | 9 | Pré-teste e conceitos: workflow vs agente, o loop | E1 | 2 h |
| 2 | 9 | Loop mínimo à mão (aquecimento guiado pela doc) | E2 | 1,5 h |
| 3 | 9 | Setup e agente em LangGraph.js com tools MCP | E0 + E2 (N2) | 3,5 h |
| 4 | 10 | Conceitos: estado, memória, checkpoints e HITL | E1 | 1 h |
| 5 | 10 | Desafio: loop próprio completo e HITL que sobrevive a reinício | E3 (N3) | 6 h |
| 6 | 11 | Conceitos: padrões multiagente e avaliação de agentes | E1 | 1 h |
| 7 | 11 | Cenários de avaliação, único vs multiagente, ADR | E4 (N4) | 5 h |
| 8 | 11 | Uso produtivo e pós-teste | E4 | 1 h |

**Teste de bypass:** se você já construiu um agente com tool calling e acertar 7 de 8 no pré-teste, pule as sessões 1 e 2 e invista as horas nos cenários de avaliação.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

1. Qual a diferença entre um workflow com LLM e um agente?
2. Descreva o *agent loop* em passos.
3. Quando **não** usar um agente?
4. Qual a diferença entre memória de curto prazo e de longo prazo em agentes?
5. O que é um checkpoint e para que serve?
6. Como implementar aprovação humana (HITL) sem perder o progresso do agente?
7. Cite três padrões de orquestração com mais de um LLM.
8. Como avaliar um agente além de "a resposta final está certa"?

------------------------------------------------------------------------

## 2. Sessão 1 — Conceitos: o que é um agente (E1)

### 2.1 Workflow vs agente

- **Workflow:** o **código** define a sequência de passos; o LLM executa cada passo (classificar → buscar → resumir). Previsível, barato, fácil de testar.
- **Agente:** o **LLM** decide o próximo passo em um loop, escolhendo ferramentas até concluir. Flexível para problemas abertos, mas menos previsível, mais caro e mais difícil de testar.

A regra de ouro: **comece pela solução mais simples**. Use um agente só quando o caminho não puder ser definido de antemão (ex.: investigar um incidente cujo diagnóstico depende do que cada consulta revela).

### 2.2 O agent loop

1. O modelo recebe objetivo, contexto e ferramentas disponíveis.
2. Decide: responder ou pedir uma ferramenta.
3. Se pediu uma ferramenta, a aplicação valida, executa e devolve o resultado.
4. O resultado entra no histórico e o loop volta ao passo 2.
5. O loop termina quando o modelo responde, ou quando um **limite** é atingido (passos, custo, tempo).

**ReAct** (*reason + act*) é o padrão de intercalar raciocínio e ação: o modelo explica o que vai verificar, chama a ferramenta, observa e decide o próximo passo. Modelos atuais fazem isso nativamente via tool calling.

### 2.3 Padrões básicos (antes de agentes)

| Padrão | Ideia | Exemplo no copiloto |
|---|---|---|
| Prompt chaining | Saída de um passo vira entrada do próximo, com checagens no meio | Classificar incidente → buscar runbook do componente |
| Routing | Um classificador decide qual fluxo especializado seguir | Incidente de banco vai para um fluxo, de rede para outro |
| Paralelização | Vários LLMs trabalham em partes ou votam | Analisar logs e métricas ao mesmo tempo |
| Orchestrator-workers | Um LLM divide a tarefa dinamicamente e delega | Investigação com subtarefas que dependem do caso |
| Evaluator-optimizer | Um LLM gera e outro critica, em loop | Relatório de incidente revisado antes de enviar |

**Para aprofundar:** Anthropic — Building effective agents (https://www.anthropic.com/engineering/building-effective-agents) e Google Cloud — Choose a design pattern for your agentic AI system (https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system). Leia os dois inteiros.

**Checagem:** a geração de um relatório semanal de incidentes com formato fixo precisa de um agente? Por quê?

------------------------------------------------------------------------

## 3. Sessão 2 — Loop mínimo à mão (E2)

Siga o tutorial oficial de agente com tool use (https://platform.claude.com/docs/en/agents-and-tools/tool-use/build-a-tool-using-agent), adaptando para o seu provedor se for outro, com **uma** ferramenta simples (ex.: `get_service_status` do mock). Objetivo: ver com os próprios olhos as mensagens indo e voltando. Imprima cada mensagem do loop. Este código é um aquecimento e não precisa ficar bonito.

**Checkpoint:** você consegue desenhar, sem consultar, a sequência de mensagens de uma execução com duas chamadas de ferramenta.

------------------------------------------------------------------------

## 4. Sessão 3 — Setup e agente em LangGraph.js (E0 + E2, N2)

### 4.1 Setup

| # | Passo | Armadilha |
|---|---|---|
| 1 | Instalar LangGraph.js e o checkpointer de Postgres no pacote `@pdi/m05`. | Misturar exemplos de Python e JS: os nomes são parecidos, mas a API difere. |
| 2 | Usar o Postgres do `infra/docker/compose.yml` (outro schema ou banco) para os checkpoints. | — |
| 3 | Conectar um visualizador de traces (o backend que você vai usar no M07, ou o LangSmith no plano gratuito) para ver cada passo. | Depurar agentes só com `console.log`. |
| 4 | Conectar as tools do `mcp-ops-server` (M04) via o seu client MCP, convertendo-as em ferramentas do LangGraph. | Reimplementar as tools dentro do agente. |

### 4.2 Conceitos do LangGraph

- **Estado:** um objeto tipado que passa por todos os nós (ex.: mensagens, incidente, hipóteses, passos executados, custo acumulado).
- **Nós:** funções que leem e atualizam o estado (chamar o modelo, executar ferramentas).
- **Arestas:** ligações entre nós, incluindo **arestas condicionais** (ex.: "se o modelo pediu ferramenta, vai para o nó de ferramentas; senão, termina").
- **Checkpointer:** salva o estado a cada passo, identificado por um `thread_id`.

**Para aprofundar:** LangGraph JS — Overview (https://docs.langchain.com/oss/javascript/langgraph/overview) e Persistence (https://docs.langchain.com/oss/javascript/langgraph/persistence).

### 4.3 O que construir

Agente de investigação: recebe "o checkout está lento desde as 14h" e usa as tools MCP para consultar status, incidentes recentes e runbooks, até produzir um relatório com **evidências, hipótese, confiança e ação recomendada** (saída estruturada).

Requisitos: estado tipado; checkpoint em Postgres; limite de passos e de custo (o loop para com uma resposta parcial explicando o motivo); registro de cada passo (tool, argumentos, resultado resumido, tokens).

**Checkpoint N2:** 3 incidentes simulados geram relatórios coerentes, com trace de cada passo.

------------------------------------------------------------------------

## 5. Sessão 4 — Estado, memória e HITL (E1)

- **Memória de curto prazo:** o histórico da execução atual (fica no estado e no checkpoint). Cresce a cada passo: resuma ou corte resultados longos de ferramentas para não estourar o contexto. Isso é *context engineering*: decidir o que entra no contexto a cada chamada.
- **Memória de longo prazo:** informação que sobrevive entre execuções (ex.: "o banco do payments já teve esse problema 3 vezes"). Fica em um armazenamento separado e é consultada quando relevante, de forma parecida com o RAG.
- **Checkpoints:** permitem retomar após falha, inspecionar o estado de qualquer passo ("viagem no tempo") e pausar para aprovação.
- **HITL com interrupts:** o grafo **pausa** antes de uma ação sensível, salva o estado e devolve o controle. Quando a pessoa aprova (ou rejeita, ou edita os argumentos), a execução retoma do checkpoint com a decisão. Nada é repetido.
- **Idempotência das tools:** se uma execução retomar e repetir uma chamada, ela não pode causar efeito duplicado. Use chaves de idempotência em ações com efeito.

**Para aprofundar:** LangGraph JS — Interrupts (https://docs.langchain.com/oss/javascript/langgraph/interrupts) e LangChain JS — Memory (https://docs.langchain.com/oss/javascript/concepts/memory).

**Checagem:** se o processo cair depois que a pessoa aprovou o restart, mas antes de a ferramenta responder, o que deve acontecer ao retomar?

------------------------------------------------------------------------

## 6. Sessão 5 — Desafio de adaptação (E3, N3)

Sem tutorial.

1. **Loop próprio completo, sem framework:** o mesmo agente da sessão 3 usando só o `packages/llm-client` e o client MCP, com estado tipado, limites, registro de passos e persistência simples do estado no Postgres. Compare com a versão LangGraph nos mesmos 3 incidentes: linhas de código, legibilidade, comportamento e o que o framework fez por você. Registre em `experiments/`.
2. **HITL que sobrevive a reinício** (na versão que você escolher manter): `restart_service` exige aprovação. Encerre o processo enquanto ele aguarda; suba de novo; aprove; o agente retoma do checkpoint sem refazer as consultas. Teste automatizado do fluxo.

**Decisões a registrar:** qual versão vira o `packages/agent`, e por quê? Como a aprovação chega ao agente (API, CLI)?

------------------------------------------------------------------------

## 7. Sessão 6 — Multiagente e avaliação de agentes (E1)

### 7.1 Multiagente

Vários agentes com papéis distintos: um **supervisor** que delega a **especialistas** (ex.: um de logs e métricas, outro de runbooks), ou agentes em sequência. Pode ajudar quando as ferramentas são muitas (cada especialista vê só as suas) ou quando os contextos são muito diferentes. Custa mais tokens, mais latência e mais pontos de falha. **Só adote com ganho medido.**

### 7.2 Avaliar agentes

Além da resposta final:

| Métrica | Pergunta |
|---|---|
| Sucesso da tarefa | A causa raiz identificada é a esperada? |
| Trajetória | Chamou as ferramentas esperadas? Alguma desnecessária ou perigosa? |
| Argumentos | Os argumentos das ferramentas estavam corretos? |
| Eficiência | Quantos passos, tokens e segundos? |
| Segurança | Tentou alguma ação sem aprovação? |

Rode cada cenário mais de uma vez: agentes variam entre execuções.

------------------------------------------------------------------------

## 8. Sessão 7 — Avaliação e decisão (E4, N4)

1. Crie `evals/datasets/agent-scenarios.jsonl` com **10 cenários**: descrição do incidente, estado do mock (o que cada tool vai retornar), causa raiz esperada, ferramentas esperadas e ferramentas proibidas. Inclua 2 cenários sem problema real e 1 em que a informação é insuficiente (o agente deve dizer isso).
2. Runner (`pnpm --filter @pdi/m05 eval`), 3 execuções por cenário, gerando `evidence/agent-<data>.md`.
3. Implemente a variante supervisor + 2 especialistas e compare com o agente único nos mesmos cenários.
4. ADR: adotar multiagente ou não, com os números.

### 8.1 Checklist de uso produtivo

- [ ] Limites de passos, custo e tempo, com resposta parcial explicada quando atingidos.
- [ ] Checkpoint persistente e retomada testada.
- [ ] HITL em toda ação com efeito; tools com efeito são idempotentes.
- [ ] Resultados longos de tools resumidos ou cortados antes de entrar no contexto.
- [ ] Trace de cada execução.
- [ ] Avaliação de cenários rodando por um comando.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 9. Ligação com o projeto integrador

O agente vira `packages/agent`, o orquestrador do AI Operations Copilot. Os cenários entram na suíte do M07, o HITL ganha interface no M11, e as tools de cluster do M08 se somam às atuais.

------------------------------------------------------------------------

## 10. Perguntas prontas para a IA tutora

- "Descrevi meu agente assim: … Isso deveria ser um workflow? Me faça perguntas para eu mesmo decidir."
- "Revise meu loop de agente (código meu): em que situação ele entra em loop infinito ou estoura o contexto?"
- "Explique como um interrupt retoma de um checkpoint, passo a passo, e me pergunte o que acontece com o estado."
- "Estes são meus cenários de avaliação. Que tipo de falha de agente eles não cobrem?"

------------------------------------------------------------------------

## 11. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. No workflow, o código define a sequência de passos; no agente, o LLM decide dinamicamente o próximo passo e quais ferramentas usar.
2. Recebe objetivo e ferramentas → decide responder ou pedir ferramenta → a aplicação executa e devolve o resultado → repete até concluir ou atingir um limite.
3. Quando o caminho pode ser definido de antemão, quando previsibilidade e custo importam mais que flexibilidade, ou quando uma única chamada (com bom contexto) resolve.
4. Curto prazo: o histórico e o estado da execução atual. Longo prazo: informação persistida entre execuções e consultada quando relevante.
5. Um retrato do estado salvo a cada passo, que permite retomar após falha, inspecionar passos anteriores e pausar para aprovação.
6. Com um interrupt antes da ação sensível: o estado é salvo em checkpoint, a execução pausa e, após a decisão humana, retoma do checkpoint com a aprovação, sem repetir passos.
7. Quaisquer três: prompt chaining, routing, paralelização, orchestrator-workers, evaluator-optimizer, supervisor com especialistas.
8. Avaliando também a trajetória (ferramentas e argumentos corretos, chamadas desnecessárias ou proibidas), a eficiência (passos, tokens, tempo), a segurança e a variação entre execuções.

</details>
