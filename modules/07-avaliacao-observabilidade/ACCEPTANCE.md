# M07 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## Avaliação e observabilidade

**Semana:** 15 · **Horas:** 7 neste bloco, mais cerca de 9 h já distribuídas nas trilhas de C02, C03, C04 e C05 · **N4 obrigatório**

**Problema real:** saber, antes de ir para produção, se uma mudança de prompt, modelo ou chunking piorou o sistema, e conseguir explicar com um trace por que uma resposta específica saiu errada.

**Materiais:** os da v1 (OpenTelemetry, LangSmith, Ragas, OpenAI Evaluation Best Practices). Complemento: as *semantic conventions* de GenAI do OpenTelemetry.

### Do setup ao uso produtivo

- **E0 Preparação:** SDK OpenTelemetry para Node, backend de traces subindo pelo compose (ex.: Jaeger) ou conta em LangSmith/Langfuse **[S8]**, e GitHub Actions já em uso desde o C02.
- **Teste de bypass:** Se você já instrumentou uma aplicação com OpenTelemetry, pule o E0 e foque nos atributos de GenAI e nos gates de avaliação.
- **E4 Uso produtivo (checklist):** Amostragem de traces configurada; dados sensíveis redigidos nos traces; alertas para custo e taxa de erro; suíte de avaliação bloqueando merge.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: logs vs métricas vs traces; o que um span de chamada a LLM deve carregar (modelo, tokens, custo, latência); avaliação offline vs online; vieses conhecidos do LLM-as-judge (posição, verbosidade, autopreferência); teste de regressão vs experimento A/B; o que é drift de qualidade. |
| **N2** | Instrumentação com OpenTelemetry: spans para chamada LLM, retrieval e tool, com atributos de tokens, custo e modelo, exportados para um backend **[S8]**. Dashboard com latência p50/p95, tokens, custo, taxa de erro e taxa de JSON inválido. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | Definir quais métricas **bloqueiam** o merge (gates) e quais só são monitoradas, com limites justificados pela variância medida (rodar a suíte 3 vezes sem mudanças e usar a oscilação observada para definir a tolerância). ADR-009. |

### Desafio de adaptação (N3)

1. Unificar os golden sets de C02, C03, C04 e C05 em uma **suíte única com ≥30 cenários** rodando no GitHub Actions, que falha o build quando uma métrica cai além da tolerância.
2. Introduzir **de propósito** uma regressão (ex.: reduzir o top-k ou remover os exemplos do few-shot) e mostrar a CI bloqueando.
3. Escolher uma resposta ruim real do sistema e, a partir do trace, escrever o diagnóstico da causa (recuperação, prompt, tool ou modelo).

### Evidência verificável

- Link para o run da CI falhando com a regressão proposital e passando depois da correção.
- Print ou export do dashboard, e o diagnóstico do trace em `evidence/diagnostico-trace.md`.
- `docs/adr/ADR-009-gates-de-qualidade.md`.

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
- [ ] Tag `m07-concluido` criada
