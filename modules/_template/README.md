# MNN · Nome do módulo

| Campo | Valor |
| --- | --- |
| Semanas | X–Y (início AAAA-MM-DD, fim AAAA-MM-DD) |
| Status | ⬜ não iniciado |
| Nível atingido | — (meta: N3) |
| Horas previstas / gastas | 12–16 h / 0 h |
| Depende de | MXX, MYY |
| Alimenta | `packages/...`, projeto integrador (componente ...) |

> Como usar este template: copie `modules/_template/` para
> `modules/NN-slug/`, preencha este README e o `ACCEPTANCE.md` **antes** de
> começar a estudar, e apague estas notas.

## 1. Objetivos de aprendizagem

Ao final deste módulo serei capaz de:

1. *Verbo observável + objeto + condição.* Ex.: "Implementar busca semântica
   sobre PostgreSQL/pgvector e justificar o tamanho de chunk escolhido."
2. …
3. …

## 2. Escopo

**Dentro:** tópicos do PDI que este módulo cobre.

**Fora (de propósito):** o que fica para outro módulo ou não será feito, e por quê.

## 3. Problema real que este módulo resolve

Uma ou duas frases. Ex.: "Responder perguntas sobre runbooks internos citando
o trecho de origem, em vez de depender da memória do modelo."

## 4. Plano de estudo

| Semana | Teoria (≈25%) | Vídeo/aula (≈25%) | Prática (≈40%) | Revisão (≈10%) |
| --- | --- | --- | --- | --- |
| X | | | | |
| Y | | | | |

Referências detalhadas em [REFERENCES.md](REFERENCES.md).

## 5. Entregável

Descrição do entregável concreto e verificável. Onde está o código (`src/`),
como ele evolui para `packages/` e qual parte do projeto integrador alimenta.

## 6. Como reproduzir

```bash
# pré-requisitos (versões)
# variáveis de ambiente necessárias (ver .env.example)
pnpm --filter @pdi/mNN install
pnpm --filter @pdi/mNN test
pnpm --filter @pdi/mNN start    # ou o comando que demonstra o entregável
```

Saída esperada: descreva o que deve aparecer, para que outra pessoa saiba se
funcionou.

## 7. Estrutura

```text
NN-slug/
├── README.md          # este arquivo
├── ACCEPTANCE.md      # critérios de aceite e evidências
├── REFERENCES.md      # materiais de estudo avaliados
├── notes/             # anotações e conceitos (N1)
├── src/               # implementação (N2/N3)
├── experiments/       # EXP-NN-*.md: hipótese → resultado (N3/N4)
├── tests/             # testes automatizados
└── evidence/          # prints, logs, saídas, links de demo
```

## 8. Decisões tomadas

- [ADR-00XX — título](../../docs/adr/00XX-titulo.md)

## 9. Retrospectiva (preencher ao concluir)

- O que consigo fazer agora sem tutorial:
- O que ainda é frágil:
- O que levo para o próximo módulo:
