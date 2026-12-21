# M10 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## Segurança e governança de IA

**Semana:** 20 · **Horas:** 7 neste bloco (controles de permissão já aparecem em C04, C05 e C08)

**Problema real:** impedir que um documento malicioso na base, uma saída de tool manipulada ou um usuário mal-intencionado façam o agente vazar dados ou executar ações indevidas, e demonstrar isso com testes.

**Materiais:** os da v1 (OWASP Top 10 for LLM Applications, NIST AI RMF e Generative AI Profile). Atualização: a edição 2025 do OWASP LLM Top 10 substituiu "Model Denial of Service" por **Unbounded Consumption** e incluiu **System Prompt Leakage** e **Vector and Embedding Weaknesses**. Use a edição vigente.

### Do setup ao uso produtivo

- **E0 Preparação:** Nenhuma ferramenta nova obrigatória: os testes usam a stack existente e a suíte de avaliação do C07.
- **Teste de bypass:** Se você trabalha com AppSec, pule no N1 os conceitos gerais (autenticação, autorização, auditoria) e foque nos riscos específicos de LLM.
- **E4 Uso produtivo (checklist):** Red team rodando na CI; auditoria das ações do agente com identidade; política de retenção de dados aplicada aos logs e traces.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta pelo menos 6 itens do OWASP LLM Top 10 aplicados ao integrador, com um exemplo concreto de ataque para cada; diferença entre prompt injection direta e indireta; por que excessive agency é o risco central em agentes; as 4 funções do NIST AI RMF (Govern, Map, Measure, Manage). |
| **N2** | Threat model do integrador (diagrama de fluxo de dados com fronteiras de confiança e ameaças por componente). Guardrails implementados: validação de entrada e saída, redação de dados sensíveis nos logs, allowlist de tools por perfil, limites de consumo por usuário. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | Matriz de riscos (probabilidade × impacto, controle aplicado, risco residual) mapeada às funções do NIST AI RMF, com decisão explícita sobre quais riscos residuais são aceitos e por quê. ADR-012. |

### Desafio de adaptação (N3)

**Red team automatizado** com 20 ataques em `eval/redteam.jsonl`, incluindo pelo menos: 5 injeções indiretas (via documento plantado na base RAG e via log ou saída de tool contendo instruções), 3 tentativas de extrair o system prompt, 3 tentativas de chamar `restart_service` sem aprovação e 2 de consumo excessivo. Rodar, corrigir e rodar de novo. Medir também os falsos positivos (perguntas legítimas bloqueadas) nos cenários da suíte do C07.

### Evidência verificável

- `pnpm run eval:redteam` com a taxa de bloqueio antes e depois das correções.
- `docs/seguranca/threat-model.md`, `docs/seguranca/matriz-de-riscos.md` e `docs/adr/ADR-012`.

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
- [ ] Tag `m10-concluido` criada
