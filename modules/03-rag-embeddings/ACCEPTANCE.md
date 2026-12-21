# M03 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## RAG e Embeddings (avaliação começa aqui)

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
- [ ] Tag `m03-concluido` criada
