# M06 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## Arquitetura de sistemas inteligentes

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
- [ ] Tag `m06-concluido` criada
