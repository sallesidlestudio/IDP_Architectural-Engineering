# ADR-0001 · Usar um monorepo TypeScript com pnpm workspaces

| Campo | Valor |
| --- | --- |
| Status | proposto |
| Data | AAAA-MM-DD |
| Módulo | transversal |
| Relacionados | — |

## Contexto

O PDI tem 11 módulos e um projeto integrador que deve reaproveitar os
entregáveis intermediários. O repositório é público e funciona como
portfólio. A stack sugerida no PDI é TypeScript/Node.js, com exceção do
Fine-Tuning, que depende do ecossistema Python (Hugging Face/PEFT).

## Opções consideradas

| Opção | Prós | Contras |
| --- | --- | --- |
| A · Monorepo com pnpm workspaces | Um link de portfólio; histórico contínuo; pacotes importados localmente pelo integrador; CI único | Repositório cresce; precisa de disciplina de pastas |
| B · Um repositório por módulo | Isolamento total; cada repo é pequeno | Reaproveitamento exige publicar pacotes; evolução fica espalhada; mais difícil de demonstrar |
| C · Monorepo sem workspaces (pastas soltas) | Simples no início | Dependências duplicadas; integrador copia código em vez de importar |

## Decisão

Usar **A**: monorepo com pnpm workspaces (`modules/*`, `packages/*`,
`projeto-integrador/apps/*`). `modules/09-fine-tuning` fica fora dos
workspaces, com `pyproject.toml` próprio.

## Consequências

- **Positivas:** promoção de código de `modules/` para `packages/` fica
  explícita no Git; o integrador depende de `@pdi/rag`, `@pdi/agent` etc.
- **Negativas:** CI precisa filtrar por workspace alterado para não ficar lento;
  há duas toolchains (Node e Python).
- **Revisar se:** o tempo de CI passar de 10 minutos ou se algum módulo
  precisar de outra linguagem além do M09.

## Validação

Na revisão R2 (semana 8), confirmar que `packages/llm-client` é usado por
pelo menos dois workspaces sem cópia de código.
