# Guia de estudo — M03 RAG e Embeddings

> **PDI Engenharia de IA Aplicada · Semanas 4–5 · 14 h · N4 obrigatório** · Versão 0.1, 21/12/2026.
> A avaliação começa aqui: você não termina o módulo sem medir a qualidade do que construiu. Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

**Regra da IA tutora:** o código é seu. Você **pode** usar IA para gerar o corpus fictício (runbooks e postmortems), revisando por amostragem, porque ele não é o objeto de estudo.

| Sessão | Semana | Conteúdo | Etapa | Tempo |
|---|---|---|---|---|
| 1 | 4 | Pré-teste, Postgres + pgvector no Docker, corpus | E0 | 2 h |
| 2 | 4 | Conceitos: embeddings, chunking, busca vetorial, índices | E1 | 1,5 h |
| 3 | 4 | Prática guiada: pipeline RAG com citações | E2 (N2) | 3,5 h |
| 4 | 5 | Conceitos: por que RAG falha e como medir | E1 | 1 h |
| 5 | 5 | Golden set e avaliação | E2 (N2) | 2 h |
| 6 | 5 | Desafio: novo tipo de documento e busca híbrida | E3 (N3) | 2,5 h |
| 7 | 5 | Experimento comparativo, ADR e uso produtivo | E4 (N4) | 1,5 h |

**Teste de bypass:** se você usa Postgres e Docker no dia a dia, pule a parte de infraestrutura da sessão 1 (ainda precisa montar o corpus). Se já trabalhou com embeddings e acertar 7 de 8 no pré-teste, concentre as horas nas sessões 5 a 7.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

1. O que é RAG e que problema do LLM ele resolve?
2. O que é um embedding de texto e como se mede a semelhança entre dois?
3. Por que dividir documentos em chunks? O que acontece com chunks muito grandes ou muito pequenos?
4. Qual a diferença entre um índice HNSW e um IVFFlat?
5. O que é busca híbrida e por que ela pode superar a busca só vetorial?
6. O que é reranking?
7. Qual a diferença entre métricas de recuperação (recall@k, MRR) e de geração (faithfulness)?
8. Cite três razões pelas quais um RAG responde errado mesmo com o documento certo na base.

------------------------------------------------------------------------

## 2. Sessão 1 — Setup (E0)

### 2.1 Infraestrutura

| # | Passo | Por que importa | Armadilha comum |
|---|---|---|---|
| 1 | Instalar Docker e Docker Compose. Rodar `docker run hello-world`. | Banco reproduzível em qualquer máquina. | Instalar o Postgres direto na máquina; o ambiente deixa de ser reproduzível. |
| 2 | Criar `infra/docker/compose.yml` com um Postgres que já traga a extensão pgvector (há imagens oficiais do projeto pgvector) e um **volume nomeado**. | Sem volume, os dados somem quando o contêiner é recriado. | Usar a tag `latest`; fixe a versão. |
| 3 | Conectar com psql ou DBeaver e rodar `CREATE EXTENSION vector;`. | Confirma que a extensão está disponível. | — |
| 4 | Escolher uma ferramenta de *migrations* e criar a primeira (tabelas `documents` e `chunks`). | O schema evolui (índices, colunas) e precisa ser versionado. | Criar tabelas à mão no cliente SQL. |
| 5 | Escolher o modelo de embeddings (API do seu provedor ou um modelo local) e anotar a **dimensão** do vetor. | A coluna `vector(N)` depende da dimensão. Trocar de modelo exige reindexar tudo. | Misturar vetores de modelos diferentes na mesma tabela. |
| 6 | Instalar o `pgvector-node` (cliente para TypeScript) e o driver do Postgres. | Integração tipada com o banco. | — |

### 2.2 Corpus do e-commerce fictício

Crie em `evals/corpus/` de **20 a 30 documentos em Markdown**: runbooks (ex.: "Pool de conexões esgotado no payments", "Fila de pedidos acumulando no checkout", "Failover do Postgres") e postmortems (com data, linha do tempo, causa raiz e ações). Gere com IA se quiser, mas **revise pelo menos 5** e garanta que existam fatos específicos e verificáveis (números, nomes de comandos, limites) para as perguntas de avaliação. Guarde os prompts usados em `notes/LOG.md`.

**Checkpoint E0:** `docker compose up` sobe o banco, a migration cria as tabelas, e o corpus está versionado.

------------------------------------------------------------------------

## 3. Sessão 2 — Conceitos: do documento ao vetor (E1)

### 3.1 Por que RAG

O LLM só conhece o que estava no treino (M01). Para responder sobre **os seus** runbooks, é preciso colocar os trechos relevantes no contexto. RAG (*Retrieval-Augmented Generation*) é isso: **recuperar** os trechos certos e **gerar** a resposta com base neles. As alternativas: colocar tudo no contexto (caro, lento e sofre com *lost in the middle* quando a base cresce) ou fine-tuning (M09: ruim para conhecimento que muda e não dá fontes).

### 3.2 Embeddings de texto e similaridade

Um modelo de embeddings transforma um texto inteiro em um vetor de dimensão fixa. Textos com significado parecido geram vetores próximos, mesmo sem palavras em comum.

- **Similaridade de cosseno** mede o ângulo entre os vetores (1 = mesma direção). **Produto interno** é equivalente ao cosseno quando os vetores estão normalizados (comprimento 1), e é mais rápido. **Distância euclidiana (L2)** mede a distância "em linha reta".
- No pgvector, os operadores são `<=>` (distância de cosseno), `<#>` (produto interno negativo) e `<->` (L2). Use o operador coerente com o índice que criar.
- O mesmo modelo precisa ser usado para indexar e para consultar.

**Para aprofundar:** Google MLCC — Embeddings (https://developers.google.com/machine-learning/crash-course/embeddings).

### 3.3 Chunking

Um vetor por documento inteiro mistura muitos assuntos e perde precisão. Por isso o documento é dividido em **chunks**:

| Estratégia | Como | Bom para | Risco |
|---|---|---|---|
| Tamanho fixo com overlap | N tokens por chunk, com M tokens repetidos entre vizinhos | Texto corrido, implementação simples | Corta no meio de uma ideia, de uma tabela ou de um bloco de código |
| Estrutural | Divide por seções (títulos do Markdown) | Runbooks e documentação | Seções muito longas ou muito curtas |
| Híbrida | Estrutural primeiro; subdivide seções grandes com tamanho fixo | Corpus misto | Mais código |

Regras práticas: chunks pequenos demais perdem contexto ("reinicie o serviço" sem dizer qual); grandes demais diluem o significado e gastam contexto. Guarde **metadados** em cada chunk (documento, título da seção, posição), porque eles alimentam as citações e os filtros. Uma técnica útil é prefixar cada chunk com o título do documento e da seção antes de gerar o embedding.

### 3.4 Busca vetorial e índices

Sem índice, o Postgres compara a pergunta com **todos** os vetores (busca exata). Com milhares de chunks isso é rápido; com milhões, não. Os índices aproximados trocam um pouco de recall por velocidade:

| Índice | Ideia | Prós | Contras |
|---|---|---|---|
| **HNSW** | Grafo em camadas que navega até os vizinhos mais próximos | Ótimo recall e velocidade de consulta; pode ser criado com a tabela vazia | Mais memória e construção mais lenta |
| **IVFFlat** | Agrupa vetores em listas (clusters) e busca só nas listas mais próximas | Construção rápida, menos memória | Precisa de dados para treinar as listas; recall menor se mal configurado |

Para o tamanho deste projeto, a busca exata funciona. Crie o índice HNSW mesmo assim, para aprender e para comparar latência no N4.

**Para aprofundar:** README do pgvector (https://github.com/pgvector/pgvector), seções de operadores de distância, HNSW e IVFFlat.

**Checagem:** você trocou o modelo de embeddings de 1.536 para 768 dimensões. O que precisa ser refeito?

------------------------------------------------------------------------

## 4. Sessão 3 — Prática guiada: pipeline RAG (E2, N2)

Construa, em `modules/03-rag-embeddings/src/`, as quatro etapas:

1. **Ingestão:** lê os Markdown do corpus, extrai metadados (título, tipo, data) e calcula um hash do conteúdo.
2. **Chunking + embeddings:** divide (comece pela estratégia estrutural), gera os embeddings em lote e grava `chunks` com texto, vetor e metadados.
3. **Busca:** recebe a pergunta, gera o embedding e retorna os top-k chunks com a distância.
4. **Geração:** monta o prompt com os chunks numerados e instruções claras: responder **só** com base nos trechos, citar no formato `[doc#chunk]` e responder "não encontrei essa informação nos documentos" quando for o caso. Use o `packages/llm-client` do M02.

Requisitos:
- `pnpm --filter @pdi/m03 ingest` indexa o corpus do zero.
- `pnpm --filter @pdi/m03 ask "pergunta"` mostra a resposta, as citações e os trechos recuperados.
- Teste do chunking (casos: seção vazia, seção enorme, bloco de código).

**Checkpoint:** 5 perguntas feitas à mão retornam respostas citadas e coerentes.

------------------------------------------------------------------------

## 5. Sessão 4 — Conceitos: por que RAG falha e como medir (E1)

### 5.1 Onde o RAG erra

| Falha | Sintoma | Onde investigar |
|---|---|---|
| Recuperação | O trecho certo não veio no top-k | Chunking, modelo de embeddings, formulação da pergunta, falta de busca por palavra-chave |
| Ordenação | O trecho certo veio, mas em 8º lugar e foi ignorado | Reranking, número de trechos, posição no prompt |
| Contexto quebrado | O trecho veio sem a informação vizinha necessária | Tamanho do chunk, overlap, metadados |
| Geração | O trecho estava lá, mas o modelo misturou com conhecimento próprio ou inventou | Prompt, temperature, instrução de abstenção |
| Corpus | A informação não existe ou está contraditória | Curadoria da base |

Por isso se avalia **separadamente** a recuperação e a geração: elas falham por motivos diferentes e se corrigem de formas diferentes.

### 5.2 Busca híbrida e reranking

- **Busca por palavra-chave** (BM25 ou o full-text search do Postgres, com `tsvector` e `ts_rank`) acerta termos exatos que embeddings podem perder: códigos de erro, nomes de serviços, comandos.
- **Busca híbrida** roda as duas buscas e combina os rankings. A forma mais simples e robusta é **Reciprocal Rank Fusion (RRF)**: a pontuação de um chunk é a soma de `1 / (k + posição)` em cada lista, com `k` em torno de 60. Não exige calibrar escalas diferentes de pontuação.
- **Reranking:** recupere mais candidatos (ex.: 20) e use um modelo de reranking ou o próprio LLM para reordenar e ficar com os 5 melhores. Melhora a precisão, mas custa latência e dinheiro.

**Para aprofundar:** Anthropic — Contextual Retrieval (https://www.anthropic.com/engineering/contextual-retrieval). Mostra, com números, o ganho de busca híbrida, contexto no chunk e reranking. E o vídeo do freeCodeCamp *Learn RAG From Scratch* (https://www.youtube.com/watch?v=sVcwVQRHIc8) 🐍 para técnicas como multi-query e RAG Fusion (assista às partes de indexação e recuperação).

### 5.3 Métricas

| Métrica | Mede | Como calcular |
|---|---|---|
| **recall@k** | Os chunks relevantes apareceram entre os k primeiros? | Relevantes recuperados no top-k ÷ total de relevantes |
| **MRR** | Quão alto aparece o primeiro chunk relevante | Média de `1 / posição do primeiro relevante` |
| **Faithfulness** | A resposta é sustentada pelos trechos? | Quebrar a resposta em afirmações e checar cada uma contra os trechos (manual ou com LLM-juiz) |
| **Relevância da resposta** | A resposta atende à pergunta? | Julgamento manual ou LLM-juiz |
| **Abstenção correta** | Diz "não sei" quando a informação não existe? | Perguntas sem resposta no corpus |

As de recuperação são **determinísticas** e baratas: calcule-as sempre. As de geração usam julgamento e precisam de calibração (5.4).

### 5.4 LLM como juiz

Usar um LLM para avaliar respostas escala bem, mas o juiz também erra e tem vieses (prefere respostas longas, pode favorecer o próprio estilo). Antes de confiar: rotule 10 respostas manualmente, rode o juiz nelas e meça a concordância. Abaixo de 80%, melhore o prompt do juiz (critérios explícitos, saída estruturada com justificativa) antes de usar.

**Para aprofundar:** métricas do Ragas (https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/) 🐍. Você pode rodar o Ragas como script Python separado ou reimplementar 2 ou 3 métricas em TypeScript, o que ensina mais.

------------------------------------------------------------------------

## 6. Sessão 5 — Golden set e avaliação (E2, N2)

Crie `evals/datasets/rag-golden.jsonl` com **23 itens**:

- 20 perguntas com: pergunta, ids dos chunks (ou trechos) relevantes, resposta de referência e tipo (factual, procedimento, comparação);
- 3 perguntas cuja resposta **não está** no corpus.

Anote os chunks relevantes **olhando o corpus**, não o que o sistema retornou, senão a avaliação fica viciada. Escreva um runner (`pnpm --filter @pdi/m03 eval`) que gera `evidence/rag-<data>.md` com métricas por pergunta e agregadas, e a configuração usada (modelo, chunking, top-k).

**Checkpoint N2:** relatório gerado com recall@5, MRR, faithfulness (com o juiz calibrado) e abstenção correta.

------------------------------------------------------------------------

## 7. Sessão 6 — Desafio de adaptação (E3, N3)

Sem tutorial.

1. Adicione ao corpus 5 postmortems com **tabelas de linha do tempo e blocos de log**, e 5 perguntas que exijam **combinar dois documentos** (ex.: "o incidente de março seguiu os passos do runbook de failover?").
2. Adapte o chunking para não quebrar tabelas e blocos de código.
3. Implemente a **busca híbrida** com o full-text search do Postgres (`tsvector`, com configuração de idioma `portuguese`) e RRF, sem biblioteca pronta de RAG.
4. As perguntas novas precisam funcionar **sem as métricas das 20 originais caírem mais de 5 pontos**.

**Decisões a registrar:** como representar uma tabela num chunk? A pergunta multi-documento precisa de mais chunks no top-k ou de outra estratégia?

------------------------------------------------------------------------

## 8. Sessão 7 — Decisão e uso produtivo (E4, N4)

### 8.1 Experimento

Compare pelo menos 2 estratégias de chunking × (só vetor vs híbrida), na mesma base e no mesmo golden set. Tabela com recall@5, MRR, faithfulness, latência p50 da busca e custo de indexação. Registre o ADR com a escolha. Metas de referência: recall@5 ≥ 0,80, faithfulness ≥ 0,80 e 3/3 abstenções corretas. Se não atingir, o ADR explica o porquê e o próximo passo.

### 8.2 Checklist de uso produtivo

- [ ] Reindexação **incremental**: só documentos com hash alterado são reprocessados; documentos removidos saem do índice.
- [ ] Índice HNSW criado por migration, com o operador coerente com a métrica.
- [ ] Um documento corrompido gera log de erro e não derruba a ingestão inteira.
- [ ] Embeddings gerados em lote, com retry (reuse o `llm-client`).
- [ ] Avaliação rodando por um comando e gerando relatório versionado.
- [ ] README com o passo a passo, do `docker compose up` até a primeira pergunta.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 9. Ligação com o projeto integrador

O pipeline vira `packages/rag` e a base de conhecimento do AI Operations Copilot. No M04, a busca vira a ferramenta MCP `search_runbooks`. O golden set entra na suíte do M07, e o corpus recebe documentos maliciosos no red team do M10.

------------------------------------------------------------------------

## 10. Perguntas prontas para a IA tutora

- "Explique a diferença entre HNSW e IVFFlat como se eu fosse um engenheiro de backend, e depois me faça 3 perguntas para checar."
- "Este é o meu prompt de geração com citações. Em que situações ele deixaria o modelo inventar? Não reescreva."
- "Estes são os resultados do meu experimento. Que conclusão NÃO dá para tirar com esses dados?"
- "Revise minha implementação de RRF (escrita por mim) e aponte erros, sem corrigir o código."

------------------------------------------------------------------------

## 11. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. RAG recupera trechos relevantes de uma base externa e os coloca no contexto para o modelo responder com base neles. Resolve conhecimento ausente, desatualizado ou privado e permite citar fontes.
2. Vetor de dimensão fixa que representa o significado do texto. Semelhança por cosseno (ou produto interno com vetores normalizados, ou distância euclidiana).
3. Para que cada vetor represente um assunto e caiba no contexto. Grandes demais diluem o significado e gastam contexto; pequenos demais perdem informação necessária.
4. HNSW: grafo em camadas, ótimo recall e velocidade de consulta, mais memória e construção lenta. IVFFlat: agrupa em listas e busca nas mais próximas, construção rápida e menos memória, exige dados para treinar e tem recall menor se mal configurado.
5. Combina busca vetorial com busca por palavra-chave (BM25 ou full-text), por exemplo com RRF. Acerta termos exatos (códigos, nomes, comandos) que embeddings podem perder.
6. Reordenar um conjunto maior de candidatos com um modelo mais preciso, para ficar com os melhores.
7. Recuperação: se os trechos certos foram encontrados e em que posição (determinístico). Geração: se a resposta é sustentada pelos trechos e atende à pergunta (exige julgamento).
8. Quaisquer três: trecho fora do top-k; trecho mal ranqueado e ignorado; chunk sem o contexto vizinho; modelo misturou conhecimento próprio; prompt sem instrução de abstenção; documentos contraditórios; pergunta exige combinar documentos.

</details>
