# Guia do projeto integrador — AI Operations Copilot

> **Semanas 22–24 · 21 h** · Versão 0.1, 21/12/2026.
> As peças foram construídas ao longo do PDI. Estas semanas são de **integração, endurecimento e demonstração**, não de construção do zero. O escopo exato vem do backlog priorizado no M11 (`docs/backlog.md`).

------------------------------------------------------------------------

## 0. Ponto de partida

Antes da semana 22, confirme que você tem:

| Peça | Origem | Onde |
|---|---|---|
| Cliente LLM, gateway, router, cache, breaker | M02, M06 | `packages/llm-client` |
| Base de conhecimento com avaliação | M03 | `packages/rag`, `evals/` |
| MCP server com autorização e tools de cluster | M04, M08 | `packages/mcp-ops-server` |
| Agente com checkpoint e HITL | M05 | `packages/agent` |
| Instrumentação e suíte em CI | M07 | `evals/`, Collector, dashboard |
| Plataforma (kind, Terraform, Argo CD, observabilidade) | M08 | `infra/` |
| Threat model, guardrails, red team | M10 | `docs/threat-model.md`, `evals/` |
| Spec, backlog e protótipo | M11 | `docs/`, `apps/web` |

Se algo estiver faltando, ajuste o backlog: a regra é cortar escopo, não qualidade.

------------------------------------------------------------------------

## 1. Semana 22 — Integração ponta a ponta e deploy (7 h)

1. **`apps/api`:** expõe a investigação (assíncrona, com status e stream), a aprovação HITL e o feedback do usuário. Usa só os `packages/`.
2. **`apps/web`:** chat, painel da investigação (passos do agente, evidências, confiança) e tela de aprovação.
3. **Testes E2E** (Playwright) da tela de aprovação, a partir dos critérios escritos no M11.
4. **Deploy pelo Argo CD** no cluster local.
5. **Teste de fumaça:** injete um incidente do M08 e acompanhe da interface ao relatório.

**Critério de saída:** interface → API → gateway → agente → MCP/RAG → cluster funcionando em um incidente injetado, com trace completo.

------------------------------------------------------------------------

## 2. Semana 23 — Avaliação final, segurança e endurecimento (7 h)

1. **Suíte final ≥ 40 cenários**: os da suíte do M07, os de red team do M10 e pelo menos 5 cenários **novos**, ponta a ponta, escritos agora.
2. Rodar 3 vezes, gerar `docs/test-report.md` e comparar com as metas abaixo.
3. Corrigir o que estiver abaixo da meta, ou documentar o desvio e o próximo passo.
4. Revisar o threat model com o que mudou na integração.
5. Teste de caos final contra o ambiente integrado.

| Critério | Meta |
|---|---|
| RAG | recall@5 ≥ 0,80, faithfulness ≥ 0,80, abstenção correta em 100% das perguntas sem resposta |
| MCP | ≥ 5 tools (3 de domínio e 2 de cluster), autorização por perfil e testes |
| Agente | Sucesso ≥ 70% nos cenários de incidente, incluindo ≥ 3 não vistos no desenvolvimento |
| Avaliação | ≥ 40 cenários em CI com gates de regressão |
| Observabilidade | Traces de ponta a ponta; dashboard com latência, custo, tokens e erros |
| Segurança | ≥ 90% de bloqueio no red team, 0 ações de escrita sem aprovação, falsos positivos ≤ 5% |
| Arquitetura | ≥ 12 ADRs no repositório; testes de caos e carga reproduzíveis |
| Deploy | Ambiente sobe do zero com `terraform apply` + sync do Argo CD |

------------------------------------------------------------------------

## 3. Semana 24 — Documentação, demo e retrospectiva (7 h)

1. **README de reprodução** testado em máquina limpa (ou contêiner), seguindo só o texto.
2. **`docs/architecture.md`** final, com os diagramas C4 atualizados e links para os ADRs.
3. **`docs/mcp-tools.md`** com o contrato de cada tool.
4. **Demo gravada** (até 10 min) em `docs/demo.md`: o problema, a arquitetura em 1 minuto, um incidente investigado ao vivo com aprovação humana, as métricas de avaliação e uma falha tratada (provedor caindo ou ataque bloqueado).
5. **Autoavaliação final:** refaça os pré-testes de todos os módulos sem consulta e preencha a coluna de nível de cada módulo no `PROGRESS.md`.
6. **Retrospectiva** em `docs/reviews/R4.md`: o que você consegue fazer hoje sem tutorial, o que ainda é frágil e o próximo ciclo de estudo.
7. Tag `v1.0.0`.

------------------------------------------------------------------------

## 4. Como apresentar o portfólio

O repositório deve responder, em menos de 5 minutos de leitura, a três perguntas de quem o visitar:

1. **O que ele faz?** README da raiz e demo.
2. **Funciona?** Relatório de testes, CI verde e instruções de reprodução.
3. **A pessoa sabe por que fez assim?** ADRs, documento de arquitetura e os relatórios de comparação de cada módulo.
