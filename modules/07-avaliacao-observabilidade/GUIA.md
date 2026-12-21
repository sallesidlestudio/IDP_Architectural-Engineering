# Guia de estudo — M07 Avaliação e observabilidade

> **PDI Engenharia de IA Aplicada · Semana 15 · 7 h (+ ~9 h já feitas nos M02–M05) · N4 obrigatório** · Versão 0.1, 21/12/2026.
> Você já tem golden sets desde o M02. Esta semana unifica tudo, instrumenta o sistema e transforma a avaliação em gate de qualidade na CI. Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

| Sessão | Conteúdo | Etapa | Tempo |
|---|---|---|---|
| 1 | Pré-teste, SDK OpenTelemetry e backend de traces | E0 | 1 h |
| 2 | Conceitos: telemetria de LLM, avaliação offline e online, LLM-juiz | E1 | 1,5 h |
| 3 | Instrumentação e dashboard | E2 (N2) | 1,5 h |
| 4 | Desafio: suíte unificada em CI, regressão proposital, diagnóstico por trace | E3 (N3) | 2 h |
| 5 | Gates de qualidade, ADR, uso produtivo e pós-teste | E4 (N4) | 1 h |

**Teste de bypass:** se você já instrumentou uma aplicação com OpenTelemetry, pule a sessão 1 e foque nos atributos de GenAI e nos gates.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

1. Qual a diferença entre logs, métricas e traces?
2. O que é um span e o que um span de chamada a LLM deve registrar?
3. Qual a diferença entre avaliação offline e online?
4. Cite três vieses conhecidos de um LLM usado como juiz.
5. Como saber se uma queda de 3 pontos numa métrica é regressão ou ruído?
6. Qual a diferença entre teste de regressão e experimento A/B?
7. O que é análise de erros e por que ela vem antes de escolher métricas?
8. Que cuidados de privacidade os traces de uma aplicação com LLM exigem?

------------------------------------------------------------------------

## 2. Sessão 1 — Setup (E0)

| # | Passo | Armadilha |
|---|---|---|
| 1 | Instalar o SDK do OpenTelemetry para Node e a auto-instrumentação de HTTP e Postgres. | Inicializar o SDK depois de importar os módulos que ele precisa instrumentar. |
| 2 | Subir um backend de traces pelo compose. Escolha **um**: Jaeger (só traces, simples) ou a pilha Grafana (Tempo + Prometheus + Grafana), que você vai reusar no M08. | Usar duas plataformas ao mesmo tempo. Uma basta. |
| 3 | Subir um OpenTelemetry Collector entre a aplicação e o backend. | Exportar direto para o backend: o Collector facilita trocar de destino e filtrar dados. |
| 4 | Ver o primeiro trace de uma requisição HTTP no backend. | — |

**Para aprofundar:** OpenTelemetry — JavaScript getting started (https://opentelemetry.io/docs/languages/js/getting-started/).

------------------------------------------------------------------------

## 3. Sessão 2 — Conceitos (E1)

### 3.1 Telemetria

- **Logs:** eventos discretos com contexto ("chamada ao provedor falhou com 429").
- **Métricas:** números agregados no tempo (latência p95, custo por hora, taxa de erro). Baratas de guardar, boas para alertas.
- **Traces:** o caminho de **uma** requisição pelos componentes, como uma árvore de **spans** (cada span é uma operação com início, fim e atributos). Essenciais para agentes, em que uma pergunta vira dezenas de operações.

Um span de chamada a LLM deve registrar: provedor, modelo solicitado e modelo que respondeu, tokens de entrada e saída, custo, latência, motivo de parada e erro. Spans de busca (RAG) registram top-k e ids dos chunks; spans de ferramenta registram nome, duração e resultado. As **semantic conventions de GenAI** do OpenTelemetry padronizam esses nomes de atributos: use-as, para que qualquer backend entenda os seus traces.

**Para aprofundar:** OpenTelemetry — GenAI semantic conventions (https://github.com/open-telemetry/semantic-conventions-genai).

### 3.2 Avaliação

- **Offline:** antes do deploy, contra um conjunto fixo (os seus golden sets). Pega regressões.
- **Online:** em produção, sobre tráfego real (amostras julgadas, feedback do usuário, métricas de negócio). Pega o que o conjunto fixo não cobre.
- **Análise de erros primeiro:** leia dezenas de saídas reais, anote os tipos de falha e só então escolha métricas que capturem essas falhas. Métricas genéricas escolhidas antes de olhar os dados costumam medir a coisa errada.
- **LLM-juiz:** útil e escalável, mas com vieses: preferência por respostas longas, pela primeira opção apresentada (posição) e pelo próprio estilo. Mitigue com critérios explícitos, saída estruturada com justificativa, comparação de posições invertidas e **calibração** contra rótulos humanos (já feita no M03).
- **Ruído:** LLMs variam entre execuções. Rode a suíte várias vezes sem mudar nada para conhecer a oscilação normal; só trate como regressão uma queda maior que essa oscilação.
- **Regressão vs A/B:** regressão compara a versão nova com a atual no mesmo conjunto fixo; A/B divide tráfego real entre versões e compara resultados de uso.

**Para aprofundar:** Hamel Husain — Your AI Product Needs Evals (https://hamel.dev/blog/posts/evals/) e OpenAI — Evaluation best practices (https://developers.openai.com/api/docs/guides/evaluation-best-practices).

**Checagem:** por que uma suíte com 100% de aprovação pode ser um mau sinal?

------------------------------------------------------------------------

## 4. Sessão 3 — Instrumentação e dashboard (E2, N2)

1. Spans manuais no `llm-client`, no `rag` e no client MCP, com os atributos GenAI.
2. Métricas derivadas: latência p50/p95 por operação, tokens e custo por modelo, taxa de erro, taxa de JSON inválido, aberturas do circuit breaker.
3. Dashboard (Grafana ou o do backend escolhido) com esses painéis.
4. **Privacidade:** não registre o texto completo de prompts e respostas por padrão. Se registrar para depuração, redija dados sensíveis e documente a retenção.

**Checkpoint N2:** uma investigação do agente aparece como um trace completo, e o dashboard mostra os números de uma rodada de 20 requisições.

------------------------------------------------------------------------

## 5. Sessão 4 — Desafio de adaptação (E3, N3)

1. **Suíte unificada:** junte os conjuntos de `evals/datasets/` (classificação, RAG, seleção de tools, cenários de agente) em uma suíte com **≥ 30 cenários** e um runner único, com relatório consolidado.
2. **Gate na CI:** um job no GitHub Actions roda a suíte (com o modelo real, num subconjunto, ou com amostragem para controlar custo) e **falha** se uma métrica cair além da tolerância.
3. **Regressão proposital:** em uma branch, reduza o top-k do RAG ou remova os exemplos do few-shot. Mostre a CI bloqueando. Depois corrija.
4. **Diagnóstico por trace:** pegue uma resposta ruim real e, só olhando o trace, escreva em `evidence/diagnostico-trace.md` se a causa foi recuperação, prompt, ferramenta ou modelo.

**Decisões a registrar:** como controlar o custo da suíte na CI? Quais cenários rodam a cada push e quais rodam só à noite?

------------------------------------------------------------------------

## 6. Sessão 5 — Gates, decisão e uso produtivo (E4, N4)

1. Rode a suíte **3 vezes** sem mudanças e registre a oscilação de cada métrica.
2. Defina, em ADR, quais métricas **bloqueiam** merge e com que tolerância (baseada na oscilação medida), e quais só são **monitoradas**.

### 6.1 Checklist de uso produtivo

- [ ] Amostragem de traces configurada (nem tudo precisa ser guardado).
- [ ] Dados sensíveis redigidos em traces e logs; retenção documentada.
- [ ] Alertas para custo diário e taxa de erro.
- [ ] Suíte bloqueando merge na CI, com custo por execução conhecido.
- [ ] Relatórios de avaliação versionados por data e configuração.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 7. Ligação com o projeto integrador

A instrumentação e a suíte acompanham o copiloto até o fim: na Consolidação 3, rodam contra o cluster; no M10, recebem o red team; na semana 23, a suíte final passa de 40 cenários.

------------------------------------------------------------------------

## 8. Perguntas prontas para a IA tutora

- "Este é o prompt do meu juiz. Que viés ele tem? Não reescreva, só aponte."
- "Estes são os atributos dos meus spans. O que falta para eu diagnosticar uma resposta ruim só pelo trace?"
- "Me ajude a raciocinar: com estas 3 rodadas, qual tolerância faz sentido? Me faça perguntas em vez de dar o número."

------------------------------------------------------------------------

## 9. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. Logs: eventos discretos com contexto. Métricas: números agregados no tempo. Traces: o caminho de uma requisição pelos componentes, como árvore de spans.
2. Um span é uma operação com início, fim e atributos dentro de um trace. Para LLM: provedor, modelo, tokens de entrada e saída, custo, latência, motivo de parada e erro.
3. Offline: antes do deploy, contra conjunto fixo. Online: em produção, sobre tráfego real.
4. Quaisquer três: preferência por respostas longas, viés de posição, autopreferência, inconsistência entre execuções, sensibilidade à redação dos critérios.
5. Medindo a oscilação da métrica em várias execuções sem mudanças e tratando como regressão só quedas maiores que essa oscilação.
6. Regressão: versão nova vs atual no mesmo conjunto fixo, antes do deploy. A/B: tráfego real dividido entre versões, comparando resultados de uso.
7. Ler e classificar saídas reais para descobrir os tipos de falha; vem antes porque as métricas devem medir as falhas que realmente acontecem.
8. Não registrar prompts e respostas completos por padrão, redigir dados sensíveis, definir retenção e controlar acesso ao backend.

</details>
