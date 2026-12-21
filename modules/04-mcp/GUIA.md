# Guia de estudo — M04 MCP (Model Context Protocol)

> **PDI Engenharia de IA Aplicada · Semanas 7–8 · 14 h · N4 obrigatório** · Versão 0.1, 21/12/2026.
> Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

> ⚠️ **Versão:** a curadoria de 21/12/2026 registrou a especificação **2026-07-28** e o **TypeScript SDK v2** (pacotes `@modelcontextprotocol/server` e `@modelcontextprotocol/client`). A maioria dos tutoriais na internet ainda usa a v1 (`@modelcontextprotocol/sdk`). No início da semana 7, confirme a versão vigente na documentação oficial e descarte exemplos da linha antiga, ou use o guia de migração.

------------------------------------------------------------------------

## 0. Como usar este guia

**Regra da IA tutora:** o código é seu; IA para dúvidas e revisão crítica. Registre no `notes/LOG.md`.

| Sessão | Semana | Conteúdo | Etapa | Tempo |
|---|---|---|---|---|
| 1 | 7 | Pré-teste, SDK, Inspector e um host | E0 | 1,5 h |
| 2 | 7 | Conceitos: arquitetura, ciclo de vida, primitivas | E1 | 1,5 h |
| 3 | 7 | Prática guiada: server stdio com 3 tools e 1 resource | E2 (N2) | 4 h |
| 4 | 8 | Conceitos: transportes, autorização e segurança | E1 | 1,5 h |
| 5 | 8 | Desafio: server remoto, autorização por tool, client próprio | E3 (N3) | 4 h |
| 6 | 8 | Experimento de granularidade de tools, ADR e uso produtivo | E4 (N4) | 1,5 h |

**Teste de bypass:** se você já publicou um MCP server local e acertar 7 de 8 no pré-teste, vá direto à semana 8 e use as horas da semana 7 no experimento N4.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

1. Que problema o MCP resolve, comparado a integrar cada ferramenta direto no código da aplicação?
2. Qual o papel de host, client e server?
3. Qual a diferença entre tools, resources e prompts, e quem controla cada um?
4. O que acontece na inicialização de uma conexão MCP?
5. Quando usar o transporte stdio e quando usar o Streamable HTTP?
6. Como funciona a autorização em um server MCP remoto?
7. O que é *tool poisoning*?
8. Qual a diferença entre MCP e function calling?

------------------------------------------------------------------------

## 2. Sessão 1 — Setup (E0)

| # | Passo | Por que importa | Armadilha comum |
|---|---|---|---|
| 1 | Criar o pacote `@pdi/m04` e instalar o pacote **server** do SDK v2 e o Zod. | Base do server. | Copiar um exemplo que importa `@modelcontextprotocol/sdk` (v1). |
| 2 | Rodar o **MCP Inspector** via `npx` (veja o comando na documentação) e conectar a um server de exemplo oficial. | O Inspector é o "Postman" do MCP: lista e chama tools, mostra as mensagens. | Pular o Inspector e depurar só pelo host. |
| 3 | Instalar um host compatível (ex.: Claude Desktop, VS Code ou outro da lista oficial de clientes) e entender o arquivo de configuração de servers dele. | É assim que um usuário real vai usar o seu server. | Caminhos relativos no arquivo de configuração: use caminhos absolutos. |
| 4 | Criar uma **API mock** do e-commerce (`get_service_status`, `list_recent_incidents`) com dados em JSON. | O server MCP expõe uma API "corporativa"; o mock permite simular falhas. | Colocar a lógica de negócio dentro do server MCP. O server deve ser uma camada fina. |
| 5 | Confirmar que o `packages/rag` do M03 funciona como biblioteca. | A tool `search_runbooks` usa o RAG. | — |

**Checkpoint E0:** o Inspector conecta a um server de exemplo e o host está instalado.

------------------------------------------------------------------------

## 3. Sessão 2 — Conceitos: arquitetura e primitivas (E1)

### 3.1 O problema

Sem um padrão, cada aplicação de IA integra cada sistema do seu jeito: N aplicações × M sistemas = N×M integrações. O MCP define **um protocolo** para que qualquer aplicação compatível use qualquer server compatível: N + M. É parecido com o que o LSP fez para editores e linguagens.

### 3.2 Participantes

| Papel | O que é | No seu projeto |
|---|---|---|
| **Host** | A aplicação com que o usuário interage e que tem o LLM (IDE, chat, o seu agente) | O host de teste e, depois, o agente do M05 |
| **Client** | Componente dentro do host que mantém **uma** conexão com **um** server | Criado pelo host para cada server configurado |
| **Server** | Programa que expõe capacidades (dados e ações) via protocolo | O `mcp-ops-server` |

As mensagens seguem **JSON-RPC 2.0**: requisições com id, respostas e notificações sem resposta.

### 3.3 Ciclo de vida

1. **Inicialização:** o client envia a versão do protocolo e as capacidades que suporta; o server responde com as suas. Cada lado só usa o que o outro declarou. Isso é a **negociação de capabilities**.
2. **Operação:** o client lista e chama tools, lê resources, etc. O server pode enviar notificações (ex.: "a lista de tools mudou").
3. **Encerramento:** a conexão é fechada pelo transporte.

### 3.4 As primitivas do server

| Primitiva | O que é | Quem controla | Exemplo |
|---|---|---|---|
| **Tools** | Funções executáveis com schema de entrada (e opcionalmente de saída) | O **modelo** decide quando chamar (com aprovação do usuário, conforme o host) | `get_service_status(service)` |
| **Resources** | Dados identificados por URI, para leitura | A **aplicação** decide o que entra no contexto | `runbook://payments/pool-esgotado` |
| **Prompts** | Modelos de interação parametrizados | O **usuário** escolhe (ex.: um comando no menu) | "Investigar incidente no serviço {X}" |

Também existem primitivas do lado do client que o server pode pedir (ex.: pedir ao host uma geração do LLM ou pedir uma informação ao usuário). Consulte a seção de conceitos da especificação vigente para a lista atual; neste módulo, o foco são as primitivas do server.

**Para aprofundar:** MCP — Architecture (https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture). Leia inteira.

### 3.5 MCP vs function calling

Function calling (M02) é o mecanismo pelo qual o **modelo** pede uma função. MCP é o protocolo pelo qual o **host descobre e executa** funções que vivem em outro processo. Na prática, o host lê as tools do server MCP e as apresenta ao modelo como ferramentas de function calling. Eles se complementam.

**Checagem:** por que um runbook faz mais sentido como resource e a consulta de status como tool?

------------------------------------------------------------------------

## 4. Sessão 3 — Prática guiada: server stdio (E2, N2)

Em `modules/04-mcp/src/`, seguindo a página "Build a server" e a documentação do SDK v2:

1. Server via **stdio** com nome e versão.
2. Três tools com schema Zod de entrada e descrições cuidadosas (a descrição é um prompt):
   - `search_runbooks(query, top_k?)` → usa o `packages/rag`; retorna trechos com citação.
   - `get_service_status(service)` → consulta a API mock; `service` é um enum.
   - `list_recent_incidents(service?, since?)` → lista incidentes do mock.
3. Um resource: runbook por URI (`runbook://{slug}`), com listagem.
4. Erros de execução retornados **como resultado de erro da tool** (com mensagem útil), e não como exceção que derruba a conexão.
5. Logs em **stderr**: no stdio, o stdout é o canal do protocolo, e qualquer `console.log` nele corrompe as mensagens.

Teste no Inspector (as 3 tools e o resource) e depois no host, pedindo algo como "o payments está com problema? o que o runbook recomenda?".

**Checkpoint N2:** o host usa as 3 tools corretamente numa conversa, e há prints ou export do Inspector em `evidence/`.

------------------------------------------------------------------------

## 5. Sessão 4 — Conceitos: transportes, autorização e segurança (E1)

### 5.1 Transportes

| Transporte | Como | Quando |
|---|---|---|
| **stdio** | O host inicia o server como processo filho e troca mensagens pela entrada e saída padrão | Server local, um usuário, sem rede. Credenciais vêm do ambiente local. |
| **Streamable HTTP** | O server é um serviço HTTP independente; o client envia requisições via POST e pode receber respostas em stream | Server remoto, vários usuários, implantado (o caso do integrador) |

O transporte antigo baseado só em SSE foi substituído pelo Streamable HTTP. Se um tutorial usar "SSE transport", ele é da linha antiga.

### 5.2 Autorização em servers remotos

Para transporte HTTP, a especificação define autorização baseada em **OAuth**: o server MCP atua como *resource server*, valida tokens de acesso emitidos por um servidor de autorização e anuncia onde obtê-los. Pontos a entender na especificação vigente:

- como o client descobre o servidor de autorização;
- por que o server precisa validar que o token foi emitido **para ele** (audiência), e não para outro serviço;
- por que o server não deve repassar o token do usuário para APIs a jusante.

Para o laboratório, você pode começar com um token estático por perfil e documentar a diferença para o fluxo completo da especificação. O importante é que **cada chamada tenha uma identidade** e que a autorização seja verificada **por tool**.

### 5.3 Riscos específicos

| Risco | O que é | Mitigação |
|---|---|---|
| **Tool poisoning** | Descrição ou resultado de uma tool contém instruções escondidas que manipulam o modelo | Revisar servers de terceiros; tratar resultados de tools como dados não confiáveis |
| **Confused deputy** | O server usa as próprias permissões amplas para agir em nome de um usuário que não as tem | Autorizar com a identidade do usuário, não do server |
| **Repasse de token** | O server aceita um token e o repassa a outra API | Validar audiência; obter credenciais próprias para a jusante |
| **Permissão excessiva** | Tools que podem mais do que o necessário (ex.: SQL livre) | Tools específicas, somente leitura por padrão, escopos mínimos |
| **Execução local** | Server stdio de terceiros roda com as suas permissões | Instalar só de fontes confiáveis, revisar o comando |

**Para aprofundar:** MCP — Security best practices (https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) e as seções Transports e Authorization da especificação.

**Checagem:** um colega propõe uma tool `run_sql(query)` "para dar flexibilidade ao agente". Liste três problemas.

------------------------------------------------------------------------

## 6. Sessão 5 — Desafio de adaptação (E3, N3)

Sem tutorial, consultando só a especificação e a referência do SDK:

1. **Server remoto:** o mesmo server, agora via Streamable HTTP, rodando como serviço.
2. **Autenticação e autorização por tool:** perfis `leitor` (consultas) e `operador` (consultas + `restart_service`, que é um mock que só registra a ação). O leitor que chama `restart_service` recebe erro de autorização, e isso tem teste.
3. **Client próprio** em TypeScript, com o pacote client do SDK v2: conecta, lista tools, valida argumentos antes de chamar e trata erros. É ele que o agente do M05 vai usar.
4. **Erros que ajudam o modelo a se recuperar:** "serviço `pagamentos` não existe; serviços válidos: checkout, catalog, payments, postgres". Com teste.
5. **Testes de integração** automatizados do server, usando o client próprio.

**Decisões a registrar:** como o server sabe a identidade em cada chamada? Onde fica a matriz de permissões? Como versionar uma tool cujo schema mudou?

------------------------------------------------------------------------

## 7. Sessão 6 — Decisão e uso produtivo (E4, N4)

### 7.1 Experimento de granularidade

Compare dois desenhos com um LLM chamando as tools via o seu client:

- **A:** 3 tools específicas (o desenho atual).
- **B:** 1 tool genérica `ops(acao, parametros)`.

Monte 15 prompts em `evals/datasets/mcp-tool-selection.jsonl` com a tool e os argumentos esperados. Meça % de tool correta, % de argumentos corretos e tokens (definições maiores custam contexto). Registre o ADR com a decisão e com o critério de **quando expor algo via MCP, via function calling direto ou via API REST** comum.

### 7.2 Checklist de uso produtivo

- [ ] Server remoto com autenticação; cada chamada registra identidade, tool, argumentos (sem dados sensíveis), duração e resultado.
- [ ] Autorização por tool, com teste de acesso negado.
- [ ] Timeout em toda chamada à API a jusante.
- [ ] Contratos documentados em `TOOLS.md` (entrada, saída, erros, permissão, efeitos colaterais).
- [ ] Testes de integração na CI.
- [ ] README com como rodar local (stdio) e remoto (HTTP).

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 8. Ligação com o projeto integrador

O server vira `packages/mcp-ops-server`. No M05, o agente usa as tools pelo client próprio; no M08, ganha tools de cluster e métricas; no M10, é alvo do red team. O `restart_service` com autorização é a base do *human-in-the-loop*.

------------------------------------------------------------------------

## 9. Perguntas prontas para a IA tutora

- "Explique a negociação de capabilities do MCP com um exemplo de mensagens, e me pergunte o que aconteceria se o client não declarasse uma capacidade."
- "Estas são as descrições das minhas tools. Onde um modelo poderia se confundir na escolha? Não reescreva."
- "Revise meu tratamento de autorização (código meu). Que caminho permite um leitor executar uma ação de operador?"
- "Quais as diferenças entre o fluxo de autorização da especificação e o meu token estático? O que eu perderia em produção?"

------------------------------------------------------------------------

## 10. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. Padroniza a integração entre aplicações de IA e sistemas externos: em vez de N×M integrações específicas, cada aplicação e cada sistema implementa o protocolo uma vez.
2. Host: aplicação com o LLM e a interface. Client: conexão do host com um server. Server: expõe dados e ações pelo protocolo.
3. Tools: funções que o modelo decide chamar. Resources: dados por URI que a aplicação decide incluir no contexto. Prompts: modelos de interação que o usuário escolhe.
4. Client e server trocam a versão do protocolo e as capacidades suportadas; cada lado só usa o que o outro declarou. Depois o client sinaliza que a inicialização terminou.
5. stdio: server local, iniciado pelo host como processo, um usuário. Streamable HTTP: server remoto e independente, vários usuários, implantado.
6. Baseada em OAuth: o server é um resource server que valida tokens emitidos por um servidor de autorização (incluindo a audiência) e anuncia onde obtê-los; não repassa tokens a jusante.
7. Instruções maliciosas escondidas em descrições ou resultados de tools, que manipulam o comportamento do modelo.
8. Function calling é o mecanismo do modelo para pedir uma função; MCP é o protocolo para descobrir e executar funções em outro processo. O host traduz as tools MCP em ferramentas de function calling.

</details>
