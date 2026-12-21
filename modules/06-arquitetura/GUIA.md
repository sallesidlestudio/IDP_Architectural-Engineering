# Guia de estudo — M06 Arquitetura de sistemas inteligentes

> **PDI Engenharia de IA Aplicada · Semanas 13–14 · 14 h · N4 obrigatório** · Versão 0.1, 21/12/2026.
> Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

Este módulo transforma os protótipos dos M02–M05 em uma arquitetura que aguenta falhas, picos e orçamento. Você vai **documentar** e **implementar** as decisões, e prová-las com testes de caos e de carga.

| Sessão | Semana | Conteúdo | Etapa | Tempo |
|---|---|---|---|---|
| 1 | 13 | Pré-teste, ferramentas de diagrama, ADR e carga | E0 | 1 h |
| 2 | 13 | Conceitos: requisitos não funcionais, C4 e padrões de IA | E1 | 2 h |
| 3 | 13 | Documento de arquitetura + AI gateway mínimo | E2 (N2) | 4 h |
| 4 | 14 | Conceitos: resiliência, assíncrono e custo | E1 | 1 h |
| 5 | 14 | Desafio: "dia ruim do provedor" | E3 (N3) | 4 h |
| 6 | 14 | ADRs, estimativa de custos e uso produtivo | E4 (N4) | 2 h |

**Teste de bypass:** se você já projeta sistemas distribuídos, pule no pré-teste as perguntas 4 e 5 (padrões genéricos) e concentre o estudo no que é específico de IA: roteamento entre modelos, cache semântico, custo por token e streaming.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

1. O que é um AI gateway e que responsabilidades ele concentra?
2. O que é um model router e qual critério ele usa?
3. Quais os três tipos de cache em aplicações com LLM, e qual o risco de cada um?
4. Como funciona um rate limiter do tipo *token bucket*?
5. Como funciona um circuit breaker (estados e transições)?
6. Quando uma operação com LLM deve virar assíncrona?
7. Por que streaming melhora a experiência mesmo sem reduzir o tempo total?
8. Como calcular o custo por **fluxo** (não por chamada)?

------------------------------------------------------------------------

## 2. Sessão 1 — Setup (E0)

| # | Passo | Por que importa |
|---|---|---|
| 1 | Escolher diagramas como código: Mermaid (renderiza no GitHub) ou Structurizr (modelo C4 completo). | Diagramas versionados evoluem com o código. |
| 2 | Revisar o template de ADR em `docs/adr/0000-template.md`. | Todas as decisões do módulo viram ADRs. |
| 3 | Instalar o k6 (ou autocannon). | Teste de carga reproduzível por script. |
| 4 | Mapear em `docs/architecture/inventario.md` o que já existe: pacotes, serviços, dependências externas e fluxos. | Arquitetura começa pelo que existe, não por um desenho ideal. |

------------------------------------------------------------------------

## 3. Sessão 2 — Conceitos (E1)

### 3.1 Requisitos não funcionais quantificados

"Rápido" e "barato" não são requisitos. Requisitos são números verificáveis:

| Atributo | Exemplo para o copiloto |
|---|---|
| Latência | Classificação com p95 < 5 s; primeira parte do relatório em < 3 s via streaming |
| Disponibilidade | Se o provedor principal cair, o copiloto continua respondendo com modelo alternativo |
| Custo | < US$ 0,10 por investigação em média; alerta acima de US$ X por dia |
| Qualidade | Métricas do M07 acima dos limites definidos |
| Segurança | Nenhuma ação com efeito sem aprovação |

### 3.2 Modelo C4

Quatro níveis de zoom: **Contexto** (o sistema e quem o usa), **Containers** (aplicações e bancos que rodam separadamente), **Componentes** (partes de cada container) e **Código** (raramente necessário). Para este projeto, os três primeiros bastam.

**Para aprofundar:** c4model.com (seções de diagramas de contexto, container e componente).

### 3.3 Padrões específicos de IA

| Padrão | O que faz | Por que importa |
|---|---|---|
| **AI gateway** | Ponto único por onde passam todas as chamadas a LLMs: autenticação, roteamento, cache, rate limit, retry, fallback, registro de custo, guardrails | Centraliza preocupações transversais; evita que cada serviço reinvente |
| **Model router** | Escolhe o modelo por tipo de tarefa, complexidade ou orçamento | Classificar com um modelo barato e diagnosticar com um forte pode cortar muito o custo |
| **Abstração de provedor** | A interface do M02 | Permite fallback e troca |
| **Cache exato** | Mesma entrada → mesma resposta guardada | Seguro, mas acerta pouco |
| **Cache semântico** | Pergunta *parecida* → reusa resposta (por similaridade de embeddings) | Acerta mais, mas pode devolver a resposta de outra pergunta. Perigoso quando detalhes mudam a resposta |
| **Prompt caching do provedor** | O provedor reaproveita o processamento de um prefixo repetido (instruções, documentos) | Reduz custo e latência de entrada; exige manter o prefixo estável no início do prompt |

**Para aprofundar:** Google Cloud — Choose a design pattern for your agentic AI system, seção de trade-offs (https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system), e a documentação de prompt caching e de rate limits do seu provedor.

**Checagem:** dê um exemplo, no copiloto, em que o cache semântico causaria uma resposta errada e perigosa.

------------------------------------------------------------------------

## 4. Sessão 3 — Documento de arquitetura e gateway mínimo (E2, N2)

### 4.1 Documento

Em `docs/architecture/`:

- `README.md` com os requisitos não funcionais quantificados (seção 3.1, com os seus números).
- Diagramas C4 de contexto, containers e componentes do AI Operations Copilot.
- Fluxo de uma investigação, do pedido do usuário ao relatório (diagrama de sequência).
- Riscos conhecidos e onde cada um é tratado.

### 4.2 AI gateway mínimo

Evolua o `packages/llm-client` (ou crie um serviço) com:

1. **Router:** tarefas de classificação vão para o modelo barato; diagnóstico vai para o forte. A regra fica em configuração.
2. **Cache exato** com TTL para chamadas determinísticas (ex.: classificação com temperature 0).
3. **Rate limit** por usuário (token bucket).
4. **Circuit breaker** por provedor.
5. Métricas: chamadas, acertos de cache, aberturas do breaker, custo por modelo.

**Checkpoint N2:** testes unitários de cada mecanismo e o documento revisado por você contra os requisitos.

------------------------------------------------------------------------

## 5. Sessão 4 — Resiliência, assíncrono e custo (E1)

### 5.1 Circuit breaker

Três estados: **fechado** (chamadas passam; conta falhas), **aberto** (depois de N falhas, rejeita imediatamente por um tempo, sem martelar o provedor) e **meio-aberto** (deixa passar algumas chamadas de teste; se derem certo, fecha; se falharem, abre de novo). Combinado com fallback, o sistema troca de provedor rápido em vez de esperar timeouts.

### 5.2 Token bucket

Um "balde" com capacidade C que se enche a R fichas por segundo; cada requisição consome uma ficha (ou o número de tokens estimado). Permite rajadas curtas e limita a média. Lembre que os provedores também limitam você por requisições **e por tokens** por minuto.

### 5.3 Síncrono vs assíncrono

Uma investigação pode levar dezenas de segundos e várias chamadas. Torne-a **assíncrona** quando passar do tempo que um usuário ou um proxy HTTP tolera: a API aceita o pedido, devolve um id, processa em uma fila (com retry e checkpoints do M05) e o cliente acompanha por consulta de status ou por stream. **Streaming** mostra tokens à medida que são gerados: o tempo total é o mesmo, mas o usuário vê progresso em segundos e pode interromper.

### 5.4 Custo por fluxo

Uma investigação = classificação + N passos do agente + buscas de embeddings + relatório. Custo por fluxo = soma de todas as chamadas, que você já registra desde o M02. Projete o custo mensal por **volume** e identifique o passo dominante: é ali que router, cache e corte de contexto dão retorno.

**Checagem:** o breaker do provedor A abriu. Descreva o que acontece com as próximas 3 requisições, com e sem fallback configurado.

------------------------------------------------------------------------

## 6. Sessão 5 — Desafio de adaptação (E3, N3)

**"Dia ruim do provedor"**, sem tutorial:

1. Use o injetor de falhas do M02 para criar 3 cenários reproduzíveis (`pnpm chaos`): latência de 10 s, rajada de 429 e 30% de erros 5xx.
2. Para cada um, demonstre degradação graciosa: breaker abrindo e fechando, fallback de modelo, investigações longas indo para a fila assíncrona com acompanhamento de status.
3. Teste de carga com 50 investigações concorrentes (k6), com o provedor simulado (para não gastar), medindo p50, p95, taxa de erro e custo projetado **antes e depois** das proteções.
4. Relatórios em `evidence/caos-<data>.md` e `evidence/carga-<data>.md`.

**Decisões a registrar:** limiar e tempo do breaker; tamanho da fila; o que o usuário vê quando tudo falhar.

------------------------------------------------------------------------

## 7. Sessão 6 — Decisões e uso produtivo (E4, N4)

1. **Três ADRs** com alternativas e dados dos testes: (a) roteamento entre modelos, (b) estratégia de cache, (c) síncrono vs assíncrono para investigações.
2. **Estimativa de custo** por script (não planilha manual) para 100, 1.000 e 10.000 investigações por mês, usando os tokens medidos e os preços versionados.

### 7.1 Checklist de uso produtivo

- [ ] Requisitos não funcionais quantificados e verificados pelos testes.
- [ ] Testes de caos e carga versionados e reproduzíveis.
- [ ] Orçamento com alerta de custo definido.
- [ ] Diagramas atualizados com o que foi implementado.
- [ ] ADRs revisados e linkados no README do módulo.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 8. Ligação com o projeto integrador

O gateway é a porta de saída de todas as chamadas a LLMs do copiloto. O documento de arquitetura vira a referência das semanas 22–24, e os testes de caos rodam de novo contra o cluster na Consolidação 3.

------------------------------------------------------------------------

## 9. Perguntas prontas para a IA tutora

- "Estes são meus requisitos não funcionais. Quais não são verificáveis como estão escritos?"
- "Revise meu circuit breaker (código meu). Em que sequência de eventos ele fica preso no estado errado?"
- "Critique meu ADR de cache como um revisor cético. Que alternativa eu não considerei?"
- "Me faça 3 perguntas sobre quando tornar um fluxo assíncrono e corrija minhas respostas."

------------------------------------------------------------------------

## 10. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. Um ponto único por onde passam as chamadas a LLMs, concentrando autenticação, roteamento, cache, rate limit, retry, fallback, registro de custo e guardrails.
2. Um componente que escolhe o modelo para cada chamada por critérios como tipo de tarefa, complexidade, latência e orçamento.
3. Exato (seguro, acerta pouco), semântico (acerta mais, pode devolver resposta de outra pergunta) e prompt caching do provedor (reduz custo da entrada; exige prefixo estável).
4. Um balde com capacidade fixa reabastecido a taxa constante; cada requisição consome fichas; sem fichas, a requisição espera ou é rejeitada. Permite rajadas curtas e limita a média.
5. Fechado (passa e conta falhas) → aberto após N falhas (rejeita imediatamente por um tempo) → meio-aberto (testa poucas chamadas) → fecha se derem certo ou volta a abrir se falharem.
6. Quando pode passar do tempo tolerado por usuário ou infraestrutura, quando envolve vários passos ou retries, ou quando precisa sobreviver a falhas no meio do caminho.
7. Porque o usuário vê o início da resposta em segundos, percebe progresso e pode interromper, mesmo com o tempo total igual.
8. Somando o custo de todas as chamadas de um fluxo completo (classificação, passos do agente, embeddings, relatório), a partir do uso de tokens registrado, e projetando pelo volume.

</details>
