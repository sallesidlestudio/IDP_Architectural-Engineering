# Estrutura proposta do repositório (v1)

> Primeira versão. Pontos marcados com **[SUPOSIÇÃO]** são decisões minhas que
> o PDI não define. Revise-os antes de criar o repositório.

## Árvore

```text
pdi-engenharia-ia-aplicada/
├── README.md                    # Vitrine: objetivo, roadmap, como navegar
├── PROGRESS.md                  # Painel: milestones, dependências, indicadores
├── ESTRUTURA.md                 # Este arquivo (pode virar docs/estrutura.md)
├── LICENSE                      # [SUPOSIÇÃO] MIT
├── .github/
│   ├── workflows/ci.yml         # lint + testes de todos os workspaces (a partir da sem. 3)
│   └── ISSUE_TEMPLATE/
│       └── entregavel.md        # uma issue por entregável/critério de aceite
├── docs/
│   ├── adr/                     # Decisões arquiteturais numeradas (todas as fases)
│   │   ├── 0000-template.md
│   │   └── 0001-estrutura-monorepo-typescript.md
│   ├── architecture/            # Diagramas (Mermaid/C4) e doc de arquitetura (M06)
│   └── reviews/                 # Revisões de consolidação a cada fase
│       └── TEMPLATE-revisao.md
├── consolidacoes/GUIA.md        # Semanas 6, 12 e 19
├── modules/                     # Um diretório por competência do PDI
│   ├── 00-nivelamento/          # Semana 0 opcional (pré-requisitos)
│   ├── _template/               # Copiar para criar um módulo novo
│   │                            # cada módulo tem GUIA.md (guia de estudo) e ACCEPTANCE.md (critérios)
│   ├── 01-fundamentos-llm/
│   ├── 02-apis-prompt-engineering/
│   ├── 03-rag-embeddings/
│   ├── 04-mcp/
│   ├── 05-agentes/
│   ├── 06-arquitetura/
│   ├── 07-avaliacao-observabilidade/
│   ├── 08-devops-aiops/
│   ├── 09-fine-tuning/
│   ├── 10-seguranca-governanca/
│   └── 11-ux-gestao/
├── packages/                    # Código reaproveitável promovido dos módulos
│   ├── llm-client/              # nasce em M02 (provider abstraction, retry, custo)
│   ├── rag/                     # nasce em M03 (ingestão, chunking, pgvector, busca)
│   ├── mcp-ops-server/          # nasce em M04 (ferramentas MCP)
│   └── agent/                   # nasce em M05 (LangGraph, estado, checkpoints)
├── evals/                       # Golden dataset e runners compartilhados (M03 → M07)
├── infra/                       # Docker, k8s/Helm, Terraform, observabilidade (M08)
└── projeto-integrador/          # AI Operations Copilot (sem. 21–24)
    ├── README.md
    ├── apps/                    # api, web
    └── docs/                    # threat model, relatório de testes, demo
```

> Nesta v1 de exemplo não estão incluídos `LICENSE`, `.github/workflows/ci.yml`,
> `.gitignore`, `package.json`/`pnpm-workspace.yaml` nem as pastas `modules/01…11`
> (cada uma nasce copiando `modules/_template/`).

## Por que assim

1. **`modules/` espelha o PDI.** Cada competência tem objetivos, referências,
   notas, código, experimentos, testes, evidências e critérios no mesmo lugar.
   Quem visita o repositório encontra a semana 7 sem procurar.
2. **`packages/` é o caminho para o projeto integrador.** O código que passar
   nos critérios de um módulo e for útil adiante é *promovido* de
   `modules/NN/src` para `packages/`. O integrador só importa de `packages/`.
   Assim o reaproveitamento pedido no PDI fica visível no histórico do Git.
3. **`evals/` e `infra/` são transversais.** O dataset de avaliação começa no
   M03 (perguntas de teste do RAG) e cresce até os 30+ cenários do M07 e do
   integrador. A infraestrutura aparece no M08 e é usada pelo integrador.
4. **`docs/adr/` é único.** ADRs são registrados a partir da semana 1, não só
   no M06, para que a capacidade de "tomar decisões técnicas justificadas"
   tenha evidência contínua.
5. **`PROGRESS.md` é a fonte da verdade do status.** O status de cada módulo
   também aparece no `README.md` do módulo, mas o painel consolidado fica num
   só arquivo para não divergir.

## Convenções

| Item | Convenção |
| --- | --- |
| Nome de módulo | `NN-slug-curto` (número da competência no PDI) |
| Branches | `mNN/descricao` (ex.: `m03/chunking-por-titulo`) |
| Commits | Conventional Commits com escopo do módulo: `feat(m03): busca híbrida` |
| Tags | `m03-concluido` ao fechar um módulo; `v1.0.0` na entrega do integrador |
| Experimentos | `experiments/EXP-NN-slug.md` com hipótese, setup, resultado e conclusão |
| Evidências | `evidence/` com prints, logs, saídas de teste ou links para gravações |
| Segredos | Nunca no repo. `.env.example` em cada pacote; `.env` no `.gitignore` |

## Suposições a validar

- **[SUPOSIÇÃO] Monorepo único** em vez de um repositório por módulo. Motivo:
  um só lugar para portfólio, histórico contínuo e reaproveitamento simples.
  Ver ADR-0001.
- **[SUPOSIÇÃO] TypeScript + Node.js com pnpm workspaces**, seguindo a stack
  da seção 5 do PDI. O M09 (Fine-Tuning) é exceção: Hugging Face/PEFT é
  ecossistema Python, então `modules/09-fine-tuning/` terá `pyproject.toml`
  próprio e não entra nos workspaces.
- **Consolidações (confirmado no PDI v2):** semanas 6, 12 e 19, com revisões em `docs/reviews/R1–R3.md`, e retrospectiva final na semana 24 (`R4.md`).
- **Níveis de domínio N1–N4 (confirmado no PDI v2).**
- **[SUPOSIÇÃO] Licença MIT** e repositório público desde o primeiro commit.
- **[SUPOSIÇÃO]** Os módulos 01 e 11 têm mais documentação do que código; as
  pastas `src/` e `tests/` podem ficar vazias neles.
