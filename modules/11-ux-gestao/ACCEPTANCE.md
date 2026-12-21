# M11 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## UX/UI e gestão de projetos com IA (kickoff do integrador)

**Semana:** 21 (segunda metade) · **Horas:** 3,5 (0,5 estudo · 2,5 prática · 0,5 documentação) · Escopo enxuto: a implementação da tela vai para o backlog da S22

**Problema real:** transformar os módulos em um produto usável, com uma interface que mostre fontes, passos e incertezas do agente, e com um backlog realista que caiba nas 3 semanas restantes.

**Materiais:** os da v1 (Figma Learn). Complemento sugerido: as *People + AI Guidebook* do Google (PAIR), sobre padrões de UX para sistemas com IA.

### Do setup ao uso produtivo

- **E0 Preparação:** Conta gratuita no Figma, ou protótipo direto em HTML. Playwright instalado para os testes E2E da S22.
- **Teste de bypass:** Se você já trabalha com produto e requisitos, pule a parte de user stories e foque nos padrões de UX para IA.
- **E4 Uso produtivo (checklist):** Critérios de aceite escritos de forma que cada um vire um teste E2E.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: padrões de UX para IA (streaming, exibição de fontes, comunicação de incerteza, aprovação de ações, coleta de feedback); como escrever um critério de aceite testável (formato Dado/Quando/Então). |
| **N2** | Com apoio de IA, gerar a spec técnica, as user stories e um protótipo navegável ou funcional da interface (chat + painel da investigação com fontes, passos do agente e botão de aprovação) **[S10]**. |
| **N3** | **Desafio de adaptação:** revisar criticamente o material gerado pela IA e registrar ≥5 correções feitas (requisito ambíguo, critério não testável, story grande demais etc.). Escrever os critérios de aceite da tela de aprovação HITL de forma que cada um vire um teste E2E (a implementação entra na S22). |
| **N4** | Backlog das S22–24 priorizado (MoSCoW ou RICE), com corte de escopo explícito para caber em 21 h e justificativa do que ficou de fora. |

### Evidência verificável

- `docs/produto/spec.md`, `docs/produto/backlog.md` e `docs/produto/revisao-da-ia.md` (as 5 correções).
- Critérios de aceite da tela de aprovação prontos para virar testes E2E na S22.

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
- [ ] Tag `m11-concluido` criada
