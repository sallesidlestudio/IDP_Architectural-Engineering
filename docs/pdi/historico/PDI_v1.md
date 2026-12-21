# PDI --- Engenharia de IA Aplicada

## Plano autodidata de desenvolvimento individual \| 24 semanas

> **Objetivo:** utilizar a ementa da pós-graduação em Engenharia de IA
> Aplicada da UNIPDS como currículo de referência, sem matrícula, para
> desenvolver competências de forma autodidata, com documentação
> pública, vídeos, exercícios e projetos práticos.

------------------------------------------------------------------------

## 1. Visão geral

  -----------------------------------------------------------------------
  Item                                Planejamento
  ----------------------------------- -----------------------------------
  Duração                             24 semanas

  Dedicação estimada                  6 a 8 horas por semana

  Carga total estimada                144 a 192 horas

  Foco                                Engenharia de IA aplicada a
                                      sistemas e aplicações corporativas

  Abordagem                           Fundamentos, implementação,
                                      integração, operação e segurança

  Projeto integrador                  AI Operations Copilot

  Resultado esperado                  Portfólio técnico demonstrável, com
                                      código, documentação e implantação
  -----------------------------------------------------------------------

### Objetivo profissional

Desenvolver capacidade de projetar, implementar, integrar e operar
soluções de Inteligência Artificial em aplicações corporativas,
utilizando LLMs, RAG, MCP, agentes autônomos e arquiteturas escaláveis,
com observabilidade, segurança e governança.

### Metodologia sugerida

-   25% --- documentação e fundamentos;
-   25% --- vídeos e aulas abertas;
-   40% --- desenvolvimento prático;
-   10% --- revisão, documentação e avaliação.

A conclusão de um módulo depende de demonstrar a competência por meio de
uma implementação ou artefato verificável. Assistir a vídeos,
isoladamente, não caracteriza conclusão.

------------------------------------------------------------------------

## 2. Roadmap de 24 semanas

  -----------------------------------------------------------------------
  Período                 Competência             Resultado esperado
  ----------------------- ----------------------- -----------------------
  Semanas 1--2            Fundamentos de IA e     Compreender
                          LLMs                    funcionamento dos
                                                  modelos e limitações

  Semanas 3--4            APIs e Prompt           Integrar LLMs a
                          Engineering             aplicações existentes

  Semanas 5--7            RAG e Embeddings        Criar aplicações que
                                                  consultam bases de
                                                  conhecimento

  Semana 8                MCP                     Desenvolver servidores
                                                  e ferramentas para IA

  Semanas 9--11           Agentes autônomos       Construir agentes com
                                                  ferramentas, memória e
                                                  orquestração

  Semana 12               Arquitetura de IA       Projetar sistemas
                                                  inteligentes preparados
                                                  para produção

  Semanas 13--14          Avaliação e             Medir qualidade,
                          observabilidade         rastrear execução e
                                                  identificar falhas

  Semanas 15--17          DevOps e AIOps          Integrar IA à
                                                  infraestrutura e
                                                  operação de aplicações

  Semana 18               Fine-Tuning             Compreender adaptação
                                                  de modelos e preparação
                                                  de dados

  Semana 19               Segurança e governança  Aplicar controles e
                                                  mitigar riscos de
                                                  aplicações com IA

  Semana 20               UX/UI e gestão com IA   Utilizar IA na
                                                  construção de
                                                  interfaces e gestão de
                                                  entregas

  Semanas 21--24          Projeto integrador      Entregar uma aplicação
                                                  inteligente completa
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 3. Plano de estudos por competência

## Competência 01 --- Fundamentos de IA e LLMs

**Período:** semanas 1--2\
**Prioridade:** alta

### Objetivo

Entender como os modelos de linguagem funcionam internamente, como são
treinados e como geram respostas.

### Conteúdo

-   Inteligência Artificial, Machine Learning e Deep Learning.
-   Redes neurais e Transformers.
-   Attention Mechanism.
-   Tokens, embeddings e janelas de contexto.
-   Inferência versus treinamento.
-   Alucinações e limitações dos LLMs.
-   Modelos proprietários e open source.
-   Temperatura, parâmetros e geração de respostas.

### Materiais

1.  **Andrej Karpathy --- Intro to Large Language Models**\
    Introdução abrangente a LLMs, treinamento, inferência, ferramentas e
    segurança.\
    https://www.youtube.com/watch?v=zjkBMFhNj_g

2.  **Google --- Machine Learning Crash Course**\
    Curso gratuito com redes neurais, embeddings, classificação e
    fundamentos de ML.\
    https://developers.google.com/machine-learning/crash-course

### Atividades práticas

-   Explicar com suas palavras a diferença entre IA, ML, Deep Learning e
    LLM.
-   Descrever o fluxo entre entrada de texto, tokenização, inferência e
    geração da resposta.
-   Experimentar um modelo por API ou localmente e observar o efeito de
    diferentes prompts e parâmetros.

### Entregável

Documento curto com a arquitetura conceitual de um LLM, explicando
tokenização, contexto, inferência e geração.

### Critério de conclusão

Conseguir explicar o funcionamento geral de um LLM, suas limitações e a
diferença entre treinamento e inferência.

------------------------------------------------------------------------

## Competência 02 --- APIs de IA e Prompt Engineering

**Período:** semanas 3--4

### Objetivo

Desenvolver integrações reais com modelos generativos.

### Conteúdo

-   APIs da OpenAI, Gemini e Anthropic.
-   Prompt Engineering.
-   Zero-shot e Few-shot.
-   Function Calling.
-   Structured Outputs.
-   Context Management.
-   Tokens e custos.
-   Retry, timeout e tratamento de erros.
-   Integrações REST.
-   APIs multimodais.

### Materiais

1.  **freeCodeCamp --- Prompt Engineering Tutorial**\
    https://www.youtube.com/watch?v=\_ZvnD73m40o

2.  **Google --- Prompt Design Strategies**\
    https://ai.google.dev/gemini-api/docs/prompting-strategies

3.  **OpenAI --- Tools e Function Calling**\
    https://platform.openai.com/docs/guides/function-calling

4.  **OpenAI --- Responses API**\
    https://platform.openai.com/docs/guides/text

### Atividades práticas

-   Criar uma aplicação simples que consuma um LLM por API.
-   Implementar prompts com instruções, contexto e exemplos.
-   Solicitar respostas em formato estruturado e validar o JSON
    recebido.
-   Implementar timeout, retry, tratamento de erros e registro de
    consumo.
-   Comparar resultados de prompts diferentes usando um conjunto fixo de
    perguntas.

### Entregável

API que receba uma solicitação, consulte um LLM e devolva uma resposta
JSON estruturada, com tratamento de falhas e estimativa de
consumo/custo.

### Critério de conclusão

Demonstrar integração funcional, validação da resposta e tratamento de
falhas previsíveis.

------------------------------------------------------------------------

## Competência 03 --- RAG e Embeddings

**Período:** semanas 5--7\
**Prioridade:** alta

### Objetivo

Implementar aplicações que utilizem conhecimento externo para produzir
respostas contextualizadas.

### Conteúdo

-   Embeddings.
-   Vetorização de documentos.
-   Chunking.
-   Vector Database.
-   Busca semântica.
-   Similaridade por cosseno.
-   Retrieval-Augmented Generation.
-   Hybrid Search.
-   Reranking.
-   Contextual Retrieval.
-   Avaliação de qualidade do RAG.

### Materiais

1.  **freeCodeCamp --- Learn RAG From Scratch**\
    Curso prático sobre indexação, recuperação, geração, Multi-Query,
    RAG Fusion e Adaptive RAG.\
    https://www.youtube.com/watch?v=sVcwVQRHIc8

2.  **pgvector**\
    Busca vetorial no PostgreSQL.\
    https://github.com/pgvector/pgvector

3.  **Ragas**\
    Métricas para avaliar aplicações RAG.\
    https://docs.ragas.io/

4.  **OpenAI --- Evaluation Best Practices**\
    https://platform.openai.com/docs/guides/evaluation-best-practices

### Atividades práticas

-   Preparar um conjunto de documentos.
-   Extrair texto e dividir documentos em chunks.
-   Gerar embeddings e armazená-los no PostgreSQL com pgvector.
-   Implementar busca semântica.
-   Recuperar trechos relevantes e fornecer contexto ao LLM.
-   Exibir fontes ou referências utilizadas na resposta.
-   Criar perguntas de teste e avaliar relevância e fundamentação.

### Entregável

Assistente que consulte documentos próprios utilizando PostgreSQL e
pgvector. As respostas devem apresentar evidências ou referências dos
documentos utilizados.

### Critério de conclusão

Demonstrar ingestão, indexação, recuperação e geração contextualizada,
além de avaliar o resultado com perguntas de teste.

------------------------------------------------------------------------

## Competência 04 --- MCP (Model Context Protocol)

**Período:** semana 8\
**Prioridade:** alta

### Objetivo

Compreender e implementar a comunicação padronizada entre aplicações de
IA e serviços externos.

### Conteúdo

-   Arquitetura MCP.
-   Client, Server e Host.
-   Tools, Resources e Prompts.
-   MCP SDK.
-   Integração com APIs.
-   Autenticação e autorização.
-   Exposição de serviços corporativos.
-   Segurança e controle de permissões.
-   MCP integrado a agentes.

### Materiais

1.  **Documentação oficial do MCP**\
    https://modelcontextprotocol.io/

2.  **MCP TypeScript SDK**\
    https://github.com/modelcontextprotocol/typescript-sdk

### Atividades práticas

-   Compreender o papel de Host, Client e Server.
-   Implementar um servidor MCP em TypeScript.
-   Registrar ferramentas e definir seus contratos de entrada e saída.
-   Conectar o servidor a um cliente compatível.
-   Integrar pelo menos uma ferramenta a uma API própria.
-   Aplicar validação de parâmetros e permissões.

### Entregável

MCP Server que exponha três ferramentas de uma API própria, por exemplo:
consultar informações, pesquisar registros e obter status de operações.

### Critério de conclusão

Conseguir conectar um cliente MCP ao servidor e executar as ferramentas
com entradas validadas e resultados previsíveis.

> Atenção: utilize a versão e o transporte do SDK correspondentes ao
> cliente escolhido. Verifique a documentação atual e não misture
> exemplos de versões diferentes.

------------------------------------------------------------------------

## Competência 05 --- Agentes autônomos e multiagentes

**Período:** semanas 9--11\
**Prioridade:** alta

### Objetivo

Criar aplicações nas quais modelos possam planejar tarefas, selecionar
ferramentas e executar fluxos de trabalho.

### Conteúdo

-   Agent Loop.
-   Tool Calling.
-   Planner e Executor.
-   Memory Store.
-   Context Engineering.
-   LangChain.
-   LangGraph.
-   Checkpoints e persistência.
-   ReAct.
-   Human-in-the-loop.
-   Sequential e Parallel Agents.
-   Multi-agent orchestration.
-   Fallback e Retry.
-   Avaliação de agentes.

### Materiais

1.  **Google Cloud --- AI Agent Design Patterns**\
    Introdução a padrões de agente único, agentes sequenciais e
    paralelos.\
    https://www.youtube.com/results?search_query=Google+Cloud+AI+Agent+Design+Patterns

2.  **LangGraph --- Overview**\
    https://docs.langchain.com/oss/javascript/langgraph/overview

3.  **LangGraph --- Persistence**\
    https://docs.langchain.com/oss/javascript/langgraph/persistence

4.  **LangChain Academy**\
    https://academy.langchain.com/

### Atividades práticas

-   Criar um agente com acesso a ferramentas.
-   Implementar estado e memória.
-   Adicionar persistência/checkpoints.
-   Implementar validação de parâmetros e limites de execução.
-   Registrar decisões, chamadas de ferramentas e resultados.
-   Evoluir de agente único para um fluxo com agentes especializados,
    somente depois de dominar o primeiro.

### Entregável

Agente capaz de receber uma solicitação, escolher ferramentas, executar
chamadas externas, manter contexto e registrar o resultado da execução.

### Critério de conclusão

Demonstrar execução de tarefas com ferramentas, controle de estado,
tratamento de falhas e rastreabilidade.

> Não comece por multiagentes. Primeiro implemente um agente com
> ferramentas e estado. Só depois avance para orquestração entre
> múltiplos agentes.

------------------------------------------------------------------------

## Competência 06 --- Arquitetura de sistemas inteligentes

**Período:** semana 12

### Objetivo

Desenvolver capacidade de projetar arquiteturas corporativas que
incorporem IA de forma sustentável.

### Conteúdo

-   Arquitetura AI-first.
-   AI Gateway e Model Router.
-   Provider Abstraction.
-   Model Fallback.
-   Cache de contexto e respostas.
-   Rate Limiting.
-   Escalabilidade.
-   Latência e concorrência.
-   Resiliência.
-   Circuit Breaker.
-   Integração síncrona e assíncrona.
-   Gerenciamento de custos.
-   Event-driven AI.
-   Observabilidade e rastreabilidade.

### Materiais

-   **OpenAI --- Function Calling e ferramentas:**\
    https://platform.openai.com/docs/guides/function-calling
-   **LangSmith --- Observabilidade e avaliação:**\
    https://docs.smith.langchain.com/
-   **OpenTelemetry:**\
    https://opentelemetry.io/docs/

### Atividades práticas

-   Desenhar uma arquitetura de referência para uma aplicação com IA.
-   Definir componentes, contratos e limites de responsabilidade.
-   Comparar chamadas síncronas e assíncronas.
-   Definir estratégias de timeout, retry, fallback e cache.
-   Estimar custos e identificar gargalos de latência.
-   Registrar decisões arquiteturais (ADRs).

### Entregável

Documento de arquitetura contendo diagrama de componentes, fluxo de
dados, decisões arquiteturais, estratégias de contingência e estimativa
de custos.

### Critério de conclusão

Justificar as principais decisões arquiteturais e demonstrar como a
solução lida com falhas, custos, segurança e escalabilidade.

------------------------------------------------------------------------

## Competência 07 --- Avaliação e observabilidade de aplicações com IA

**Período:** semanas 13--14

### Objetivo

Medir qualidade, rastrear execução e identificar falhas em aplicações
que utilizam LLMs e agentes.

### Conteúdo

-   Logs, métricas e traces.
-   Tracing de chamadas de LLM.
-   Latência e consumo de tokens.
-   Custo por requisição e por fluxo.
-   Golden datasets.
-   Avaliação de respostas.
-   Avaliação de RAG: relevância, precisão e fundamentação.
-   Avaliação de agentes e ferramentas.
-   Testes de regressão de prompts.
-   Experimentos A/B.
-   Monitoramento de qualidade em produção.

### Materiais

-   **OpenTelemetry:** https://opentelemetry.io/docs/
-   **LangSmith:** https://docs.smith.langchain.com/
-   **Ragas:** https://docs.ragas.io/
-   **OpenAI --- Evaluation Best Practices:**
    https://platform.openai.com/docs/guides/evaluation-best-practices

### Atividades práticas

-   Criar um conjunto de pelo menos 30 perguntas e resultados esperados.
-   Registrar prompts, respostas, latência, tokens e erros.
-   Avaliar se respostas RAG estão fundamentadas nas fontes.
-   Comparar duas versões de prompt ou configuração.
-   Criar um painel com indicadores essenciais.

### Entregável

Conjunto de testes e painel de observabilidade com qualidade, latência,
consumo, custos e falhas.

### Critério de conclusão

Conseguir identificar regressões e explicar, com evidências, por que uma
resposta ou execução foi considerada inadequada.

------------------------------------------------------------------------

## Competência 08 --- DevOps, AIOps e observabilidade de infraestrutura

**Período:** semanas 15--17\
**Prioridade:** alta

### Objetivo

Aplicar Inteligência Artificial na automação, monitoramento e operação
de aplicações e infraestrutura.

### Conteúdo

-   Terraform e Infrastructure as Code.
-   Docker.
-   Kubernetes.
-   Helm.
-   Argo CD e GitOps.
-   CI/CD.
-   Prometheus e Grafana.
-   OpenTelemetry.
-   Logs, métricas e traces.
-   AIOps e detecção de anomalias.
-   RAG aplicado a troubleshooting.
-   Agentes operacionais.
-   Auto-remediação.
-   FinOps e otimização de recursos.

### Vídeos recomendados

1.  **TechWorld with Nana --- Kubernetes Tutorial**\
    https://www.youtube.com/results?search_query=TechWorld+with+Nana+Kubernetes+Tutorial+for+Beginners

2.  **TechWorld with Nana --- Terraform Explained**\
    https://www.youtube.com/results?search_query=TechWorld+with+Nana+Terraform+Explained

3.  **TechWorld with Nana --- GitHub Actions CI/CD**\
    https://www.youtube.com/results?search_query=TechWorld+with+Nana+GitHub+Actions+CI+CD

### Documentação

-   Terraform Tutorials:
    https://developer.hashicorp.com/terraform/tutorials
-   Kubernetes Basics:
    https://kubernetes.io/docs/tutorials/kubernetes-basics/
-   Argo CD: https://argo-cd.readthedocs.io/
-   Prometheus: https://prometheus.io/docs/introduction/overview/
-   Grafana: https://grafana.com/docs/grafana/latest/
-   OpenTelemetry: https://opentelemetry.io/docs/

### Atividades práticas

-   Preparar ambiente Docker para a aplicação.
-   Implantar serviços em Kubernetes.
-   Instrumentar aplicação com logs, métricas e traces.
-   Consultar métricas e eventos por ferramentas controladas.
-   Construir um fluxo de investigação assistida por IA.
-   Criar recomendações de remediação.
-   Integrar aprovação humana antes de operações que alterem
    infraestrutura.

### Entregável

Agente de troubleshooting que consulte informações de infraestrutura e
ajude a identificar anomalias, correlacionar erros e recomendar ações
corretivas.

### Critério de conclusão

Demonstrar uma investigação de incidente utilizando dados reais ou
simulados, com evidências, explicação da hipótese e recomendação de
ação.

> Segurança: comece com permissões somente de leitura. Qualquer ação que
> altere infraestrutura deve exigir aprovação humana explícita.

------------------------------------------------------------------------

## Competência 09 --- Fine-Tuning e processamento de dados

**Período:** semana 18

### Objetivo

Compreender a adaptação de modelos e estabelecer critérios para decidir
quando utilizar Fine-Tuning em vez de RAG ou engenharia de prompts.

### Conteúdo

-   Preparação de datasets.
-   JSONL.
-   Treinamento e validação.
-   Fine-Tuning versus RAG.
-   LoRA e QLoRA.
-   PEFT.
-   Overfitting.
-   Avaliação de modelos ajustados.

### Materiais

-   **Hugging Face --- Fine-Tuning:** https://huggingface.co/learn
-   **Hugging Face --- PEFT:** https://huggingface.co/docs/peft/
-   **Hugging Face --- Transformers:**
    https://huggingface.co/docs/transformers/

### Atividades práticas

-   Preparar um pequeno dataset de demonstração.
-   Separar dados de treinamento e validação.
-   Estudar um exemplo de Fine-Tuning com PEFT/LoRA.
-   Comparar resultados do modelo original e ajustado.
-   Documentar limitações, custo e critérios de uso.

### Entregável

Experimento documentado de adaptação de modelo, com dataset,
configuração, avaliação e comparação dos resultados.

### Critério de conclusão

Explicar quando Fine-Tuning é justificável e quando RAG ou prompt
engineering seriam alternativas melhores.

------------------------------------------------------------------------

## Competência 10 --- Segurança e governança de IA

**Período:** semana 19

### Objetivo

Estabelecer controles para utilização segura de IA em aplicações
corporativas.

### Conteúdo

-   Prompt Injection.
-   Data Leakage.
-   Model Denial of Service.
-   Excessive Agency.
-   Segurança de APIs e agentes.
-   Proteção de dados.
-   Guardrails.
-   Autenticação e autorização.
-   Auditoria.
-   Governança e gerenciamento de riscos.
-   LGPD e privacidade, quando aplicáveis.

### Materiais

-   **OWASP --- Top 10 for LLM Applications:**
    https://genai.owasp.org/llm-top-10/
-   **NIST --- AI Risk Management Framework:**
    https://www.nist.gov/itl/ai-risk-management-framework
-   **NIST --- Generative AI Profile:**
    https://www.nist.gov/itl/ai-risk-management-framework

### Atividades práticas

-   Mapear ativos, dados e permissões.
-   Criar um modelo de ameaças.
-   Testar entradas com tentativa de Prompt Injection.
-   Implementar validação de entradas e saídas.
-   Restringir ferramentas por identidade e finalidade.
-   Registrar ações e decisões relevantes.
-   Definir política de retenção e proteção de dados.

### Entregável

Documento de segurança e governança da aplicação integradora, contendo
ameaças, riscos, controles, permissões e plano de resposta.

### Critério de conclusão

Demonstrar controles implementados e uma matriz de riscos com medidas de
mitigação.

------------------------------------------------------------------------

## Competência 11 --- UX/UI e gestão de projetos com IA

**Período:** semana 20

### Objetivo

Utilizar IA para acelerar a construção de interfaces e apoiar
planejamento e acompanhamento de projetos.

### UX/UI --- conteúdo

-   Text-to-UI.
-   Prototipação assistida por IA.
-   Figma.
-   Geração de componentes.
-   Integração de agentes com interfaces.
-   Testes automatizados de interface.

### Gestão --- conteúdo

-   Engenharia de requisitos.
-   Geração de User Stories.
-   Critérios de aceite.
-   Priorização.
-   Estimativas.
-   Análise de riscos.
-   Relatórios gerenciais.

### Materiais

-   Figma Learn:
    https://help.figma.com/hc/en-us/categories/360002051613-Get-started
-   W3Schools --- JavaScript: https://www.w3schools.com/js/
-   W3Schools --- TypeScript: https://www.w3schools.com/typescript/

### Atividades práticas

-   Criar um protótipo simples para o projeto integrador.
-   Utilizar IA para gerar uma especificação técnica.
-   Decompor requisitos em histórias de usuário.
-   Produzir critérios de aceite e plano de testes.

### Entregável

Protótipo funcional ou navegável, especificação técnica, histórias de
usuário e critérios de aceite.

### Critério de conclusão

Demonstrar que a IA foi utilizada para acelerar o processo sem eliminar
validação técnica e revisão humana.

------------------------------------------------------------------------

# 4. Projeto integrador --- AI Operations Copilot

**Período:** semanas 21--24

## 4.1. Objetivo

Desenvolver um assistente inteligente para diagnóstico e troubleshooting
de aplicações e infraestrutura.

### Problema que resolve

Reduzir o esforço de investigação de incidentes, permitindo que um
assistente consulte documentação técnica, logs, métricas, eventos e
informações de infraestrutura para identificar possíveis causas e
recomendar ações.

### Arquitetura proposta

``` text
┌────────────────────────────────────────────┐
│              Front-end / Chat              │
│       Interface de interação operador      │
└──────────────────────┬─────────────────────┘
                       │
┌──────────────────────▼─────────────────────┐
│              AI Orchestrator                │
│     Agentes, planejamento e execução       │
└──────────────────────┬─────────────────────┘
                       │
          ┌────────────┴────────────┐
          │                         │
┌─────────▼──────────┐    ┌─────────▼──────────┐
│        RAG         │    │        MCP         │
│ Runbooks e docs    │    │ APIs, logs, eventos│
│ Histórico técnico  │    │ Métricas e serviços│
└────────────────────┘    └────────────────────┘
                       │
┌──────────────────────▼─────────────────────┐
│              Infraestrutura                │
│      Kubernetes, observabilidade e APIs    │
└────────────────────────────────────────────┘
```

### Evolução do projeto

1.  Criar uma base de conhecimento com RAG.
2.  Expor operações de consulta utilizando MCP.
3.  Implementar agentes de diagnóstico e investigação.
4.  Integrar logs, eventos e métricas.
5.  Implementar avaliações de qualidade e observabilidade.
6.  Implantar a solução em ambiente Docker/Kubernetes.
7.  Adicionar controles de segurança e aprovação humana.

### Critérios de conclusão

  Critério             Evidência
  -------------------- ----------------------------------------------
  RAG funcional        Respostas fundamentadas em documentos
  MCP funcional        Ferramentas externas acessíveis pelo agente
  Agente operacional   Execução controlada de fluxos de diagnóstico
  Observabilidade      Traces, logs, métricas, consumo e latência
  Avaliação            Dataset com pelo menos 30 cenários de teste
  Segurança            Permissões controladas e aprovação humana
  Deploy               Aplicação executando em Kubernetes
  Documentação         Diagrama, ADRs e instruções de execução

### Entregáveis finais

-   Repositório Git com código-fonte.
-   README de instalação e execução.
-   Diagrama de arquitetura.
-   Documentação de APIs e ferramentas MCP.
-   Dataset de avaliação.
-   Relatório de testes.
-   Evidências de observabilidade.
-   Modelo de ameaças e controles de segurança.
-   Demonstração funcional.

------------------------------------------------------------------------

# 5. Stack tecnológica sugerida

A stack abaixo busca manter coerência entre os módulos e evitar
dispersão por ferramentas.

  -----------------------------------------------------------------------
  Camada                  Tecnologia sugerida     Finalidade
  ----------------------- ----------------------- -----------------------
  Linguagem               TypeScript              Desenvolvimento
                                                  principal

  Runtime                 Node.js                 Execução do back-end

  LLM                     API de provedor ou      Inferência
                          modelo local            

  Framework de agentes    LangGraph               Orquestração e estado

  Protocolo               MCP                     Exposição de
                                                  ferramentas

  Banco relacional        PostgreSQL              Persistência

  Vetores                 pgvector                Busca semântica

  Back-end                Node.js com framework   Exposição de serviços
                          de API                  

  Front-end               Angular ou interface    Interação
                          web simples             

  Containers              Docker                  Empacotamento

  Orquestração            Kubernetes              Execução

  IaC                     Terraform               Provisionamento

  GitOps                  Argo CD                 Entrega contínua

  Observabilidade         OpenTelemetry,          Monitoramento
                          Prometheus e Grafana    

  Avaliação               Ragas e testes próprios Qualidade de RAG e
                                                  agentes

  Segurança               OWASP LLM Top 10 e      Redução de riscos
                          controles de aplicação  
  -----------------------------------------------------------------------

Não é necessário utilizar todas as ferramentas desde o início. A stack
deve ser introduzida conforme a necessidade de cada etapa.

------------------------------------------------------------------------

# 6. Distribuição recomendada do esforço

  Área                       Percentual
  ------------------------ ------------
  LLMs, APIs e RAG                  30%
  MCP e agentes                     25%
  Arquitetura e operação            25%
  Segurança e avaliação             12%
  UX/UI e gestão                     8%

Essa distribuição é uma recomendação de priorização, não uma carga
horária oficial.

------------------------------------------------------------------------

# 7. Acompanhamento do PDI

Marque uma competência como concluída somente após produzir a evidência
indicada.

-   [ ] **Fundamentos de LLMs e APIs:** explicar e implementar
    integração com LLM.
-   [ ] **RAG e Embeddings:** construir busca semântica com avaliação.
-   [ ] **MCP:** implementar servidor e integração com cliente.
-   [ ] **Agentes autônomos:** desenvolver agentes com memória e
    ferramentas.
-   [ ] **Arquitetura de IA:** documentar arquitetura e decisões
    técnicas.
-   [ ] **DevOps e AIOps:** implantar solução inteligente em Kubernetes.
-   [ ] **Avaliação e observabilidade:** medir qualidade, latência,
    custos e falhas.
-   [ ] **Segurança e governança:** implementar controles e matriz de
    riscos.
-   [ ] **Projeto integrador:** entregar AI Operations Copilot funcional
    e documentado.

## Indicadores de evolução

  Indicador                Meta
  ------------------------ ---------------------------------------
  Dedicação semanal        6--8 horas
  Execução do cronograma   24 semanas
  Projeto integrador       1 solução funcional
  Cenários de avaliação    Mínimo de 30
  Ferramentas MCP          Mínimo de 3
  Documentação técnica     README, arquitetura, ADRs e segurança
  Evidência de deploy      Aplicação implantada e demonstrável

------------------------------------------------------------------------

# 8. Resultado profissional esperado

Ao final do PDI, o objetivo é conseguir:

1.  Explicar os fundamentos de LLMs e selecionar modelos adequados a
    diferentes necessidades.
2.  Integrar modelos generativos a aplicações por meio de APIs.
3.  Desenvolver sistemas RAG com busca semântica e avaliação.
4.  Implementar servidores MCP e integrar ferramentas corporativas.
5.  Construir agentes com estado, memória, ferramentas e orquestração.
6.  Projetar arquiteturas de aplicações inteligentes considerando
    custos, latência, resiliência e escalabilidade.
7.  Implantar e monitorar soluções de IA em ambientes conteinerizados.
8.  Aplicar controles de segurança, governança e avaliação.
9.  Demonstrar competências por meio de um projeto técnico publicado e
    documentado.

**Direcionamento final:** concentrar o desenvolvimento em RAG, MCP,
agentes autônomos, arquitetura de sistemas inteligentes e AIOps. Essas
áreas permitem aproveitar conhecimentos de engenharia de software e
infraestrutura, ampliando-os para a construção e operação de aplicações
corporativas com Inteligência Artificial.
