# Guia das semanas de consolidação

> **Semanas 6, 12 e 19 · 7 h cada** · Versão 0.1, 21/12/2026.
> A consolidação existe para evitar aprendizado superficial: você revisa sem consulta, fecha pendências, resolve um desafio que cruza os módulos e só avança se passar no *gate*. O registro de cada uma vai em `docs/reviews/R1.md`, `R2.md` e `R3.md`, a partir do [template](../docs/reviews/TEMPLATE-revisao.md).

------------------------------------------------------------------------

## 1. Estrutura padrão (7 h)

| Bloco | Tempo | O que fazer | Evidência |
|---|---|---|---|
| **1. Revisão espaçada** | 1,5 h | Responder de novo, **sem consulta**, aos pré-testes de todos os módulos do bloco. Comparar com as respostas anteriores. Para cada erro, reler só aquela seção do guia. | `notes/autoavaliacao.md` de cada módulo (nova data) |
| **2. Dívida técnica** | 2 h | Fechar pendências de N3 e N4, refatorar e garantir que tudo roda a partir de um **clone limpo**, seguindo só o README. | Commit e log da execução limpa |
| **3. Desafio cruzado** | 2,5 h | Um exercício novo que combina os módulos do bloco (abaixo), sem tutorial. | `docs/reviews/RN.md` com resultado |
| **4. Retrospectiva** | 1 h | Atualizar o `PROGRESS.md`, registrar o que funcionou, o que travou e ajustar o plano das próximas 6 semanas. | `docs/reviews/RN.md` |

**Como fazer o "clone limpo":** clone o repositório em outra pasta (ou num contêiner), siga o README do módulo do começo ao fim sem usar nada que já esteja configurado na sua máquina e anote cada passo que faltou na documentação.

**Se o gate não passar:** a semana seguinte começa pelo que falta, e o cronograma é ajustado no `PROGRESS.md`. Não se avança "devendo" um gate.

------------------------------------------------------------------------

## 2. Consolidação 1 — Semana 6 (M01 a M03)

**Desafio cruzado:** troque o modelo de embeddings **ou** o provedor de LLM (usando a abstração do M02) e rode as avaliações do M02 e do M03. Explique, com os números, por que as métricas mudaram (ou não). Ajuste as metas do M03 com base nos dados reais, se for o caso.

**Gate 1 (todos obrigatórios):**
- [ ] M01 a M03 em N3; M03 em N4.
- [ ] `docker compose up` + avaliação do RAG funcionam a partir de um clone limpo.
- [ ] Pré-testes de M01 a M03 com ≥ 80% de acerto sem consulta.
- [ ] Nivelamento pendente (se houver) concluído.

------------------------------------------------------------------------

## 3. Consolidação 2 — Semana 12 (M04 e M05)

**Desafio cruzado — integrador v0:** o agente investiga um incidente **novo**, que você não usou em nenhum teste, usando só as tools do MCP server remoto (com autenticação), incluindo a busca no RAG. Registre o trace completo e avalie o relatório gerado.

**Gate 2:**
- [ ] M04 e M05 em N4.
- [ ] Fluxo agente → MCP → RAG ponta a ponta, com trace.
- [ ] HITL funcionando, inclusive após reinício do processo.
- [ ] Pré-testes de M04 e M05 com ≥ 80%.

------------------------------------------------------------------------

## 4. Consolidação 3 — Semana 19 (M06 a M08)

**Desafio cruzado — integrador v0.5:** rode os testes de caos do M06 **contra o ambiente Kubernetes do M08** e mostre, no dashboard, o circuit breaker atuando e o fallback acontecendo, com a suíte de avaliação passando depois da recuperação.

**Use também as horas de dívida técnica** para gerar e revisar o dataset do M09 (fine-tuning), que acontece na semana 21.

**Gate 3:**
- [ ] M06 e M07 em N4; M08 em N3, incluindo drift e rollback GitOps.
- [ ] Stack completa no cluster local, com a suíte de avaliação na CI.
- [ ] Pré-testes de M06 a M08 com ≥ 80%.
- [ ] Dataset do M09 pronto.
