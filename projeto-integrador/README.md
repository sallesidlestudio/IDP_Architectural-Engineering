# AI Operations Copilot (projeto integrador · semanas 22–24)

> Roteiro das três semanas: [GUIA.md](GUIA.md).

Assistente para diagnóstico e troubleshooting de aplicações e infraestrutura:
consulta runbooks (RAG), logs, métricas e eventos (MCP), e recomenda ações com
aprovação humana antes de qualquer alteração.

## Composição

| Componente | Vem de | Pacote |
| --- | --- | --- |
| Cliente LLM, custos, fallback | M02, M06 | `@pdi/llm-client` |
| Base de conhecimento (runbooks) | M03 | `@pdi/rag` |
| Ferramentas de operação | M04, M08 | `@pdi/mcp-ops-server` |
| Orquestrador de diagnóstico | M05 | `@pdi/agent` |
| Avaliação (≥ 40 cenários na entrega) | M07, M10 | `evals/` |
| Deploy e observabilidade | M08 | `infra/` |
| Controles de segurança | M10 | `docs/threat-model.md` |
| Interface | M11 | `apps/web` |

## Critérios de conclusão

| Critério | Evidência | Status |
| --- | --- | --- |
| RAG funcional | Respostas fundamentadas com fontes | ⬜ |
| MCP funcional | Ferramentas acessíveis pelo agente | ⬜ |
| Agente operacional | Fluxo de diagnóstico controlado | ⬜ |
| Observabilidade | Traces, logs, métricas, consumo e latência | ⬜ |
| Avaliação | Dataset com ≥ 30 cenários e relatório | ⬜ |
| Segurança | Permissões controladas e aprovação humana | ⬜ |
| Deploy | Executando em Kubernetes | ⬜ |
| Documentação | Diagrama, ADRs e instruções de execução | ⬜ |

## Estrutura

```text
projeto-integrador/
├── apps/
│   ├── api/            # back-end Node.js que hospeda o orquestrador
│   └── web/            # interface de chat do operador
├── docs/
│   ├── architecture.md
│   ├── mcp-tools.md    # contratos das ferramentas
│   ├── threat-model.md
│   ├── test-report.md
│   └── demo.md         # roteiro + link da gravação
└── README.md
```
