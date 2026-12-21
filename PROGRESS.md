# Progresso do PDI

> Atualize este arquivo ao fim de cada semana (ou ao mudar o status de um
> critério). Ele é a fonte da verdade; o README de cada módulo só repete o
> status.

**Semana atual:** 0 / 24 · **Início:** AAAA-MM-DD · **Previsão de término:** AAAA-MM-DD
**Horas acumuladas:** 0 h (meta: 168 h, faixa de 144 a 192 h)

Legenda de status: ⬜ não iniciado · 🟨 em andamento · 🟦 em validação (entregue, falta evidência) · ✅ concluído · ⏸️ pausado
Nível atingido: N1 compreensão · N2 implementação orientada · N3 autônoma · N4 decisão justificada

## 1. Milestones

| ID | Bloco | Semanas | Status | Nível | Entregável | Bypass usado | Evidência | Tag |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M00 | Nivelamento (opcional) | 0 | ⬜ | — | Testes de pré-requisitos | — | — | — |
| M01 | Fundamentos de IA e LLMs | 1 | ⬜ | — | Experimento agulha + ADR de modelo | — | — | — |
| M02 | APIs e Prompt Engineering | 2–3 | ⬜ | — | `/classify-incident` + 1º golden set | — | — | — |
| M03 | RAG e Embeddings | 4–5 | ⬜ | — (meta N4) | RAG avaliado + ADR de chunking | — | — | — |
| R1 | Consolidação 1 (Gate 1) | 6 | ⬜ | — | `docs/reviews/R1.md` | — | — | — |
| M04 | MCP | 7–8 | ⬜ | — (meta N4) | MCP remoto com autorização | — | — | — |
| M05 | Agentes | 9–11 | ⬜ | — (meta N4) | Agente com checkpoint e HITL | — | — | — |
| R2 | Consolidação 2 (Gate 2, integrador v0) | 12 | ⬜ | — | `docs/reviews/R2.md` | — | — | — |
| M06 | Arquitetura | 13–14 | ⬜ | — (meta N4) | AI gateway + caos/carga + ADRs | — | — | — |
| M07 | Avaliação e observabilidade | 15 | ⬜ | — (meta N4) | Suíte ≥ 30 cenários em CI | — | — | — |
| M08 | DevOps e AIOps | 16–18 | ⬜ | — | Terraform + Argo CD + 3 incidentes | — | — | — |
| R3 | Consolidação 3 (Gate 3, integrador v0.5) | 19 | ⬜ | — | `docs/reviews/R3.md` | — | — | — |
| M10 | Segurança e governança | 20 | ⬜ | — | Red team + matriz de riscos | — | — | — |
| M09 | Fine-tuning (½ semana) | 21 | ⬜ | — | Comparação LoRA vs API + ADR | — | — | — |
| M11 | UX/UI e gestão (½ semana) | 21 | ⬜ | — | Spec + backlog do integrador | — | — | — |
| P | Projeto integrador | 22–24 | ⬜ | — | AI Operations Copilot + demo | — | — | — |
| R4 | Retrospectiva final | 24 | ⬜ | — | `docs/reviews/R4.md` | — | — | — |

> Um módulo só fica ✅ com N3. N4 é obrigatório em M03, M04, M05, M06 e M07. Na coluna "Bypass usado", registre as etapas puladas e para onde foram as horas.

## 2. Dependências

```mermaid
flowchart LR
  M01[M01 Fundamentos] --> M02[M02 APIs/Prompt]
  M02 --> M03[M03 RAG]
  M03 --> M04[M04 MCP]
  M03 --> M05[M05 Agentes]
  M04 --> M05
  M05 --> M06[M06 Arquitetura]
  M03 --> M07[M07 Avaliação]
  M05 --> M07
  M06 --> M08[M08 DevOps/AIOps]
  M07 --> M08
  M03 --> M09[M09 Fine-Tuning]
  M07 --> M09
  M04 --> M10[M10 Segurança]
  M05 --> M10
  M05 --> M11[M11 UX/Gestão]
  M10 --> M11
  M08 --> P[Projeto integrador]
  M09 --> P
  M10 --> P
  M11 --> P
```

| Módulo | Depende de | Por quê |
| --- | --- | --- |
| M02 | M01 | Tokens, contexto e parâmetros explicam custo e comportamento da API |
| M03 | M02 | Usa `packages/llm-client` para embeddings e geração |
| M04 | M03 | A primeira ferramenta MCP expõe a busca do RAG |
| M05 | M03, M04 | O agente usa RAG e ferramentas MCP |
| M06 | M05 | A arquitetura de referência descreve o que já foi construído |
| M07 | M03, M05 | Avalia RAG e agente |
| M08 | M06, M07 | Implanta a arquitetura e instrumenta com observabilidade |
| M09 | M03, M07 | Compara fine-tuning com RAG usando o mesmo dataset de avaliação |
| M10 | M04, M05 | Controles de permissão em ferramentas e agentes |
| M11 | M05, M10 | A interface expõe o HITL do agente e os controles de segurança |
| P | todos | Integra os pacotes promovidos |

## 3. Promoção para `packages/`

| Pacote | Origem | Promovido em | Usado por |
| --- | --- | --- | --- |
| `llm-client` | M02 | — | M03, M05, P |
| `rag` | M03 | — | M05, M08, P |
| `mcp-ops-server` | M04 | — | M05, M08, P |
| `agent` | M05 | — | M08, P |
| `evals/` | M03 → M07 | — | M09, P |
| `infra/` | M08 | — | P |

## 4. Indicadores de evolução

| Indicador | Meta | Atual | Como medir |
| --- | --- | --- | --- |
| Dedicação semanal | 6–8 h | — | Registro semanal na seção 5 |
| Aderência ao cronograma | Desvio ≤ 1 semana | — | Semana atual vs. módulo em andamento |
| Módulos concluídos (✅) | 11 | 0 | Tabela da seção 1 |
| Módulos em N3 ou N4 | ≥ 8 | 0 | Coluna "Nível" |
| ADRs registrados | ≥ 10 | 1 | `docs/adr/` |
| Experimentos documentados | ≥ 15 | 0 | `modules/*/experiments/EXP-*.md` |
| Cenários de avaliação | ≥ 30 | 0 | `evals/datasets/` |
| Ferramentas MCP | ≥ 3 | 0 | `packages/mcp-ops-server` |
| Cobertura de testes nos `packages/` | ≥ 70% | — | Relatório do CI |
| Consolidações aprovadas (gates) | 3 | 0 | `docs/reviews/` |
| Acerto N1 sem consulta (antes → depois) | ≥ 80% depois | — | `modules/*/notes/autoavaliacao.md` |
| Horas realocadas por bypass | — | 0 h | Coluna "Bypass usado" |
| Deploy demonstrável | 1 | 0 | Link/gravação em `projeto-integrador/docs/demo.md` |

> **[SUPOSIÇÃO]** As metas de ADRs, experimentos, nível N3/N4 e cobertura não
> estão no PDI; foram propostas para tornar a evolução mensurável.

## 5. Registro semanal

| Semana | Datas | Horas | Módulo | O que foi entregue | Bloqueios / desvios |
| --- | --- | --- | --- | --- | --- |
| 1 | | | M01 | | |
| 2 | | | M02 | | |
| 3 | | | M02 | | |
| … | | | | | |
