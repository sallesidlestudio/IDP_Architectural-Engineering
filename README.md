# PDI — Engenharia de IA Aplicada

Plano de Desenvolvimento Individual autodidata de **24 semanas** para desenvolver competência prática em projetar, implementar, integrar, avaliar e operar soluções de IA aplicada. Todo o estudo gera entregáveis verificáveis neste repositório e converge para o projeto integrador **[AI Operations Copilot](projeto-integrador/)**.

> Status atual: ver [PROGRESS.md](PROGRESS.md) · Semana atual: **0 / 24**

## Por onde começar

1. Leia o plano completo: **[docs/pdi/PDI.md](docs/pdi/PDI.md)** (níveis de domínio, cronograma, competências, consolidações e suposições).
2. Faça os testes do [guia de nivelamento](modules/00-nivelamento/GUIA.md) (terminal, Git, TypeScript, HTTP, Docker, SQL, Python). O que não passar vira a Semana 0 opcional.
3. Abra o módulo da semana em [`modules/`](modules/) e siga o **`GUIA.md`** dele. O `ACCEPTANCE.md` diz quando o módulo está concluído.

## Como este repositório prova aprendizado

Um módulo só é concluído com **evidência** de aplicação, nunca por ter assistido a um curso. Cada competência tem critérios em quatro níveis:

| Nível | Significado | Evidência típica |
| --- | --- | --- |
| N1 · Compreensão | Explico sem consulta | Pré-teste e pós-teste em `notes/autoavaliacao.md` |
| N2 · Implementação orientada | Construo seguindo a documentação oficial | Código próprio + testes passando |
| N3 · Implementação autônoma | Resolvo o desafio de adaptação, sem tutorial | Experimento com resultado medido |
| N4 · Decisão justificada | Escolho entre alternativas com dados | ADR + comparação medida |

Cada competência vai do **setup do ambiente (E0)** até o **uso produtivo (E4)**, com um teste de bypass para pular o que já domino. A IA entra como tutora e revisora: o código é meu.

## Roadmap (v2)

| Semanas | Bloco | Guia | Entregável principal |
| --- | --- | --- | --- |
| 0 (opcional) | [Nivelamento](modules/00-nivelamento/) | [GUIA](modules/00-nivelamento/GUIA.md) | Testes de pré-requisitos |
| 1 | [M01 · Fundamentos de IA e LLMs](modules/01-fundamentos-llm/) | [GUIA](modules/01-fundamentos-llm/GUIA.md) | Experimento de contexto e custo + ADR de modelo |
| 2–3 | [M02 · APIs e Prompt Engineering](modules/02-apis-prompt-engineering/) | [GUIA](modules/02-apis-prompt-engineering/GUIA.md) | API com JSON validado, fallback e 1º golden set |
| 4–5 | [M03 · RAG e Embeddings](modules/03-rag-embeddings/) | [GUIA](modules/03-rag-embeddings/GUIA.md) | RAG com pgvector, citações e avaliação |
| **6** | **Consolidação 1** | [GUIA](consolidacoes/GUIA.md) | Gate 1 |
| 7–8 | [M04 · MCP](modules/04-mcp/) | [GUIA](modules/04-mcp/GUIA.md) | MCP server remoto com autorização e client próprio |
| 9–11 | [M05 · Agentes](modules/05-agentes/) | [GUIA](modules/05-agentes/GUIA.md) | Agente com checkpoint, HITL e avaliação |
| **12** | **Consolidação 2** | [GUIA](consolidacoes/GUIA.md) | Gate 2 · integrador v0 |
| 13–14 | [M06 · Arquitetura](modules/06-arquitetura/) | [GUIA](modules/06-arquitetura/GUIA.md) | AI gateway + testes de caos e carga + ADRs |
| 15 | [M07 · Avaliação e observabilidade](modules/07-avaliacao-observabilidade/) | [GUIA](modules/07-avaliacao-observabilidade/GUIA.md) | Suíte ≥ 30 cenários bloqueando regressão na CI |
| 16–18 | [M08 · DevOps e AIOps](modules/08-devops-aiops/) | [GUIA](modules/08-devops-aiops/GUIA.md) | Terraform + Argo CD + agente de troubleshooting |
| **19** | **Consolidação 3** | [GUIA](consolidacoes/GUIA.md) | Gate 3 · integrador v0.5 |
| 20 | [M10 · Segurança e governança](modules/10-seguranca-governanca/) | [GUIA](modules/10-seguranca-governanca/GUIA.md) | Red team automatizado + matriz de riscos |
| 21 | [M09 · Fine-tuning](modules/09-fine-tuning/) (½) e [M11 · UX/Gestão](modules/11-ux-gestao/) (½) | [GUIA M09](modules/09-fine-tuning/GUIA.md) · [GUIA M11](modules/11-ux-gestao/GUIA.md) | ADR de fine-tuning + backlog do integrador |
| 22–24 | [Projeto integrador](projeto-integrador/) | [GUIA](projeto-integrador/GUIA.md) | AI Operations Copilot funcional e implantado |

## Navegação

| Pasta | Conteúdo |
| --- | --- |
| [`docs/pdi/`](docs/pdi/) | O plano (v2) e o histórico da v1 |
| [`docs/referencias.md`](docs/referencias.md) | Materiais curados e validados por competência |
| [`modules/`](modules/) | Um diretório por competência: guia, critérios, referências, notas, código, experimentos, testes, evidências |
| [`packages/`](packages/) | Código promovido dos módulos e reaproveitado pelo integrador |
| [`evals/`](evals/) | Golden datasets e scripts de avaliação compartilhados |
| [`infra/`](infra/) | Docker, Kubernetes, Terraform, Argo CD e observabilidade |
| [`docs/adr/`](docs/adr/) | Registros de decisões arquiteturais |
| [`docs/architecture/`](docs/architecture/) | Diagramas e documento de arquitetura |
| [`consolidacoes/`](consolidacoes/) | Guia das semanas de consolidação (6, 12 e 19) |
| [`docs/reviews/`](docs/reviews/) | Registros das consolidações e da retrospectiva final |
| [`projeto-integrador/`](projeto-integrador/) | AI Operations Copilot |
| [`docs/estrutura-do-repositorio.md`](docs/estrutura-do-repositorio.md) | Convenções de pastas, branches, commits e tags |

## Stack

TypeScript · Node.js · LangGraph · MCP · PostgreSQL + pgvector · Docker · Kubernetes · Helm · Terraform · Argo CD · OpenTelemetry · Prometheus · Grafana. Python apenas onde o ecossistema exige (Ragas, fine-tuning). Cada ferramenta entra só no módulo que precisa dela, e o motivo fica em um ADR.

## Ritmo

7 horas por semana em média (faixa de 6 a 8 h), 168 h no total, com três semanas de consolidação (6, 12 e 19).
