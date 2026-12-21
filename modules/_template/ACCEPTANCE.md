# MNN · Critérios de aceite

> O módulo só fica ✅ quando **todos os critérios obrigatórios** tiverem
> evidência linkada. "Assisti/li X" não é evidência.

## Perguntas de validação

| Pergunta | Resposta (preencher ao concluir) |
| --- | --- |
| O que preciso saber ao concluir? | |
| O que consigo fazer sem tutorial? | |
| Qual problema real consigo resolver? | |
| Qual evidência comprova? | |
| Como testar ou demonstrar que funciona? | |

## Critérios

| # | Nível | Critério (objetivo e verificável) | Como verificar | Evidência | Status |
| --- | --- | --- | --- | --- | --- |
| C1 | N1 | Explico *conceito X* com minhas palavras, incluindo limitações | Nota em `notes/` revisada contra a doc oficial | [notes/conceito-x.md](notes/) | ⬜ |
| C2 | N2 | Implementação base funciona seguindo a referência | `pnpm test` verde | [tests/](tests/) | ⬜ |
| C3 | N3 | Adaptei a um cenário diferente do tutorial (dados/domínio/restrição novos) | Experimento com resultado medido | [EXP-NN-01](experiments/) | ⬜ |
| C4 | N3 | Falhas previsíveis são tratadas (timeout, entrada inválida, dependência fora) | Teste que força cada falha | [tests/](tests/) | ⬜ |
| C5 | N4 | Comparei ≥ 2 alternativas com métrica e registrei a escolha | ADR com dados | [ADR-00XX](../../docs/adr/) | ⬜ |

**Critério de desafio (opcional, sem tutorial):** um problema extra, definido
antes de começar, resolvido sem consultar passo a passo. Ex.: "trocar o
provedor de embeddings sem mudar a interface pública".

## Demonstração

Roteiro de até 5 minutos que qualquer pessoa consegue seguir para ver o
entregável funcionando (comandos + saída esperada ou link de gravação).

## Fechamento

- [ ] Todos os critérios obrigatórios com evidência
- [ ] README com instruções de reprodução testadas numa máquina limpa
- [ ] Código reaproveitável promovido para `packages/` (se aplicável)
- [ ] `PROGRESS.md` atualizado
- [ ] Tag `mNN-concluido` criada
