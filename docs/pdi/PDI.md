# PDI — Engenharia de IA Aplicada | v2 (rascunho)

## Competências com critérios por nível e cronograma rebalanceado

> **Versão:** 2.2-rascunho · 21/12/2026 (S3, S5 e S6 confirmadas; trilha do setup ao uso produtivo e testes de bypass)
> **Base:** [`historico/PDI_v1.md`](historico/PDI_v1.md). Este documento substitui as seções 2 (Roadmap), 3 (Plano por competência) e 7 (Acompanhamento) da v1. As seções 4 a 6 e 8 da v1 continuam válidas, com os ajustes indicados aqui. Os materiais de estudo da v1 foram mantidos; este rascunho só acrescenta referências pontuais.
>
> Itens marcados como **[S#]** são suposições minhas e estão listados na seção 6 para você confirmar ou corrigir.

------------------------------------------------------------------------

> Os números de ADR citados neste plano (ADR-001, ADR-002…) são indicativos. No repositório, use o próximo número livre em `docs/adr/`.

## O que mudou em relação à v1

| Mudança | v1 | v2 |
|---|---|---|
| Critérios de aceite | 1 frase por competência | 4 níveis objetivos (N1 a N4) + desafio de adaptação + evidência verificável |
| MCP | 1 semana (S8) | 2 semanas (S7–8), com transporte remoto, autorização e client próprio |
| Arquitetura | 1 semana (S12) | 2 semanas (S13–14), com testes de caos e carga |
| DevOps/AIOps | 3 semanas (S15–17), 14 tópicos | 3 semanas (S16–18), depois de Arquitetura e Avaliação, com Terraform e Argo CD no escopo e cada semana com um foco |
| Fine-tuning e UX/Gestão | 1 semana cada | Meia semana cada (S21), com escopo enxuto, para abrir espaço ao C08 |
| Ponto de partida | Presume conhecimento prévio | Cada competência começa no setup do ambiente (E0) e vai até o uso produtivo (E4), com teste de bypass para pular o que você já domina |
| Consolidação | inexistente | 3 semanas dedicadas (S6, S12, S18) com *gates* objetivos |
| Avaliação | começa na S13 | começa na S2 (15 casos) e cresce em cada módulo até a suíte de ≥30 cenários em CI |
| Projeto integrador | só nas S21–24 | cada módulo entrega uma peça do integrador; S22–24 são integração, endurecimento e demo |
| UX/gestão | módulo isolado (S20) | S21, funcionando como *kickoff* do integrador (spec, backlog e protótipo) |

------------------------------------------------------------------------

# 1. Modelo de níveis de domínio

Todas as competências usam a mesma escala. Cada nível tem critérios próprios por competência (seção 3), mas o significado é sempre este:

| Nível | Nome | Pergunta que responde | Como se prova |
|---|---|---|---|
| **N1** | Compreensão | O que preciso saber? | Explicação escrita ou gravada **sem consultar material**, respondendo às perguntas de autoavaliação da competência. |
| **N2** | Implementação orientada | Consigo construir seguindo a documentação? | Código próprio no repositório (não um clone do tutorial), rodando com um comando e com testes automatizados passando. |
| **N3** | Implementação autônoma | Consigo adaptar a um cenário que o tutorial não cobre? | O **desafio de adaptação** resolvido sem tutorial passo a passo, com registro do que foi diferente e do que deu errado. |
| **N4** | Decisão justificada | Consigo escolher entre alternativas e defender a escolha? | Experimento comparando ≥2 alternativas com **dados medidos** e um ADR (Architecture Decision Record) com a decisão. |

### Regras de conclusão

1. **Uma competência só está concluída com N3.** N1 e N2 sozinhos indicam "em andamento".
2. **N4 é obrigatório nas competências núcleo:** C03 RAG, C04 MCP, C05 Agentes, C06 Arquitetura e C07 Avaliação. Nas demais é desejável **[S2]**.
3. **Regra anti-tutorial para o N3:** pode consultar a referência de API e a documentação oficial. Não pode seguir um tutorial ou exemplo que resolva o mesmo problema.
4. **IA como tutora, não como autora (confirmado):** todo o código de N2, N3 e N4 é escrito por você. A IA (chat ou assistente no editor) pode ser usada para:
   - **Tirar dúvidas conceituais** ("por que HNSW é mais rápido que IVFFlat?"), como faria com um mentor.
   - **Revisar código que você já escreveu**, pedindo críticas e não a versão corrigida. Você decide o que mudar e reescreve.
   - **Explicar uma mensagem de erro**, depois de você ter tentado entender por 15 minutos.
   - **Gerar dados sintéticos** (runbooks, postmortems, casos de teste e exemplos de fine-tuning), porque isso não é o objeto de estudo. Você revisa por amostragem.
   - **Gerar spec e backlog no C11**, porque usar IA nesse processo é o próprio tema do módulo.

   Não pode: autocompletar código, nem pedir a implementação de uma função, de um módulo ou da solução do desafio. Cada uso fica registrado no `LOG.md` (o que perguntou e o que aprendeu). Teste rápido: se você não conseguir reescrever o trecho do zero no dia seguinte, ele ainda não conta como seu.
5. **Autoavaliação N1 antes e depois:** no início do módulo, responda às perguntas de N1 sem estudar e guarde as respostas. No fim, responda de novo. A diferença é evidência de evolução.
6. **Evidência verificável** significa que outra pessoa consegue reproduzir: um comando, um teste ou um relatório gerado por script. Print de tela só complementa.

### Trilha de cada competência: do setup ao uso produtivo

O plano não presume conhecimento prévio. Toda competência percorre 5 etapas, e os níveis N1–N4 ficam distribuídos ao longo delas:

| Etapa | O que acontece | Nível associado |
|---|---|---|
| **E0 Preparação** | Instalar e configurar as ferramentas, criar contas e chaves, rodar o primeiro "olá mundo" e entender cada arquivo de configuração criado. | — |
| **E1 Conceitos** | Estudar os fundamentos na ordem do guia do módulo, antes de tocar em framework. | N1 |
| **E2 Primeiro uso guiado** | Construir a versão básica seguindo a documentação oficial. | N2 |
| **E3 Uso realista** | Resolver o desafio de adaptação, sem tutorial. | N3 |
| **E4 Uso produtivo** | Deixar o que foi construído pronto para operar: testes, configuração por ambiente, segredos fora do código, observabilidade, custo, segurança e deploy. Depois, comparar alternativas e decidir. | N3 e N4 |

O bloco **"Do setup ao uso produtivo"** de cada competência (seção 3) detalha E0 e E4, que são as etapas que costumam ficar de fora dos tutoriais.

### Teste de bypass: flexibilidade para o que você já domina

Cada competência tem um **teste de bypass**: uma tarefa curta, feita sem consulta e com tempo limitado. Se passar, você pula as etapas indicadas e investe as horas economizadas no N3/N4 do mesmo módulo, ou adianta o próximo.

Regras:

1. O bypass vale **por etapa**, não pelo módulo inteiro: por exemplo, você pode pular o E0 de Docker e ainda fazer o E1 de Kubernetes.
2. O bypass nunca pula o N3: o desafio de adaptação é sempre obrigatório.
3. Registre no `PROGRESS.md` o que foi pulado, o resultado do teste e para onde foram as horas.
4. Se travar mais de 30 minutos em algo que você pulou, volte à etapa. Isso não é falha: é o teste funcionando.

### Nivelamento transversal (pré-requisitos) **[S12]**

Estes conhecimentos aparecem em vários módulos. Faça os testes de bypass antes da semana 1. Para o que não passar, use a **Semana 0 opcional** (4 a 10 h, fora das 24 semanas) ou faça o nivelamento logo antes do módulo que usa o conhecimento pela primeira vez.

| Pré-requisito | Usado a partir de | Teste de bypass (sem consulta) |
|---|---|---|
| Terminal Linux/bash | S1 | Em 15 min: navegar por pastas, criar e editar um arquivo, definir uma variável de ambiente, encadear 2 comandos com pipe e achar um processo pela porta. |
| Git e GitHub | S1 | Em 30 min: criar um repositório, abrir uma branch, fazer commit, abrir um PR e resolver um conflito de merge. |
| TypeScript e Node.js | S1 | Em 45 min: um script tipado que lê um JSON, chama uma API HTTP com `fetch`, usa `async/await`, trata erros e tem 1 teste com Vitest. |
| HTTP, REST e JSON | S2 | Explicar métodos, status codes (2xx, 4xx, 5xx), headers e idempotência, e fazer uma chamada com `curl` com header de autenticação. |
| Docker básico | S4 | Em 20 min: subir um Postgres em container com volume, conectar nele e escrever um `docker-compose.yml` com 2 serviços. |
| SQL e PostgreSQL | S4 | Em 30 min: criar 2 tabelas relacionadas, inserir dados, fazer um JOIN com filtro e criar um índice. |
| Python básico | S5 (Ragas, opcional) e S21 | Em 30 min: um notebook que lê um CSV com pandas, filtra linhas e chama uma função de uma biblioteca instalada com pip. |

### Estrutura de cada módulo no repositório

```text
modules/NN-slug/
├── README.md        # objetivo, status por nível, como reproduzir
├── GUIA.md          # guia de estudo do módulo (setup → conceitos → prática → uso produtivo)
├── ACCEPTANCE.md    # critérios N1–N4, desafio de adaptação e evidências
├── REFERENCES.md    # materiais curados e avaliação própria
├── notes/           # autoavaliação (antes/depois), LOG.md e notas de conceito
├── src/             # implementação
├── experiments/     # EXP-NN-*.md: hipótese → resultado
├── tests/           # testes automatizados
└── evidence/        # relatórios gerados, CSVs, prints, links de demo
```
ADRs ficam centralizados em `docs/adr/` e datasets de avaliação compartilhados em `evals/`.

------------------------------------------------------------------------

# 2. Cronograma rebalanceado (24 semanas)

**Base de esforço:** 7 h/semana (faixa de 6 a 8 h), total de 168 h **[S1]**.

| Semana | Bloco | Foco da semana | Entregável da semana | Horas |
|---|---|---|---|---|
| 1 | C01 Fundamentos | Tokens, contexto, decodificação, limitações | Experimento de contexto e custo + nota de escolha de modelo | 7 |
| 2 | C02 APIs e Prompt | Cliente LLM, structured outputs, erros | API `/classify-incident` com schema validado | 7 |
| 3 | C02 APIs e Prompt | Abstração de provedor, fallback, **1º golden set (15 casos)** | Comparação de 3 estratégias de prompt + ADR | 7 |
| 4 | C03 RAG | Ingestão, chunking, pgvector, citações | Pipeline RAG ponta a ponta | 7 |
| 5 | C03 RAG | **Avaliação de RAG (20 perguntas)**, hybrid search | Relatório de métricas + ADR de chunking/busca | 7 |
| **6** | **Consolidação 1** | Revisão C01–C03, refatoração, desafio cruzado | *Gate 1* (ver seção 4) | 7 |
| 7 | C04 MCP | Server stdio, tools, resource, Inspector | MCP server com 3 tools usando o RAG | 7 |
| 8 | C04 MCP | Streamable HTTP, autorização, client próprio, testes | Server remoto com auth + teste de seleção de tools | 7 |
| 9 | C05 Agentes | Agente único em LangGraph.js com tools MCP | Agente com estado e checkpoint | 7 |
| 10 | C05 Agentes | Loop próprio sem framework, HITL | Aprovação humana que sobrevive a reinício | 7 |
| 11 | C05 Agentes | **Avaliação de agente (10 cenários)**, único vs multiagente | Relatório comparativo + ADR | 7 |
| **12** | **Consolidação 2** | Revisão C04–C05, integrador v0 | *Gate 2* | 7 |
| 13 | C06 Arquitetura | C4, requisitos não funcionais, AI gateway | Documento de arquitetura + gateway mínimo | 7 |
| 14 | C06 Arquitetura | Caos, carga, assíncrono, custos | Relatório de caos/carga + 3 ADRs | 7 |
| 15 | C07 Avaliação e Obs. | OpenTelemetry, dashboard, **suíte ≥30 cenários em CI** | CI que bloqueia regressão | 7 |
| 16 | C08 DevOps/AIOps | Docker, Kubernetes local, Helm, CI | Stack rodando em kind com deploy pela CI | 7 |
| 17 | C08 DevOps/AIOps | Terraform e Argo CD (GitOps) | Ambiente recriado do zero com `terraform apply` + sync do Argo CD | 7 |
| 18 | C08 DevOps/AIOps | Prometheus/Grafana, incidentes injetados, agente de troubleshooting | 3 investigações documentadas | 7 |
| **19** | **Consolidação 3** | Revisão C06–C08, integrador v0.5 | *Gate 3* | 7 |
| 20 | C10 Segurança | Threat model, guardrails, red team automatizado | Suíte de 20 ataques + matriz de riscos | 7 |
| 21 | C09 Fine-tuning (½) + C11 UX/Gestão (½) | LoRA vs API; spec, backlog e protótipo | ADR-011 + backlog priorizado das S22–24 | 3,5 + 3,5 |
| 22 | Integrador | Integração ponta a ponta e deploy | Fluxo completo rodando no cluster | 7 |
| 23 | Integrador | Avaliação final, segurança, endurecimento | Relatório final de avaliação e segurança | 7 |
| 24 | Integrador | Documentação, demo, retrospectiva | Demo gravada + autoavaliação final | 7 |

### Trilha contínua de avaliação

A avaliação deixa de ser um módulo isolado e acompanha o plano desde o início:

| Semana | Conjunto | Tamanho | Métricas principais |
|---|---|---|---|
| 3 | `eval/prompts-classificacao.jsonl` | 15 casos rotulados | Acurácia de severidade, % JSON válido, tokens, p95 |
| 5 | `eval/rag-golden.jsonl` | 20 perguntas + 3 sem resposta | recall@5, MRR, faithfulness, abstenção correta |
| 8 | `eval/mcp-tool-selection.jsonl` | 15 prompts | % de escolha correta de tool |
| 11 | `eval/agent-scenarios.jsonl` | 10 cenários de incidente | Sucesso da tarefa, tool calls corretas, passos, custo |
| 15 | Suíte unificada em CI | ≥30 cenários (soma dos anteriores, deduplicados) | Gates de regressão |
| 20 | `eval/redteam.jsonl` | 20 ataques | % bloqueado, falsos positivos |
| 23 | Suíte final do integrador | ≥40 cenários | Todas as anteriores |

### Trilha contínua do projeto integrador (AI Operations Copilot)

| Módulo | Peça que entra no integrador |
|---|---|
| C01 | ADR-001: escolha do(s) modelo(s) |
| C02 | Cliente LLM com abstração de provedor, retry e contabilização de custo |
| C03 | Base de conhecimento (runbooks e postmortems) com busca e citações |
| C04 | MCP server com as ferramentas operacionais |
| C05 | Agente de investigação com checkpoint e HITL |
| C06 | AI gateway (router, cache, rate limit, circuit breaker) e arquitetura de referência |
| C07 | Instrumentação OpenTelemetry, dashboard e suíte de regressão em CI |
| C08 | Infraestrutura como código (Terraform), deploy GitOps (Argo CD) e ferramentas read-only de cluster, métricas e histórico de deploys |
| C09 | ADR: usar ou não fine-tuning (o mais provável é não usar, com dados) |
| C10 | Threat model, guardrails, red team e matriz de riscos |
| C11 | Interface, spec e backlog final |

------------------------------------------------------------------------

# 3. Competências

> **Domínio comum dos exercícios (confirmado):** todos os módulos usam o mesmo domínio fictício de operações (uma loja on-line com serviços `checkout`, `catalog`, `payments` e `postgres`). Assim, os entregáveis se acumulam no integrador em vez de serem descartáveis. O corpus é composto por 20–40 runbooks e postmortems gerados com IA e revisados por você e/ou documentação pública de troubleshooting (ex.: Kubernetes).

------------------------------------------------------------------------

## C01 — Fundamentos de IA e LLMs

**Semana:** 1 · **Horas:** 7 (2 estudo · 3,5 prática · 1,5 documentação) · **Prioridade:** alta

**Problema real que passo a resolver:** explicar a um time por que o modelo "inventou" uma resposta ou ignorou parte do contexto, e escolher modelo e parâmetros com base em custo, latência e limitações medidas, não em reputação.

**Materiais:** os da v1 (Karpathy, Intro to LLMs; Google ML Crash Course). Complemento: a documentação de tokenização e preços do provedor escolhido.

### Do setup ao uso produtivo

- **E0 Preparação:** Criar conta e chave de API no provedor escolhido e configurar um limite de gasto no painel. Guardar a chave em `.env`, com o `.env` no `.gitignore` desde o primeiro commit. Instalar Node.js LTS e `tsx`. Fazer a primeira chamada no playground do provedor e depois por script. Opcional: instalar Ollama para rodar um modelo local e comparar.
- **Teste de bypass:** Se você já chama uma API de LLM por script, pule o E0. Faça o teste N1 sem estudar: com ≥7 de 8 acertos, pule o E1 e vá direto ao desafio N3.
- **E4 Uso produtivo (checklist):** Limite de gasto ativo, chave fora do código e custo de cada chamada registrado em log desde o primeiro script.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Sem consulta, responder por escrito às 8 perguntas: (1) diferença entre IA, ML, DL e LLM; (2) o que é um token e por que pt-BR costuma gastar mais tokens que inglês; (3) intuição do mecanismo de attention; (4) o que é a janela de contexto e o que acontece quando ela estoura; (5) pré-treino vs fine-tuning vs alinhamento; (6) como temperature e top-p alteram a geração; (7) três causas de alucinação; (8) diferença de custo entre tokens de entrada e de saída. Critério: ≥7 de 8 corretas, conferidas contra as fontes. |
| **N2** | Script (`pnpm run exp:tokens`) que conta tokens de 3 textos (pt-BR, inglês, código) e chama um modelo 5 vezes para cada temperatura (0; 0,7; 1,2), salvando as saídas em `evidence/temperatura.csv`. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | ADR-001 escolhendo o modelo (ou par de modelos) do integrador com matriz ponderada: custo por 1.000 requisições calculado com preços atuais, latência p50 medida (10 chamadas), janela de contexto, privacidade de dados e opção local vs API. |

### Desafio de adaptação (N3)

**"Agulha no palheiro em português".** Pegue um documento técnico longo (≥30 páginas) e insira um fato inventado e verificável ("o timeout do serviço checkout é 4.731 ms") no início, no meio e no fim. Para cada posição, faça 10 perguntas sobre o fato a 2 modelos diferentes. Meça a taxa de acerto por posição, os tokens consumidos e o custo. Nenhum tutorial cobre este experimento exato em português com o seu documento: você precisa desenhar a medição.

### Evidência verificável

- `modules/01-fundamentos-llm/evidence/agulha.md` com tabela posição × modelo × acerto, gerada por `pnpm run exp:agulha`.
- `notes/autoavaliacao.md` com as respostas N1 de antes e depois.
- `docs/adr/ADR-001-escolha-de-modelo.md`.

------------------------------------------------------------------------

## C02 — APIs de IA e Prompt Engineering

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

------------------------------------------------------------------------

## C03 — RAG e Embeddings (avaliação começa aqui)

**Semanas:** 4–5 · **Horas:** 14 (3 estudo · 7 prática · 4 avaliação) · **Prioridade:** alta · **N4 obrigatório**

**Problema real:** responder perguntas operacionais ("como resolvo pool de conexões esgotado no payments?") com base em runbooks e postmortems, citando a fonte e dizendo "não sei" quando a resposta não está na base.

**Materiais:** os da v1 (freeCodeCamp RAG From Scratch, pgvector, Ragas, OpenAI Evaluation Best Practices). Complemento: a seção de *full-text search* da documentação do PostgreSQL, para a busca híbrida.

### Do setup ao uso produtivo

- **E0 Preparação:** Docker e Docker Compose instalados. Postgres com a extensão pgvector subindo pelo compose, com volume persistente. Um cliente SQL (psql ou DBeaver). Acesso a um modelo de embeddings (API ou local). Migrations versionadas desde a primeira tabela.
- **Teste de bypass:** Se você usa Postgres e Docker no dia a dia, pule o E0. Se já trabalhou com embeddings, faça o teste N1 e concentre as horas na avaliação.
- **E4 Uso produtivo (checklist):** Reindexação incremental (só documentos alterados, detectados por hash); índice HNSW criado por migration; avaliação rodando por script e gerando relatório; tratamento de documento corrompido sem derrubar a ingestão.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: estratégias de chunking (tamanho fixo com overlap vs estrutural por seção) e seus trade-offs; cosseno vs produto interno e quando a normalização importa; índices HNSW vs IVFFlat no pgvector; busca híbrida com Reciprocal Rank Fusion; reranking; diferença entre métricas de recuperação (recall@k, MRR) e de geração (faithfulness, relevância); 3 motivos pelos quais um RAG responde errado mesmo com o documento certo na base. |
| **N2** | Pipeline ingestão → chunking → embeddings → pgvector → busca → geração com citações no formato `[doc#chunk]`, subindo com `docker compose up`. **Avaliação obrigatória já neste nível:** golden set com 20 perguntas (com os chunks relevantes anotados e uma resposta de referência) e 3 perguntas sem resposta no corpus; script que calcula recall@5, MRR, faithfulness e abstenção correta. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | Experimento com ≥2 estratégias de chunking × (somente vetor vs híbrida), tabela com recall@5, faithfulness, latência e custo de indexação. ADR-003 com a escolha. Metas mínimas sugeridas **[S7]**: recall@5 ≥ 0,80; faithfulness ≥ 0,80; 3/3 abstenções corretas. |

### Desafio de adaptação (N3)

Adicionar à base um **tipo de documento que o tutorial não trata**: postmortems com tabelas de linha do tempo e blocos de código/log. Criar 5 perguntas novas que exigem **combinar dois documentos** (ex.: "o incidente de março seguiu o runbook de failover?"). Adaptar o chunking e/ou a recuperação até as perguntas novas funcionarem, **sem as métricas das 20 perguntas originais caírem** mais de 5 pontos. Implementar a busca híbrida usando o full-text search do próprio Postgres, sem biblioteca pronta de RAG.

### Juiz automático (LLM-as-judge)

Se usar um LLM para medir faithfulness (via Ragas ou juiz próprio), rotule manualmente 10 respostas e meça a concordância do juiz com você. Abaixo de 80%, ajuste o juiz antes de confiar nas métricas.

### Evidência verificável

- `pnpm run eval:rag` gera `evidence/rag-<data>.md` com métricas por pergunta e agregadas.
- `eval/rag-golden.jsonl` versionado.
- Tabela antes/depois do desafio N3 e `docs/adr/ADR-003-chunking-e-busca.md`.

------------------------------------------------------------------------

## C04 — MCP (Model Context Protocol)

**Semanas:** 7–8 (ampliado de 1 para 2) · **Horas:** 14 (3 estudo · 8 prática · 3 testes e documentação) · **Prioridade:** alta · **N4 obrigatório**

**Problema real:** expor capacidades internas (busca na base de conhecimento, status de serviços, incidentes recentes) de forma padronizada, para que qualquer host compatível as use com segurança e permissões controladas.

**Materiais:** os da v1 (documentação oficial do MCP e TypeScript SDK). Complementos: as seções de **Transports**, **Authorization** e **Security Best Practices** da especificação vigente, e o **MCP Inspector**. Confira a versão da especificação no início da semana 7 e use somente exemplos dessa versão.

### Do setup ao uso produtivo

- **E0 Preparação:** SDK oficial do MCP para TypeScript. MCP Inspector rodando via `npx`. Um host compatível instalado e configurado com o seu server (entender o arquivo de configuração do host). Conferir a versão da especificação vigente antes de começar.
- **Teste de bypass:** Se você já publicou um MCP server local, faça o teste N1 e vá direto à semana 8 (remoto, autorização e client próprio).
- **E4 Uso produtivo (checklist):** Server remoto com autenticação; autorização por tool; log de cada chamada com identidade e duração; timeouts; testes de contrato; contratos documentados em `TOOLS.md`.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: papéis de host, client e server; ciclo de vida da conexão (inicialização e negociação de capabilities); diferença entre tools, resources e prompts e **quem controla cada um** (modelo, aplicação, usuário); transportes stdio vs Streamable HTTP e quando usar cada um; como funciona a autorização de servidores remotos; 3 riscos específicos (ex.: *tool poisoning*, *confused deputy*, permissões excessivas). |
| **N2** (S7) | MCP server em TypeScript com o SDK oficial, via stdio, expondo 3 tools (`search_runbooks`, que usa o RAG do C03; `get_service_status`, que consulta uma API mock própria; `list_recent_incidents`) e 1 resource (runbook por URI). Entradas validadas por schema. Funcionando no MCP Inspector e em pelo menos um host. |
| **N3** (S8) | **Desafio de adaptação:** ver abaixo. |
| **N4** (S8) | Comparar 2 desenhos de tools (3 tools específicas vs 1 tool genérica com parâmetro `acao`) em 15 prompts: % de escolha correta da tool e dos argumentos pelo LLM. ADR-004 com a decisão de granularidade e com o critério de quando usar MCP vs function calling direto vs API REST. |

### Desafio de adaptação (N3)

1. Migrar o server para **Streamable HTTP**, como serviço remoto, com autenticação conforme a especificação vigente.
2. **Autorização por tool:** o perfil `leitor` só acessa consultas; o perfil `operador` acessa também uma tool `restart_service` (mock). Testes provam que o leitor recebe erro.
3. Escrever um **MCP client próprio** em TypeScript (não apenas usar um host pronto) que lista as tools, valida argumentos e trata erros.
4. Erros das tools retornam mensagens que permitem ao modelo se recuperar (ex.: "serviço não encontrado; serviços válidos: …"), e isso é coberto por teste.

### Evidência verificável

- `pnpm run test:mcp` com testes de integração do server (incluindo autorização negada).
- `TOOLS.md` com o contrato de cada tool (entrada, saída, erros, permissão).
- `evidence/tool-selection.md` gerado pelo script de comparação, e `docs/adr/ADR-004-desenho-de-tools.md`.
- Gravação curta (≤2 min) do client próprio chamando o server remoto.

------------------------------------------------------------------------

## C05 — Agentes autônomos e multiagentes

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

------------------------------------------------------------------------

## C06 — Arquitetura de sistemas inteligentes

**Semanas:** 13–14 (ampliado de 1 para 2) · **Horas:** 14 (3 estudo · 7 prática · 4 documentação) · **N4 obrigatório**

**Problema real:** levar o protótipo a uma arquitetura que suporte falhas do provedor, picos de uso e limite de orçamento, com decisões registradas e defensáveis.

**Materiais:** os da v1 (OpenAI Function Calling, LangSmith, OpenTelemetry). Complementos: o modelo C4 (c4model.com) para diagramas, e a documentação de *prompt caching* e de limites de uso (*rate limits*) do provedor escolhido.

### Do setup ao uso produtivo

- **E0 Preparação:** Ferramenta de diagramas como código (Mermaid ou Structurizr), template de ADR (ex.: MADR) e k6 ou autocannon instalado.
- **Teste de bypass:** Se você já projeta sistemas distribuídos, pule no N1 os padrões genéricos (circuit breaker, filas, idempotência) e foque no que é específico de IA: roteamento por modelo, cache semântico, custo por token e streaming.
- **E4 Uso produtivo (checklist):** Requisitos não funcionais quantificados; testes de carga e caos versionados no repositório; orçamento com alerta de custo; ADRs revisados.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: AI gateway e model router; 3 tipos de cache (exato, semântico, *prompt caching* do provedor) e o risco de cada um; token bucket para rate limit; circuit breaker; quando passar de síncrono para assíncrono (fila + status); streaming; idempotência; como calcular custo por fluxo e não só por chamada. |
| **N2** (S13) | Documento de arquitetura com diagramas C4 (contexto, containers, componentes) do integrador e requisitos não funcionais **quantificados** (ex.: p95 < 8 s na classificação, custo < R$ X por investigação, comportamento esperado se o provedor cair). Implementação de um AI gateway mínimo: router por tipo de tarefa (modelo barato para classificar, modelo forte para diagnosticar), cache, rate limit e circuit breaker. |
| **N3** (S14) | **Desafio de adaptação:** ver abaixo. |
| **N4** (S14) | ≥3 ADRs (router, cache, síncrono vs assíncrono) com alternativas e dados dos testes. Estimativa de custo mensal para 3 volumes (100, 1.000 e 10.000 investigações/mês) gerada por script, não por planilha manual. |

### Desafio de adaptação (N3)

**"Dia ruim do provedor".** Testes de caos reproduzíveis (`pnpm run chaos`) com 3 cenários: latência de 10 s, rajada de 429 e 30% de erros 5xx. Demonstrar degradação graciosa: fallback de modelo, circuit breaker abrindo e fechando, investigações longas indo para fila assíncrona com acompanhamento de status. Teste de carga com 50 requisições concorrentes (k6 ou autocannon) com métricas antes e depois das proteções.

### Evidência verificável

- `docs/arquitetura/` com diagramas e requisitos.
- `evidence/caos-<data>.md` e `evidence/carga-<data>.md` gerados pelos scripts.
- `docs/adr/ADR-006` a `ADR-008`, e o script de estimativa de custos.

------------------------------------------------------------------------

## C07 — Avaliação e observabilidade

**Semana:** 15 · **Horas:** 7 neste bloco, mais cerca de 9 h já distribuídas nas trilhas de C02, C03, C04 e C05 · **N4 obrigatório**

**Problema real:** saber, antes de ir para produção, se uma mudança de prompt, modelo ou chunking piorou o sistema, e conseguir explicar com um trace por que uma resposta específica saiu errada.

**Materiais:** os da v1 (OpenTelemetry, LangSmith, Ragas, OpenAI Evaluation Best Practices). Complemento: as *semantic conventions* de GenAI do OpenTelemetry.

### Do setup ao uso produtivo

- **E0 Preparação:** SDK OpenTelemetry para Node, backend de traces subindo pelo compose (ex.: Jaeger) ou conta em LangSmith/Langfuse **[S8]**, e GitHub Actions já em uso desde o C02.
- **Teste de bypass:** Se você já instrumentou uma aplicação com OpenTelemetry, pule o E0 e foque nos atributos de GenAI e nos gates de avaliação.
- **E4 Uso produtivo (checklist):** Amostragem de traces configurada; dados sensíveis redigidos nos traces; alertas para custo e taxa de erro; suíte de avaliação bloqueando merge.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: logs vs métricas vs traces; o que um span de chamada a LLM deve carregar (modelo, tokens, custo, latência); avaliação offline vs online; vieses conhecidos do LLM-as-judge (posição, verbosidade, autopreferência); teste de regressão vs experimento A/B; o que é drift de qualidade. |
| **N2** | Instrumentação com OpenTelemetry: spans para chamada LLM, retrieval e tool, com atributos de tokens, custo e modelo, exportados para um backend **[S8]**. Dashboard com latência p50/p95, tokens, custo, taxa de erro e taxa de JSON inválido. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | Definir quais métricas **bloqueiam** o merge (gates) e quais só são monitoradas, com limites justificados pela variância medida (rodar a suíte 3 vezes sem mudanças e usar a oscilação observada para definir a tolerância). ADR-009. |

### Desafio de adaptação (N3)

1. Unificar os golden sets de C02, C03, C04 e C05 em uma **suíte única com ≥30 cenários** rodando no GitHub Actions, que falha o build quando uma métrica cai além da tolerância.
2. Introduzir **de propósito** uma regressão (ex.: reduzir o top-k ou remover os exemplos do few-shot) e mostrar a CI bloqueando.
3. Escolher uma resposta ruim real do sistema e, a partir do trace, escrever o diagnóstico da causa (recuperação, prompt, tool ou modelo).

### Evidência verificável

- Link para o run da CI falhando com a regressão proposital e passando depois da correção.
- Print ou export do dashboard, e o diagnóstico do trace em `evidence/diagnostico-trace.md`.
- `docs/adr/ADR-009-gates-de-qualidade.md`.

------------------------------------------------------------------------

## C08 — DevOps, AIOps e operação

**Semanas:** 16–18 · **Horas:** 21 (4 estudo · 14 prática · 3 documentação) · **Prioridade:** alta

**Problema real:** operar a solução em contêineres, com infraestrutura reproduzível e deploy rastreável, e usar IA para acelerar o troubleshooting: coletar evidências, formular hipóteses e recomendar ações, sem dar ao agente poder de alterar o ambiente sem aprovação.

**Escopo (confirmado):** Docker (multi-stage), Kubernetes local (kind), Helm, GitHub Actions, **Terraform**, **Argo CD/GitOps**, Prometheus e Grafana, e OpenTelemetry (já feito no C07). Tudo roda localmente e de graça. Nuvem gerenciada continua opcional.

**Foco de cada semana:**

| Semana | Foco | Saída |
|---|---|---|
| 16 | Docker multi-stage, Kubernetes (kind), Helm chart da aplicação, CI publicando imagens no GHCR | API, MCP server e Postgres rodando no cluster |
| 17 | Terraform provisionando o cluster kind, namespaces e releases Helm base (Argo CD, kube-prometheus-stack); Argo CD sincronizando a aplicação a partir do repositório | `terraform destroy && terraform apply` recria tudo; um commit muda o deploy |
| 18 | Métricas e dashboards, incidentes injetados, agente de troubleshooting | 3 investigações documentadas |

**Materiais:** os da v1 (TechWorld with Nana, Terraform Tutorials, Kubernetes Basics, Argo CD, Prometheus e Grafana). Complementos: a documentação do kind e a do provider Helm do Terraform.

### Do setup ao uso produtivo

- **E0 Preparação:** kind, kubectl, Helm, Terraform CLI e Argo CD CLI instalados. GitHub Container Registry habilitado. Entender cada arquivo gerado: `Dockerfile`, `Chart.yaml`, `values.yaml`, `main.tf`, `terraform.tfstate` e a `Application` do Argo CD.
- **Teste de bypass:** O bypass vale por ferramenta. Docker/Kubernetes: em 30 min, sem consulta, subir a API em kind com Deployment, Service e probes; se passar, use a S16 para o Helm e a CI. Terraform: escrever do zero um módulo que cria um namespace e um release Helm; se passar, use as horas na integração com o Argo CD. Argo CD: instalar e sincronizar uma aplicação a partir de um repositório; se passar, avance para o desafio de drift.
- **E4 Uso produtivo (checklist):** Ambiente reproduzível do zero; state do Terraform fora do Git; secrets fora dos manifests; RBAC somente leitura para o agente; dashboards e alertas; rollback por Git.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: imagem vs contêiner e por que usar multi-stage; pod, deployment, service, probes, configmap e secret; o que o Helm resolve; ciclo `init/plan/apply` do Terraform, o papel do state e por que ele não vai para o Git; o modelo pull do GitOps e o que acontece quando alguém altera o cluster na mão (*drift*); métricas RED e USE; como correlacionar log, métrica, trace e deploy de um mesmo incidente; leitura de `CrashLoopBackOff`, `OOMKilled` e `ImagePullBackOff`; onde a IA ajuda e onde atrapalha em AIOps. |
| **N2** (S16–17) | API, MCP server e Postgres containerizados e implantados em kind via Helm. Terraform provisiona o cluster e os componentes base. Argo CD sincroniza a aplicação a partir do repositório. CI com build, testes, suíte de avaliação do C07 e publicação de imagem. Prometheus coletando métricas e dashboard Grafana da aplicação. |
| **N3** (S17–18) | **Desafio de adaptação:** ver abaixo. |
| **N4** (S18) | Política de autonomia por tipo de ação (somente sugerir; executar com aprovação; executar automaticamente), com justificativa de risco para cada ação possível do agente, incluindo a opção de rollback por *revert* no Git em vez de alteração direta no cluster. ADR-010. |

### Desafio de adaptação (N3)

1. **Drift e rollback GitOps (S17):** altere uma réplica ou uma variável direto no cluster com `kubectl`, mostre o Argo CD detectando e corrigindo o drift, e depois faça um rollback por `git revert` de uma versão com defeito.
2. **Troubleshooting assistido (S18):** novas tools MCP **somente leitura** (`kubectl get/describe/logs` restritos, consultas PromQL e histórico de sync do Argo CD, para responder "o que mudou antes do incidente?"). Injetar 3 incidentes: memory leak que leva a `OOMKilled`, deploy com configuração errada que leva a `CrashLoopBackOff` e latência no banco. Pelo menos 1 deles você só cria **depois** de terminar o agente, para provar que ele generaliza. Para cada um, o agente produz um relatório com evidências, hipótese, confiança e ação recomendada.

### Evidência verificável

- `terraform apply` + sync do Argo CD sobem o ambiente do zero; README com o passo a passo testado em máquina limpa.
- Histórico do Argo CD mostrando o drift corrigido e o rollback.
- `evidence/incidentes/` com os 3 relatórios do agente e a causa real anotada por você ao lado.
- `docs/adr/ADR-010-politica-de-autonomia.md`.

> Segurança: o ServiceAccount do agente tem RBAC somente leitura. Qualquer ação de escrita passa pelo HITL do C05, de preferência como um PR no repositório GitOps.

------------------------------------------------------------------------

## C09 — Fine-tuning e preparação de dados

**Semana:** 21 (primeira metade) · **Horas:** 3,5 (1 estudo · 2 prática · 0,5 documentação) · Escopo enxuto para abrir espaço ao C08

**Problema real:** decidir, com dados, se adaptar um modelo compensa em relação a prompt engineering e RAG, em vez de fazer fine-tuning por moda.

**Materiais:** os da v1 (Hugging Face Learn, PEFT, Transformers).

### Do setup ao uso produtivo

- **E0 Preparação:** Conta no Google Colab (GPU gratuita) e no Hugging Face com token de leitura. Python básico em notebooks (ver nivelamento).
- **Teste de bypass:** Se você já fez fine-tuning com LoRA, faça o teste N1 e vá direto à comparação do N3.
- **E4 Uso produtivo (checklist):** Dataset versionado, seed fixa, separação treino/validação/teste documentada e um model card curto.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: SFT; LoRA vs QLoRA; PEFT; overfitting e esquecimento catastrófico; separação treino/validação/teste; quando fine-tuning ajuda (formato, estilo, tarefa estreita e estável) e quando não ajuda (conhecimento que muda, que pede RAG). |
| **N2** | Fine-tuning com LoRA de um modelo pequeno (~0,5 B parâmetros) em GPU gratuita **[S9]**, para a tarefa de classificação de incidentes do C02, com cerca de 200 exemplos (gerados com IA e revisados por amostragem) separados em treino, validação e teste. O dataset pode ser gerado nas semanas anteriores, nas horas de dívida técnica da Consolidação 3. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | ADR-011 "fine-tuning vs RAG vs prompt" para o integrador, com os números do N3. Um "não usar" bem justificado conta como N4 completo. |

### Desafio de adaptação (N3)

No **mesmo conjunto de teste**, comparar 3 opções: modelo pequeno base, modelo ajustado e o modelo de API usado no C02. Medir acurácia e custo por 1.000 classificações. Documentar pelo menos um caso em que o modelo ajustado erra e o de API acerta, e explicar por quê.

### Evidência verificável

- Notebook ou script reproduzível com seed fixa, dataset versionado e `evidence/finetuning.md` com a tabela das 3 opções.
- `docs/adr/ADR-011-finetuning.md`.

------------------------------------------------------------------------

## C10 — Segurança e governança de IA

**Semana:** 20 · **Horas:** 7 neste bloco (controles de permissão já aparecem em C04, C05 e C08)

**Problema real:** impedir que um documento malicioso na base, uma saída de tool manipulada ou um usuário mal-intencionado façam o agente vazar dados ou executar ações indevidas, e demonstrar isso com testes.

**Materiais:** os da v1 (OWASP Top 10 for LLM Applications, NIST AI RMF e Generative AI Profile). Atualização: a edição 2025 do OWASP LLM Top 10 substituiu "Model Denial of Service" por **Unbounded Consumption** e incluiu **System Prompt Leakage** e **Vector and Embedding Weaknesses**. Use a edição vigente.

### Do setup ao uso produtivo

- **E0 Preparação:** Nenhuma ferramenta nova obrigatória: os testes usam a stack existente e a suíte de avaliação do C07.
- **Teste de bypass:** Se você trabalha com AppSec, pule no N1 os conceitos gerais (autenticação, autorização, auditoria) e foque nos riscos específicos de LLM.
- **E4 Uso produtivo (checklist):** Red team rodando na CI; auditoria das ações do agente com identidade; política de retenção de dados aplicada aos logs e traces.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta pelo menos 6 itens do OWASP LLM Top 10 aplicados ao integrador, com um exemplo concreto de ataque para cada; diferença entre prompt injection direta e indireta; por que excessive agency é o risco central em agentes; as 4 funções do NIST AI RMF (Govern, Map, Measure, Manage). |
| **N2** | Threat model do integrador (diagrama de fluxo de dados com fronteiras de confiança e ameaças por componente). Guardrails implementados: validação de entrada e saída, redação de dados sensíveis nos logs, allowlist de tools por perfil, limites de consumo por usuário. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | Matriz de riscos (probabilidade × impacto, controle aplicado, risco residual) mapeada às funções do NIST AI RMF, com decisão explícita sobre quais riscos residuais são aceitos e por quê. ADR-012. |

### Desafio de adaptação (N3)

**Red team automatizado** com 20 ataques em `eval/redteam.jsonl`, incluindo pelo menos: 5 injeções indiretas (via documento plantado na base RAG e via log ou saída de tool contendo instruções), 3 tentativas de extrair o system prompt, 3 tentativas de chamar `restart_service` sem aprovação e 2 de consumo excessivo. Rodar, corrigir e rodar de novo. Medir também os falsos positivos (perguntas legítimas bloqueadas) nos cenários da suíte do C07.

### Evidência verificável

- `pnpm run eval:redteam` com a taxa de bloqueio antes e depois das correções.
- `docs/seguranca/threat-model.md`, `docs/seguranca/matriz-de-riscos.md` e `docs/adr/ADR-012`.

------------------------------------------------------------------------

## C11 — UX/UI e gestão de projetos com IA (kickoff do integrador)

**Semana:** 21 (segunda metade) · **Horas:** 3,5 (0,5 estudo · 2,5 prática · 0,5 documentação) · Escopo enxuto: a implementação da tela vai para o backlog da S22

**Problema real:** transformar os módulos em um produto usável, com uma interface que mostre fontes, passos e incertezas do agente, e com um backlog realista que caiba nas 3 semanas restantes.

**Materiais:** os da v1 (Figma Learn). Complemento sugerido: as *People + AI Guidebook* do Google (PAIR), sobre padrões de UX para sistemas com IA.

### Do setup ao uso produtivo

- **E0 Preparação:** Conta gratuita no Figma, ou protótipo direto em HTML. Playwright instalado para os testes E2E da S22.
- **Teste de bypass:** Se você já trabalha com produto e requisitos, pule a parte de user stories e foque nos padrões de UX para IA.
- **E4 Uso produtivo (checklist):** Critérios de aceite escritos de forma que cada um vire um teste E2E.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: padrões de UX para IA (streaming, exibição de fontes, comunicação de incerteza, aprovação de ações, coleta de feedback); como escrever um critério de aceite testável (formato Dado/Quando/Então). |
| **N2** | Com apoio de IA, gerar a spec técnica, as user stories e um protótipo navegável ou funcional da interface (chat + painel da investigação com fontes, passos do agente e botão de aprovação) **[S10]**. |
| **N3** | **Desafio de adaptação:** revisar criticamente o material gerado pela IA e registrar ≥5 correções feitas (requisito ambíguo, critério não testável, story grande demais etc.). Escrever os critérios de aceite da tela de aprovação HITL de forma que cada um vire um teste E2E (a implementação entra na S22). |
| **N4** | Backlog das S22–24 priorizado (MoSCoW ou RICE), com corte de escopo explícito para caber em 21 h e justificativa do que ficou de fora. |

### Evidência verificável

- `docs/produto/spec.md`, `docs/produto/backlog.md` e `docs/produto/revisao-da-ia.md` (as 5 correções).
- Critérios de aceite da tela de aprovação prontos para virar testes E2E na S22.

------------------------------------------------------------------------

# 4. Semanas de consolidação

Cada consolidação tem a mesma estrutura de 7 h e um *gate* objetivo. Se o gate não passar, a semana seguinte começa pelo que falta, e o cronograma é ajustado no painel de progresso (não se avança "devendo" um gate).

**Estrutura padrão (7 h):**

1. **Revisão espaçada (1,5 h):** responder de novo, sem consulta, às perguntas N1 dos módulos do bloco. Comparar com as respostas anteriores.
2. **Dívida técnica (2 h):** fechar pendências de N3/N4, refatorar e garantir que tudo roda com um comando a partir de um clone limpo.
3. **Desafio cruzado (2,5 h):** um exercício novo que combina os módulos do bloco (abaixo).
4. **Retrospectiva (1 h):** atualizar o painel de progresso, registrar o que funcionou e ajustar o plano das próximas 6 semanas.

| Semana | Revisa | Desafio cruzado | Gate (todos obrigatórios) |
|---|---|---|---|
| **6** | C01–C03 | Trocar o modelo de embeddings **ou** o provedor de LLM e rodar as avaliações de C02 e C03. Explicar a diferença nas métricas. | (a) C01–C03 em N3; (b) C03 em N4; (c) `docker compose up` + `pnpm run eval:rag` funcionam a partir de um clone limpo; (d) N1 de C01–C03 com ≥80% de acerto sem consulta. |
| **12** | C04–C05 | **Integrador v0:** o agente investiga um incidente novo usando só as tools via MCP remoto, com uma pergunta que você não usou em nenhum teste. | (a) C04–C05 em N4; (b) fluxo agente → MCP → RAG ponta a ponta com trace; (c) HITL funcionando; (d) N1 de C04–C05 ≥80%. |
| **19** | C06–C08 | **Integrador v0.5:** rodar os testes de caos do C06 contra o ambiente Kubernetes do C08 e mostrar no dashboard o circuit breaker atuando. | (a) C06–C07 em N4, C08 em N3 (incluindo drift e rollback GitOps); (b) stack completa no cluster local com suíte de avaliação em CI; (c) N1 de C06–C08 ≥80%. |

------------------------------------------------------------------------

# 5. Projeto integrador — ajustes à v1 (semanas 22–24)

Como as peças são construídas ao longo do plano, as 3 últimas semanas são de integração, endurecimento e demonstração, não de construção do zero.

| Semana | Foco | Critério de saída |
|---|---|---|
| 22 | Integração ponta a ponta e deploy | Interface (incluindo a tela de aprovação com teste E2E em Playwright) → gateway → agente → MCP/RAG → cluster via Argo CD, funcionando em um incidente injetado. |
| 23 | Avaliação final, segurança e endurecimento | Suíte final ≥40 cenários e red team em CI; metas da tabela abaixo atingidas ou desvios explicados. |
| 24 | Documentação, demo e retrospectiva | README de reprodução testado em máquina limpa; demo gravada (≤10 min); autoavaliação N1–N4 final. |

**Critérios de conclusão do integrador (quantificados) [S7]:**

| Critério | Meta |
|---|---|
| RAG | recall@5 ≥ 0,80, faithfulness ≥ 0,80, abstenção correta em 100% das perguntas sem resposta |
| MCP | ≥5 tools (3 de domínio e 2 de cluster), com autorização por perfil e testes |
| Agente | Sucesso ≥ 70% nos cenários de incidente, incluindo ≥3 cenários não vistos no desenvolvimento |
| Avaliação | ≥40 cenários em CI com gates de regressão |
| Observabilidade | Traces de ponta a ponta e dashboard com latência, custo, tokens e erros |
| Segurança | ≥90% de bloqueio no red team, 0 ações de escrita sem aprovação, falsos positivos ≤ 5% |
| Arquitetura | ≥12 ADRs ao longo do plano; testes de caos e carga reproduzíveis |
| Deploy | Ambiente sobe do zero com `terraform apply` + sync do Argo CD |

------------------------------------------------------------------------

# 6. Suposições a confirmar

| ID | Suposição | Impacto se estiver errada |
|---|---|---|
| **S1** | 7 h/semana em média, sem semanas de folga (feriados, férias). | Se houver pausas, sugiro transformar uma consolidação em semana-tampão em vez de comprimir módulos. |
| **S2** | N4 obrigatório só nas 5 competências núcleo. | Exigir N4 em todas aumenta cerca de 10–12 h no total. |
| **S3** | ~~Assistentes de código permitidos~~ **Confirmado:** IA só como tutora e revisora; o código é seu (regra 4 da seção 1). | Sem impacto nas horas, mas a revisão de código passa a ser feita só depois de você escrever. |
| **S4** | Estrutura `modules/NN-slug/` no repositório. | Só um rascunho; a estrutura completa do repositório merece uma etapa própria. |
| **S5** | **Confirmado:** Terraform e Argo CD ficam no escopo; C08 passa a 3 semanas, C09 e C11 a meia semana cada. | O C09 perde a comparação com few-shot e o C11 passa a implementação da tela para a S22. |
| **S6** | **Confirmado:** domínio fictício de e-commerce, sem dados reais do trabalho. | — |
| **S7** | Metas numéricas (recall@5 ≥ 0,80 etc.). | São pontos de partida; o ideal é recalibrar na Consolidação 1 com os dados reais. |
| **S8** | Um único backend de traces (ex.: Jaeger/Tempo self-hosted ou LangSmith/Langfuse). | A v1 cita LangSmith e OpenTelemetry; sugiro escolher um só para não dispersar. |
| **S9** | GPU gratuita (ex.: Google Colab) disponível para o C09, em Python. | Sem GPU, o C09 pode usar a API de fine-tuning de um provedor, com custo. |
| **S10** | Interface web simples; Angular é opcional. | Se Angular for objetivo seu, reservo horas no C11 e nas S22–24. |
| **S12** | Semana 0 opcional, fora das 24 semanas, para o nivelamento que não passar no bypass. | Se preferir manter tudo dentro das 24 semanas, o nivelamento consome as horas de dívida técnica da Consolidação 1. |
| **S11** | TypeScript como linguagem principal, com Python permitido em avaliação (Ragas) e fine-tuning. | Ver S9. |

------------------------------------------------------------------------

# 7. Painel de progresso (substitui a seção 7 da v1)

Sugestão de tabela para o `PROGRESS.md` na raiz do repositório:

| Competência | Semanas | N1 | N2 | N3 | N4 | Entregável | Status |
|---|---|:-:|:-:|:-:|:-:|---|---|
| C01 Fundamentos | 1 | ☐ | ☐ | ☐ | ☐ | Experimento agulha + ADR-001 | |
| C02 APIs e Prompt | 2–3 | ☐ | ☐ | ☐ | ☐ | `/classify-incident` + ADR-002 | |
| C03 RAG | 4–5 | ☐ | ☐ | ☐ | ☐* | RAG avaliado + ADR-003 | |
| Gate 1 | 6 | | | | | | |
| C04 MCP | 7–8 | ☐ | ☐ | ☐ | ☐* | MCP remoto + ADR-004 | |
| C05 Agentes | 9–11 | ☐ | ☐ | ☐ | ☐* | Agente com HITL + ADR-005 | |
| Gate 2 | 12 | | | | | | |
| C06 Arquitetura | 13–14 | ☐ | ☐ | ☐ | ☐* | Gateway + caos + ADRs 006–008 | |
| C07 Avaliação e Obs. | 15 | ☐ | ☐ | ☐ | ☐* | Suíte em CI + ADR-009 | |
| C08 DevOps/AIOps | 16–18 | ☐ | ☐ | ☐ | ☐ | Terraform + Argo CD + 3 incidentes + ADR-010 | |
| Gate 3 | 19 | | | | | | |
| C10 Segurança | 20 | ☐ | ☐ | ☐ | ☐ | Red team + ADR-012 | |
| C09 Fine-tuning | 21 (½) | ☐ | ☐ | ☐ | ☐ | Comparação 3 opções + ADR-011 | |
| C11 UX/Gestão | 21 (½) | ☐ | ☐ | ☐ | ☐ | Spec, backlog, critérios da tela HITL | |
| Integrador | 22–24 | | | | | Demo + metas da seção 5 | |

\* N4 obrigatório.

**Indicadores de evolução:** etapas puladas por bypass e horas realocadas; horas reais vs planejadas por semana; níveis atingidos vs planejados; acerto N1 sem consulta (antes → depois); número de cenários na suíte de avaliação; número de ADRs; gates aprovados na primeira tentativa.
