# Guia de estudo — M11 UX/UI e gestão de projetos com IA

> **PDI Engenharia de IA Aplicada · Semana 21 (segunda metade) · 3,5 h** · Versão 0.1, 21/12/2026.
> Este módulo é o *kickoff* do projeto integrador: sai daqui a spec, o backlog das semanas 22–24 e o protótipo da interface. Aqui a IA **pode** gerar a spec e as histórias, porque usar IA nesse processo é o tema do módulo. O que você aprende é revisá-las criticamente. Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

| Sessão | Conteúdo | Etapa | Tempo |
|---|---|---|---|
| 1 | Pré-teste, setup e conceitos de UX para IA | E0 + E1 | 0,5 h |
| 2 | Spec, histórias e protótipo com apoio de IA | E2 (N2) | 1,5 h |
| 3 | Revisão crítica e critérios da tela de aprovação | E3 (N3) | 1 h |
| 4 | Priorização e corte de escopo; pós-teste | E4 (N4) | 0,5 h |

**Teste de bypass:** se você já trabalha com produto e requisitos, pule a parte de histórias da sessão 2 e foque nos padrões de UX para IA.

------------------------------------------------------------------------

## 1. Pré-teste (5 min, sem consulta)

1. Cite quatro padrões de UX específicos para interfaces com IA.
2. Como comunicar incerteza ao usuário sem gerar desconfiança total?
3. O que torna um critério de aceite testável?
4. Qual o risco de aceitar sem revisão uma spec gerada por IA?
5. Como cortar escopo quando o prazo é fixo?

------------------------------------------------------------------------

## 2. Sessão 1 — Setup e conceitos (E0 + E1)

**Setup:** conta gratuita no Figma, ou protótipo direto em HTML (mais rápido se você já domina). Playwright instalado para os testes E2E da semana 22.

**Padrões de UX para IA:**
- **Streaming e progresso:** mostrar a resposta e os passos do agente à medida que acontecem.
- **Fontes visíveis:** cada afirmação do diagnóstico ligada à evidência (trecho do runbook, métrica, log).
- **Incerteza honesta:** confiança explícita ("alta", "média", "baixa") e o que falta para confirmar; "não sei" é uma resposta válida.
- **Controle humano:** ações com efeito pedem aprovação, mostrando o que vai acontecer, o impacto e como desfazer.
- **Feedback:** o usuário marca respostas úteis ou erradas, alimentando a avaliação online (M07).
- **Expectativas:** deixar claro o que o copiloto faz e o que não faz.

**Critério de aceite testável:** formato Dado/Quando/Então, com resultado observável. "A tela é intuitiva" não é testável; "Dado um pedido de restart pendente, quando o operador clica em Rejeitar, então o agente registra a rejeição e encerra sem executar a ação" é.

**Para aprofundar:** Google PAIR — People + AI Guidebook (pair.withgoogle.com/guidebook), capítulos sobre explicabilidade e confiança, e Figma Learn — Get started (https://help.figma.com/hc/en-us/categories/360002051613-Get-started).

------------------------------------------------------------------------

## 3. Sessão 2 — Spec, histórias e protótipo (E2, N2)

Com apoio de IA (e registrando os prompts no `notes/LOG.md`):

1. **Spec técnica** do copiloto em `projeto-integrador/docs/spec.md`: objetivo, usuários, fluxos principais, requisitos não funcionais (do M06), fora de escopo.
2. **Histórias de usuário** com critérios de aceite em `projeto-integrador/docs/backlog.md`.
3. **Protótipo** navegável ou funcional da interface: chat; painel da investigação com passos do agente, evidências e confiança; e a tela de aprovação.

------------------------------------------------------------------------

## 4. Sessão 3 — Revisão crítica (E3, N3)

Sem tutorial. Revise o material gerado e registre **pelo menos 5 correções** em `projeto-integrador/docs/revisao-da-ia.md`: requisito ambíguo, critério não testável, história grande demais, premissa errada sobre a arquitetura, risco de segurança ignorado. Para cada uma: o que estava escrito, o problema e a correção.

Escreva os **critérios de aceite da tela de aprovação HITL** de forma que cada um vire um teste E2E na semana 22 (aprovar, rejeitar, editar argumentos, expirar, reinício do processo no meio).

------------------------------------------------------------------------

## 5. Sessão 4 — Priorização (E4, N4)

Priorize o backlog das semanas 22–24 com MoSCoW (*Must, Should, Could, Won't*) ou RICE. O total de *Must* precisa caber em **21 horas**, com folga para imprevistos. Registre o que ficou de fora e por quê.

**Uso produtivo (checklist):**
- [ ] Todo critério de aceite é testável e tem dono (teste E2E, unitário ou manual).
- [ ] O backlog tem estimativa em horas e corte explícito.
- [ ] A revisão da IA está documentada.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 6. Perguntas prontas para a IA tutora

- "Avalie estes critérios de aceite: quais não são testáveis como estão? Não reescreva."
- "Este protótipo comunica a incerteza do diagnóstico? Me faça perguntas como se fosse um operador em plantão."

------------------------------------------------------------------------

## 7. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. Quaisquer quatro: streaming e progresso, fontes visíveis, comunicação de incerteza, aprovação de ações com efeito, coleta de feedback, deixar claras as capacidades e limites.
2. Mostrando o nível de confiança junto com as evidências e com o que falta para confirmar, e tratando "não sei" como resposta legítima.
3. Ter condição inicial, ação e resultado observável e verificável (Dado/Quando/Então), sem termos subjetivos.
4. Requisitos ambíguos, premissas erradas e critérios não testáveis entrarem no projeto com aparência de completude.
5. Priorizando (MoSCoW, RICE), garantindo que o essencial caiba no tempo com folga e registrando explicitamente o que fica de fora.

</details>
