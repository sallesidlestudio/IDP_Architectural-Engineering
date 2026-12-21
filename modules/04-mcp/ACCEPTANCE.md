# M04 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## MCP (Model Context Protocol)

**Semanas:** 7–8 (ampliado de 1 para 2) · **Horas:** 14 (3 estudo · 8 prática · 3 testes e documentação) · **Prioridade:** alta · **N4 obrigatório**

**Problema real:** expor capacidades internas (busca na base de conhecimento, status de serviços, incidentes recentes) de forma padronizada, para que qualquer host compatível as use com segurança e permissões controladas.

**Materiais:** os da v1 (documentação oficial do MCP e TypeScript SDK). Complementos: as seções de **Transports**, **Authorization** e **Security Best Practices** da especificação vigente, e o **MCP Inspector**. Confira a versão da especificação no início da semana 7 e use somente exemplos dessa versão.

### Do setup ao uso produtivo

- **E0 Preparação:** SDK oficial do MCP para TypeScript. MCP Inspector rodando via `npx`. Um host compatível instalado e configurado com o seu server (entender o arquivo de configuração do host). Conferir a versão da especificação vigente antes de começar.
- **Teste de bypass:** Se você já publicou um MCP server local, faça o teste N1 e vá direto à semana 8 (remoto, autorização e client próprio).
- **E4 Uso produtivo (checklist):** Server remoto com autenticação; autorização por tool; log de cada chamada com identidade e duração; timeouts; testes de contrato; contratos documentados em `TOOLS.md`.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: papéis de host, client e server; ciclo de vida da conexão (inicialização e negociação de capabilities); diferença entre tools, resources e prompts e **quem controla cada um** (modelo, aplicação, usuário); transportes stdio vs Streamable HTTP e quando usar cada um; como funciona a autorização de servidores remotos; 3 riscos específicos (ex.: *tool poisoning*, *confused deputy*, permissões excessivas). |
| **N2** (S7) | MCP server em TypeScript com o SDK oficial, via stdio, expondo 3 tools (`search_runbooks`, que usa o RAG do C03; `get_service_status`, que consulta uma API mock própria; `list_recent_incidents`) e 1 resource (runbook por URI). Entradas validadas por schema. Funcionando no MCP Inspector e em pelo menos um host. |
| **N3** (S8) | **Desafio de adaptação:** ver abaixo. |
| **N4** (S8) | Comparar 2 desenhos de tools (3 tools específicas vs 1 tool genérica com parâmetro `acao`) em 15 prompts: % de escolha correta da tool e dos argumentos pelo LLM. ADR-004 com a decisão de granularidade e com o critério de quando usar MCP vs function calling direto vs API REST. |

### Desafio de adaptação (N3)

1. Migrar o server para **Streamable HTTP**, como serviço remoto, com autenticação conforme a especificação vigente.
2. **Autorização por tool:** o perfil `leitor` só acessa consultas; o perfil `operador` acessa também uma tool `restart_service` (mock). Testes provam que o leitor recebe erro.
3. Escrever um **MCP client próprio** em TypeScript (não apenas usar um host pronto) que lista as tools, valida argumentos e trata erros.
4. Erros das tools retornam mensagens que permitem ao modelo se recuperar (ex.: "serviço não encontrado; serviços válidos: …"), e isso é coberto por teste.

### Evidência verificável

- `pnpm run test:mcp` com testes de integração do server (incluindo autorização negada).
- `TOOLS.md` com o contrato de cada tool (entrada, saída, erros, permissão).
- `evidence/tool-selection.md` gerado pelo script de comparação, e `docs/adr/ADR-004-desenho-de-tools.md`.
- Gravação curta (≤2 min) do client próprio chamando o server remoto.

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
- [ ] Tag `m04-concluido` criada
