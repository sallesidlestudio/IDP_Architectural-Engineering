# Guia de estudo — C01 Fundamentos de IA e LLMs

> **PDI Engenharia de IA Aplicada · Semana 1 · 7 h**
> Versão 0.1, 21/12/2026.
> Este guia conduz o estudo: explica os conceitos na ordem certa e, em cada etapa, indica a fonte oficial ou o vídeo que aprofunda o assunto. Os links vêm da curadoria validada em 21/12/2026 ([docs/referencias.md](../../docs/referencias.md)).

------------------------------------------------------------------------

## 0. Como usar este guia

**Ordem:** siga as sessões na sequência. Cada uma termina com um *checkpoint*: só avance depois de conseguir responder a ele.

**Onde registrar:**

| O quê | Onde |
|---|---|
| Respostas do pré-teste e do pós-teste | `modules/01-fundamentos-llm/notes/autoavaliacao.md` |
| Diário (o que fez, o que travou, perguntas feitas à IA) | `modules/01-fundamentos-llm/notes/LOG.md` |
| Código dos experimentos | `modules/01-fundamentos-llm/src/` e `experiments/` |
| Resultados | `modules/01-fundamentos-llm/evidence/` |
| Decisão de modelo | `docs/adr/` (próximo número livre) |

**Regra da IA tutora (combinada no PDI):** todo o código é seu. Você pode usar IA para tirar dúvidas conceituais, para criticar um código que já escreveu (peça a crítica, não a versão corrigida) e para explicar um erro depois de tentar entender sozinho por 15 minutos. Não pode usar autocompletar nem pedir a implementação de nada. A seção 9 traz perguntas prontas para usar com a IA.

**Mapa do módulo:**

| Sessão | Conteúdo | Etapa | Tempo |
|---|---|---|---|
| 1 | Pré-teste e preparação do ambiente | E0 | 1 h |
| 2 | Conceitos: do texto aos números, e como o modelo gera | E1 | 1,5 h |
| 3 | Conceitos: treinamento, contexto, limitações e tipos de modelo | E1 | 1 h |
| 4 | Prática guiada: tokens e temperatura | E2 (N2) | 1,5 h |
| 5 | Desafio: agulha no palheiro em português | E3 (N3) | 1,5 h |
| 6 | Decisão de modelo, uso produtivo e pós-teste | E4 (N4) | 0,5 h |

**Teste de bypass:** se você já chama uma API de LLM por script, pule a seção 2 (setup). Se acertar 7 ou mais das 8 perguntas do pré-teste, leia a seção 3 só nos pontos em que errou e vá direto para a sessão 4. As horas economizadas vão para o desafio N3. Registre o que pulou no `PROGRESS.md`.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

Responda antes de estudar, por escrito, mesmo que seja "não sei". O gabarito está no fim do guia (seção 10), escondido para você não ver antes da hora. Você vai responder de novo no fim do módulo.

1. Qual a diferença entre IA, Machine Learning, Deep Learning e LLM?
2. O que é um token? Por que um texto em português costuma gastar mais tokens que o mesmo texto em inglês?
3. Em uma frase: o que o mecanismo de *attention* faz?
4. O que é a janela de contexto e o que acontece quando ela estoura?
5. Qual a diferença entre pré-treino, fine-tuning e alinhamento?
6. O que temperature e top-p alteram na resposta?
7. Cite três causas de alucinação.
8. Por que tokens de saída costumam custar mais que tokens de entrada?

------------------------------------------------------------------------

## 2. Sessão 1 — Preparação do ambiente (E0)

O objetivo é terminar a sessão com um script que chama um LLM e com você entendendo cada arquivo e cada campo envolvido.

### 2.1 Checklist

| # | Passo | Por que importa | Armadilha comum |
|---|---|---|---|
| 1 | Instalar o Node.js na versão LTS atual (confira em nodejs.org) e verificar com `node -v`. | É o runtime da stack do PDI. | Usar uma versão "Current" em vez da LTS; algumas bibliotecas ainda não suportam. |
| 2 | Criar a pasta do módulo, rodar `pnpm init` (o pacote é `@pdi/m01`) e instalar `typescript` e `tsx` como dependências de desenvolvimento. | O `tsx` roda arquivos `.ts` sem um passo de build, ideal para experimentos. | Instalar globalmente; prefira por projeto, para o experimento ser reproduzível. |
| 3 | Criar conta no provedor escolhido (OpenAI, Google Gemini ou Anthropic) e **configurar um limite de gasto** no painel. | Um loop com erro pode gerar custo inesperado. | Deixar para depois. Faça antes de gerar a chave. |
| 4 | Gerar uma chave de API e salvar em um arquivo `.env`. | A chave identifica você e é cobrada na sua conta. | Commitar a chave. Crie o `.gitignore` com `.env` **antes** do primeiro commit. Se vazar, revogue a chave no painel na hora. |
| 5 | Criar um `.env.example` com o nome das variáveis, sem os valores. | Outra pessoa (ou você no futuro) sabe o que configurar. | — |
| 6 | Seguir o *quickstart* oficial do provedor e fazer uma chamada pelo playground do painel. | Você vê a resposta sem depender de código. | — |
| 7 | Escrever o seu primeiro script (`src/hello.ts`) que faz a mesma chamada, consultando a referência da API. | É a base de todos os experimentos da semana. | Copiar o exemplo inteiro sem ler. Leia cada parâmetro na referência. |
| 8 | **Opcional:** instalar o Ollama e rodar um modelo aberto pequeno localmente. | Permite comparar proprietário vs aberto na sessão 6, sem custo por token. | Baixar um modelo grande demais para a sua RAM. Comece pelos menores. |

### 2.2 Entenda a resposta

Imprima a resposta **inteira** da API (não só o texto) e encontre estes campos. Os nomes variam entre provedores, mas todos existem:

| Campo | O que significa | Por que você vai precisar |
|---|---|---|
| Texto gerado | A saída do modelo. | Óbvio. |
| `usage` (tokens de entrada e de saída) | Quantos tokens foram cobrados. | É a base do cálculo de custo e dos experimentos desta semana. |
| Motivo de parada (`finish_reason` ou `stop_reason`) | Por que a geração parou: terminou naturalmente, atingiu o limite de tokens, encontrou uma sequência de parada ou chamou uma ferramenta. | Uma resposta cortada por limite de tokens parece "resposta ruim" se você não olhar este campo. |
| Identificador do modelo | Qual versão exata respondeu. | Nomes genéricos (aliases) podem apontar para versões diferentes ao longo do tempo. Registre a versão nos experimentos. |

**Checkpoint E0:** o script roda com `pnpm exec tsx src/hello.ts`, o `.env` não aparece em `git status` e você sabe dizer quantos tokens a chamada consumiu e por que ela parou.

------------------------------------------------------------------------

## 3. Sessões 2 e 3 — Conceitos (E1)

Leia cada tópico, assista ao material indicado em "Para aprofundar" e responda à pergunta de checagem no `LOG.md` com suas palavras.

### 3.1 IA, Machine Learning, Deep Learning e LLM

São conjuntos dentro de conjuntos:

- **Inteligência Artificial** é o campo amplo: sistemas que executam tarefas que associamos à inteligência. Inclui técnicas sem aprendizado algum, como regras escritas à mão e algoritmos de busca.
- **Machine Learning** é a parte da IA em que o sistema **aprende a partir de dados** em vez de seguir regras escritas. "Aprender" significa ajustar números internos (os **parâmetros**) para reduzir o erro em exemplos conhecidos.
- **Deep Learning** é a parte do ML que usa **redes neurais com muitas camadas**. Cada camada transforma a representação dos dados, e as camadas mais profundas capturam padrões mais abstratos.
- **LLM (Large Language Model)** é um modelo de deep learning, com bilhões de parâmetros, treinado em enormes volumes de texto para uma tarefa: **prever o próximo pedaço de texto**. Quase todos os LLMs atuais usam a arquitetura Transformer.

A ideia mais importante do módulo é esta: **um LLM é um previsor de próximo token muito bom**. Raciocínio, tradução, código e conversa emergem dessa tarefa, treinada em escala. Muitas das limitações (seção 3.8) também vêm daí.

**Para aprofundar:** Google ML Crash Course, módulo Neural Networks (https://developers.google.com/machine-learning/crash-course/llm, comece pela trilha de redes neurais indicada na página).

**Checagem:** por que um sistema antifraude com 200 regras `if` escritas por analistas é IA, mas não é ML?

### 3.2 Do texto aos números: tokens

Redes neurais só operam com números. O primeiro passo é quebrar o texto em **tokens** e trocar cada token por um número (seu índice no vocabulário).

- Um token **não é uma palavra nem um caractere**. É um pedaço de texto frequente: pode ser uma palavra inteira ("the"), um pedaço ("ção") ou um caractere isolado.
- O vocabulário é aprendido a partir de um corpus, normalmente com algoritmos como o **BPE (Byte Pair Encoding)**: começa com caracteres e vai juntando os pares mais frequentes até atingir o tamanho desejado de vocabulário (dezenas a centenas de milhares de tokens).
- **Consequência para o português:** se o corpus usado para criar o vocabulário tem muito mais inglês, as palavras em inglês viram tokens inteiros, e as em português são quebradas em mais pedaços. O mesmo texto custa mais tokens, ocupa mais contexto e sai mais caro. A diferença depende do tokenizador, e você vai medir isso na sessão 4.

Por que isso importa na prática:

| Efeito | Exemplo |
|---|---|
| **Custo** | Os provedores cobram por token, não por palavra. |
| **Limite** | A janela de contexto é medida em tokens. |
| **Contar letras e fazer contas** | O modelo "vê" tokens, não letras nem dígitos. Por isso erra perguntas como "quantas letras r há em 'carrossel'?" e pode errar aritmética com números longos. |
| **Código e JSON** | Espaços, indentação e símbolos também consomem tokens. |

**Para aprofundar:** 3Blue1Brown, *Transformers, the tech behind LLMs* (https://www.youtube.com/watch?v=wjZofJX0v4M), primeira parte. Opcional e prático: Hugging Face LLM Course, capítulo 6 sobre tokenizers (https://huggingface.co/learn/llm-course). 🐍

**Checagem:** um cliente reclama que a mesma pergunta custa 30% mais em português que em inglês. Explique por que, sem usar a palavra "palavra".

### 3.3 Embeddings: o significado como vetor

Depois de virar um índice, cada token é trocado por um **embedding**: um vetor de centenas ou milhares de números. Esses vetores são aprendidos no treinamento de forma que **tokens com usos parecidos fiquem próximos** no espaço.

- "Próximo" é medido geometricamente, em geral pela **similaridade de cosseno** (o ângulo entre os vetores).
- Ao longo das camadas do modelo, o vetor de cada token é atualizado com informação dos outros tokens. Assim, o vetor de "banco" numa frase sobre dinheiro termina diferente do vetor de "banco" numa frase sobre praça.
- Existem também **modelos de embedding** especializados, que transformam um texto inteiro em um único vetor. São eles que você vai usar no RAG (C03) para encontrar documentos parecidos com a pergunta.

**Para aprofundar:** Google ML Crash Course, módulo Embeddings (mesmo link da seção 3.1).

**Checagem:** por que uma busca por "pagamento recusado" pode encontrar um runbook intitulado "falha na autorização do cartão" mesmo sem nenhuma palavra em comum?

### 3.4 Transformer e attention (a intuição)

O Transformer processa a sequência de vetores em várias camadas. Em cada camada, o passo central é a **attention**: cada token "olha" para os outros tokens do contexto e decide quanto cada um importa para ele.

Uma forma de pensar, sem matemática:

- Cada token produz uma **pergunta** (*query*): "o que eu preciso saber?".
- Cada token produz uma **etiqueta** (*key*): "isto é o que eu ofereço".
- Cada token produz um **conteúdo** (*value*): "esta é a informação que passo adiante".
- A pergunta de um token é comparada com as etiquetas de todos os outros. Quanto mais combinam, mais do conteúdo daquele token é misturado ao vetor do primeiro.

No exemplo "o serviço checkout caiu porque **ele** ficou sem memória", a attention permite que o vetor de "ele" absorva informação de "checkout".

Três consequências práticas:

1. **Paralelismo:** todos os tokens são processados ao mesmo tempo no treino, o que permitiu treinar modelos gigantes.
2. **Custo cresce com o contexto:** cada token se compara com os outros, então contextos maiores custam mais memória e tempo. Os provedores usam otimizações, mas o custo e a latência continuam subindo com o tamanho da entrada.
3. **Ordem importa:** a attention, sozinha, não sabe a posição das palavras. O modelo recebe uma informação extra de posição. Mesmo assim, modelos podem usar mal informações no meio de contextos longos, como você vai testar na sessão 5.

**Para aprofundar:** 3Blue1Brown, *Attention in transformers, step-by-step* (https://www.youtube.com/watch?v=eMlx5fFNoYc). É o melhor material visual sobre o tema. Assista inteiro.

**Checagem:** explique a attention para alguém que não é da área, usando o exemplo de uma reunião em que cada pessoa decide quem ouvir.

### 3.5 Como o modelo gera uma resposta

A cada passo, o modelo devolve uma **distribuição de probabilidade** sobre todo o vocabulário: "o próximo token é 'servidor' com 32%, 'serviço' com 25%, 'sistema' com 9%…". Um token é escolhido, adicionado ao texto e o processo se repete. Isso se chama geração **autorregressiva**: a resposta é construída um token de cada vez, e cada token escolhido influencia os seguintes.

Os parâmetros de geração controlam a escolha:

| Parâmetro | O que faz | Quando usar |
|---|---|---|
| **temperature** | Achata ou acentua a distribuição. Perto de 0, o modelo quase sempre escolhe o token mais provável. Valores mais altos dão mais chance a tokens menos prováveis. | Baixa para classificação e extração; mais alta para brainstorming e textos criativos. |
| **top-p** (*nucleus sampling*) | Sorteia apenas entre os tokens mais prováveis cuja soma chega a *p* (ex.: 0,9), cortando a cauda improvável. | Em geral, ajuste temperature **ou** top-p, não os dois. |
| **max tokens** | Limite máximo de tokens na saída. | Sempre defina: controla custo e latência. Confira o motivo de parada para saber se a resposta foi cortada. |
| **stop sequences** | Sequências que encerram a geração. | Formatos específicos. |

Dois pontos que confundem muita gente:

- **Temperature 0 não garante determinismo.** Diferenças numéricas no hardware e no processamento em lote podem mudar a saída. Para testes automatizados, valide propriedades da resposta (formato, campos, presença de um fato), não o texto exato.
- Nem todo modelo aceita todos os parâmetros. Modelos de raciocínio, por exemplo, podem ignorar ou rejeitar alguns. Consulte a referência do modelo escolhido.

**Para aprofundar:** a referência de parâmetros de geração do provedor escolhido (seção de *text generation* da documentação).

**Checagem:** você precisa classificar 10 mil tickets em 5 categorias. Qual temperature usaria e por quê? E como testaria que a classificação está estável?

### 3.6 Treinamento vs inferência

**Treinamento** é ajustar os parâmetros. Acontece uma vez (ou poucas vezes), custa milhões e é feito pelo laboratório que cria o modelo:

1. **Pré-treino:** o modelo aprende a prever o próximo token em trilhões de tokens de texto da internet, livros e código. O resultado é um "completador de texto" que sabe muito, mas não segue instruções direito.
2. **Pós-treino ou alinhamento:** ajuste com exemplos de instruções e respostas (SFT, *supervised fine-tuning*) e com preferências humanas ou de outros modelos (técnicas como RLHF). É isso que transforma o completador em um assistente que segue instruções, recusa pedidos perigosos e conversa.
3. **Fine-tuning (por você):** um ajuste adicional e pequeno, para uma tarefa ou um formato específico. Será estudado no C09.

**Inferência** é usar o modelo pronto: cada chamada à API. É aqui que você paga, e por isso é o que interessa no dia a dia de engenharia:

- **Entrada vs saída:** os tokens de entrada são processados em paralelo, de uma vez. Os de saída são gerados um a um, cada um exigindo uma passada completa pelo modelo. Por isso a saída costuma custar **várias vezes mais** por token e é o que mais pesa na latência.
- **Latência tem duas partes:** o tempo até o primeiro token (TTFT, cresce com o tamanho da entrada) e a velocidade de geração (tokens por segundo).
- **Modelos de raciocínio** geram tokens de "pensamento" antes da resposta. Esses tokens geralmente são cobrados como saída, mesmo quando não aparecem por inteiro para você.
- **Conhecimento congelado:** o modelo só "sabe" o que estava nos dados de treino, até a **data de corte**. Tudo o que é mais recente ou privado (seus runbooks, por exemplo) precisa ir no contexto. Essa é a motivação do RAG.

**Para aprofundar:** Karpathy, *Intro to Large Language Models* (https://www.youtube.com/watch?v=zjkBMFhNj_g), as partes sobre treinamento e sobre o "sistema operacional" do LLM.

**Checagem:** por que uma resposta longa demora mais e custa mais que uma pergunta longa com resposta curta?

### 3.7 Janela de contexto

A **janela de contexto** é o número máximo de tokens que o modelo considera em uma chamada: **entrada e saída somadas**. Tudo entra nela: instruções de sistema, histórico da conversa, documentos, definições de ferramentas e a própria resposta.

- **O modelo não tem memória entre chamadas.** Ele é *stateless*. A "memória" de um chat é a aplicação **reenviando o histórico** a cada mensagem. Por isso conversas longas ficam cada vez mais caras e lentas.
- **Quando estoura:** a API normalmente retorna erro, ou a sua aplicação (ou framework) corta parte do histórico, às vezes sem avisar. Se a soma de entrada e limite de saída ultrapassar a janela, a resposta também pode sair cortada.
- **Caber não é o mesmo que ser bem usado.** Pesquisas mostraram que modelos tendem a aproveitar melhor informações no **início e no fim** do contexto do que no **meio** (efeito conhecido como *lost in the middle*). Modelos mais novos melhoraram, mas o efeito varia por modelo e por tarefa, por isso você vai medi-lo em vez de supor.

**Para aprofundar:** Liu et al., *Lost in the Middle: How Language Models Use Long Contexts* (2023), https://arxiv.org/abs/2307.03172. Leia o resumo, a introdução e os gráficos principais; o resto é opcional.

**Checagem:** um chatbot de suporte "esquece" o nome do cliente depois de 40 mensagens. Liste duas causas possíveis e como confirmar cada uma.

### 3.8 Alucinação e outras limitações

**Alucinação** é uma resposta fluente, confiante e falsa. Ela é uma consequência direta de como o modelo funciona: ele gera o texto **mais plausível**, não o **verdadeiro**. Causas principais:

1. **Falta de conhecimento:** a informação não estava no treino ou é posterior à data de corte, e o modelo completa com algo plausível.
2. **Pressão para responder:** o treino recompensou respostas úteis, e "não sei" nem sempre foi a resposta recompensada.
3. **Contexto ruim ou ausente:** o documento certo não foi fornecido, foi fornecido mal recortado ou ficou perdido no meio.
4. **Perguntas com premissa falsa:** "por que o serviço X caiu ontem?" quando ele não caiu.
5. **Detalhes raros e específicos:** números, datas, nomes, citações, URLs e nomes de funções de bibliotecas.

Como mitigar, do mais ao menos eficaz:

- Fornecer as fontes no contexto (RAG) e pedir que a resposta **cite** de onde veio.
- Permitir e pedir explicitamente "não sei" quando a resposta não estiver nas fontes.
- Validar a saída por código (schemas, checagens de fatos, testes).
- **Temperature baixa não resolve:** o modelo pode errar com toda a consistência do mundo.

Outras limitações que você vai encontrar:

| Limitação | Implicação de engenharia |
|---|---|
| Não determinismo | Testes precisam medir taxas em várias execuções, não uma execução única. |
| Sensibilidade ao prompt | Pequenas mudanças na redação mudam o resultado. Por isso existem os golden sets a partir do C02. |
| Contas e contagem | Delegue cálculos a código (via ferramentas), não ao modelo. |
| Viés | O modelo reflete os dados de treino. Avalie com casos variados. |
| Injeção de instruções | Texto vindo de documentos ou ferramentas pode conter instruções que o modelo obedece. Tema do C10. |

**Para aprofundar:** Karpathy, *Intro to Large Language Models*, parte final sobre segurança e limitações.

**Checagem:** dê um exemplo, no domínio do e-commerce fictício, de uma alucinação que poderia causar um incidente real se a resposta do copiloto fosse executada sem revisão.

### 3.9 Modelos proprietários e abertos

| | Proprietários (via API) | Abertos (*open-weight*) |
|---|---|---|
| Exemplos de acesso | APIs da OpenAI, do Google e da Anthropic | Modelos baixados do Hugging Face e rodados com Ollama, ou hospedados por terceiros |
| Qualidade | Em geral, os mais capazes | Muito bons em tarefas focadas, abaixo dos melhores nas mais difíceis |
| Custo | Por token, sem infraestrutura | Hardware próprio (ou aluguel), sem custo por token |
| Dados | Saem da sua infraestrutura (confira a política de retenção do provedor) | Podem ficar 100% locais |
| Controle | O provedor pode atualizar ou aposentar modelos | Você fixa a versão e pode fazer fine-tuning |
| Operação | Nenhuma | Você cuida de GPU, memória, escalabilidade e atualizações |

"Aberto" quase sempre significa **pesos disponíveis**, não necessariamente dados e código de treino abertos. Leia a licença: algumas restringem uso comercial. Para rodar localmente em máquinas comuns, os modelos costumam ser **quantizados** (números com menos precisão), o que reduz memória e qualidade.

**Para aprofundar:** Hugging Face LLM Course, capítulo 1 (https://huggingface.co/learn/llm-course).

**Checagem:** o time de segurança proíbe enviar logs de produção a terceiros. Que opções de arquitetura existem para o copiloto, e o que se perde em cada uma?

**Checkpoint E1:** você consegue responder às 9 perguntas de checagem sem reler as seções.

------------------------------------------------------------------------

## 4. Sessão 4 — Prática guiada: tokens e temperatura (E2, N2)

Este é o seu primeiro experimento. O foco é **desenhar uma medição confiável**, não só "fazer funcionar".

### 4.1 Parte A: custo de tokens por idioma e tipo de texto

1. Escreva 3 textos de mesmo conteúdo, com cerca de 300 palavras cada, sobre um incidente no serviço `payments` do e-commerce fictício:
   - (a) relato em português;
   - (b) o mesmo relato em inglês;
   - (c) um trecho de log e um JSON de configuração relacionados ao incidente.
2. Para cada texto, obtenha a contagem de tokens de entrada de forma **exata**: use o campo `usage` da resposta da API ou o endpoint de contagem de tokens do provedor, se existir.
3. Registre em `evidence/tokens.csv`: `texto, caracteres, palavras, tokens, tokens_por_palavra, custo_estimado`.

**Perguntas de análise (responda em `evidence/tokens.md`):**
- Quantos % a mais o texto em português custou em relação ao inglês?
- Quantos caracteres por token, em média, em cada caso? Que regra prática você tiraria daí para estimar custo antes de chamar a API?
- O que mais encarece o texto (c): os espaços, os símbolos ou os identificadores?

### 4.2 Parte B: efeito da temperature

1. Escolha um pedido com **uma resposta curta e verificável** ("classifique a severidade deste incidente como baixa, média, alta ou crítica e responda só a palavra") e um pedido **aberto** ("sugira um nome para o runbook deste incidente").
2. Para cada pedido, rode 5 vezes em cada temperature: 0; 0,7; 1,2.
3. Registre em `evidence/temperatura.csv`: `pedido, temperature, execucao, resposta, tokens_saida, latencia_ms`.

**Perguntas de análise:**
- Em temperature 0, as 5 respostas foram idênticas? Se não, o que isso diz sobre testes automatizados?
- Quantas respostas distintas apareceram em cada temperature, nos dois pedidos?
- Para o pedido de classificação, alguma temperature produziu respostas fora do formato pedido?

### 4.3 Requisitos do código (critério N2)

- O experimento roda com um comando (ex.: `pnpm run exp:tokens` e `pnpm run exp:temperatura`) e gera os CSVs do zero.
- A versão exata do modelo e a data ficam registradas na saída.
- Há tratamento básico de erro: se uma chamada falhar, o script registra a falha e continua.
- Há ao menos um teste automatizado (ex.: a função que calcula custo a partir dos tokens e do preço).

**Checkpoint N2:** um clone limpo do repositório, com o `.env` preenchido, reproduz os dois CSVs, e as perguntas de análise estão respondidas.

------------------------------------------------------------------------

## 5. Sessão 5 — Desafio de adaptação: agulha no palheiro em português (E3, N3)

Agora não há passo a passo. Abaixo estão o objetivo, as restrições e o protocolo mínimo. O desenho do experimento é seu, e as decisões devem ser registradas.

### 5.1 Objetivo

Medir, para 2 modelos diferentes, se a **posição** de uma informação em um documento longo em português afeta a capacidade do modelo de usá-la.

### 5.2 Protocolo mínimo

1. **Documento:** um texto técnico longo em português (≥ 30 páginas, ou cerca de 15 mil palavras). Pode ser documentação pública ou um conjunto de runbooks fictícios gerados com IA e revisados por você.
2. **Agulha:** um fato inventado, específico e verificável, que **não pode ser adivinhado**. Exemplo: "o timeout do serviço checkout em produção é 4.731 ms". Evite fatos plausíveis demais (como "30 segundos"), porque o modelo pode acertar por sorte.
3. **Posições:** insira a agulha no início (≈ 5%), no meio (≈ 50%) e no fim (≈ 95%) do documento, gerando 3 versões.
4. **Perguntas:** formule a pergunta sobre o fato de 3 maneiras diferentes (direta, indireta e com sinônimos).
5. **Repetições:** pelo menos 10 execuções por combinação de modelo × posição.
6. **Controle negativo:** uma versão **sem agulha**. O modelo deveria responder que a informação não está no documento. Respostas inventadas aqui são alucinações, e você deve contá-las.
7. **Orçamento antes de rodar:** calcule o número total de chamadas e o custo estimado **antes** de executar. Registre a estimativa e compare com o custo real no fim.

### 5.3 Métricas

- Taxa de acerto por modelo × posição.
- Taxa de alucinação no controle negativo.
- Tokens de entrada, custo total e latência média por modelo.

### 5.4 Decisões que você precisa tomar e registrar

- Como decidir automaticamente se a resposta está correta (busca do número exato, normalização de formato)?
- Onde colocar a pergunta: antes ou depois do documento? (Teste as duas opções, se o orçamento permitir.)
- Que temperature usar, considerando o que você descobriu na sessão 4?
- Como evitar estourar a janela de contexto do menor modelo?

### 5.5 Entregável

`evidence/agulha.md`, gerado em parte pelo script (`pnpm run exp:agulha`), contendo:

- tabela modelo × posição × taxa de acerto;
- resultado do controle negativo;
- custo estimado vs real;
- 3 conclusões e 1 limitação do seu experimento.

**Critério N3:** o experimento foi desenhado sem tutorial, roda com um comando, e o relatório responde à pergunta do objetivo com números. Registre no `LOG.md` o que deu errado no caminho; isso também é evidência.

------------------------------------------------------------------------

## 6. Sessão 6 — Decisão de modelo, uso produtivo e pós-teste (E4, N4)

### 6.1 ADR de escolha do modelo do integrador (N4)

Crie o ADR em `docs/adr/` respondendo: **qual modelo (ou par de modelos) o AI Operations Copilot vai usar, e por quê?**

Use uma matriz ponderada. Os pesos são seus, mas precisam ser justificados:

| Critério | Peso | Modelo A | Modelo B | Modelo C (opcional: local) | Como medi |
|---|---|---|---|---|---|
| Custo por 1.000 investigações | | | | | Tokens médios medidos nas sessões 4 e 5 × preço atual da página oficial |
| Latência p50 | | | | | 10 chamadas iguais, mediana |
| Acerto no teste da agulha | | | | | Sessão 5 |
| Janela de contexto | | | | | Documentação oficial |
| Privacidade e retenção de dados | | | | | Política do provedor ou execução local |
| Risco de aposentadoria ou mudança | | | | | Política de versões do provedor |

O ADR deve conter: contexto, opções consideradas, critérios, decisão, consequências (o que você está aceitando perder) e **quando revisitar a decisão** (ex.: "se o custo por investigação passar de R$ X" ou "na semana 13, ao desenhar o roteamento entre modelos").

### 6.2 Checklist de uso produtivo (E4)

- [ ] Limite de gasto configurado no painel do provedor.
- [ ] Chave apenas no `.env`, que está no `.gitignore`, e `.env.example` versionado.
- [ ] Toda chamada registra modelo, tokens de entrada e saída, custo estimado e latência.
- [ ] `max tokens` definido em todas as chamadas, e o motivo de parada é verificado.
- [ ] Experimentos reproduzíveis com um comando, com a versão do modelo registrada.
- [ ] README do módulo explica como rodar do zero.

### 6.3 Pós-teste

Responda de novo às 8 perguntas da seção 1, sem consulta, **antes** de abrir o gabarito. Depois compare com o pré-teste e com o gabarito e registre em `notes/autoavaliacao.md`. Critério N1: 7 ou mais de 8 corretas.

------------------------------------------------------------------------

## 7. Critérios de conclusão do módulo

| Nível | Evidência | ✓ |
|---|---|---|
| N1 | Pós-teste com ≥ 7/8 e as 9 checagens respondidas no `LOG.md` | ☐ |
| N2 | `tokens.csv`, `temperatura.csv` e análises, reproduzíveis com um comando; teste automatizado passando | ☐ |
| N3 | `agulha.md` com controle negativo e custo estimado vs real | ☐ |
| N4 | ADR de escolha de modelo com matriz ponderada e gatilho de revisão | ☐ |

O módulo está **concluído** com N3. N4 é desejável neste módulo, mas o ADR também é insumo do C06, então vale fazer.

------------------------------------------------------------------------

## 8. Ligação com o projeto integrador

O AI Operations Copilot vai ler runbooks e logs longos, em português, e responder sobre incidentes. Este módulo entrega três coisas que ele usa:

1. **A regra de estimativa de custo** (caracteres ou palavras por token em português), usada no C02 e no C06.
2. **A evidência sobre posição no contexto**, que orienta como o RAG (C03) vai ordenar os trechos recuperados.
3. **O ADR de escolha do modelo**, que o gateway do C06 vai revisitar.

------------------------------------------------------------------------

## 9. Perguntas prontas para a IA tutora

Use para tirar dúvidas, nunca para gerar a solução. Cole sempre a sua tentativa de resposta antes, para receber uma crítica e não uma resposta pronta.

- "Vou explicar attention com minhas palavras. Aponte o que está errado ou impreciso, sem reescrever a explicação: …"
- "Por que, na prática, temperature 0 não garante a mesma resposta? Explique sem fórmulas e depois me faça 2 perguntas para checar se entendi."
- "Este é o desenho do meu experimento da agulha no palheiro. Quais vieses ou falhas de medição você vê? Não proponha um desenho novo: …"
- "Revise este código que escrevi. Liste problemas de tratamento de erro e de reprodutibilidade, sem me dar o código corrigido: …"
- "Faça 5 perguntas de prova sobre tokenização e janela de contexto, uma de cada vez, e corrija minhas respostas."

------------------------------------------------------------------------

## 10. Gabarito do pré-teste e do pós-teste

<details>
<summary>Abra só depois de responder</summary>

1. **IA, ML, DL e LLM:** conjuntos aninhados. IA é o campo amplo (inclui regras e busca, sem aprendizado). ML é a parte da IA que aprende parâmetros a partir de dados. DL é a parte do ML que usa redes neurais com muitas camadas. LLM é um modelo de DL, geralmente Transformer, treinado em grandes volumes de texto para prever o próximo token.
2. **Token:** unidade de texto do vocabulário do modelo, que pode ser palavra, pedaço de palavra ou caractere; cada token vira um número. Português gasta mais porque o vocabulário costuma ser construído a partir de um corpus com mais inglês, então palavras em português são quebradas em mais pedaços. A diferença depende do tokenizador.
3. **Attention:** permite que cada token pondere a relevância de todos os outros tokens do contexto e incorpore informação deles à sua representação.
4. **Janela de contexto:** o número máximo de tokens (entrada + saída) que o modelo considera em uma chamada. Se estourar, a API retorna erro ou a aplicação precisa cortar conteúdo; a resposta pode sair truncada. Mesmo dentro da janela, informações no meio podem ser menos aproveitadas.
5. **Pré-treino:** aprender a prever o próximo token em um corpus enorme. **Alinhamento (pós-treino):** SFT com instruções e respostas e ajuste por preferências (ex.: RLHF), para seguir instruções e ser útil e seguro. **Fine-tuning:** ajuste adicional, menor, para uma tarefa ou formato específico.
6. **Temperature:** altera o formato da distribuição de probabilidade (baixa concentra no mais provável; alta espalha). **Top-p:** limita o sorteio aos tokens mais prováveis cuja probabilidade acumulada chega a *p*. Ambos controlam a variabilidade; em geral ajusta-se um dos dois.
7. **Causas de alucinação (quaisquer três):** falta do conhecimento no treino ou data de corte; o objetivo de gerar texto plausível, não verdadeiro; pressão do treino para responder em vez de dizer "não sei"; contexto ausente, ruim ou perdido no meio; premissa falsa na pergunta; detalhes raros como números, nomes e URLs.
8. **Saída mais cara:** os tokens de entrada são processados em paralelo em uma passada; os de saída são gerados um a um, cada um exigindo uma passada pelo modelo. Isso consome mais computação por token e domina a latência.

</details>

------------------------------------------------------------------------

## 11. Referências deste módulo

| | Material | Uso neste guia |
|---|---|---|
| ⭐ | 3Blue1Brown — *Transformers, the tech behind LLMs* · https://www.youtube.com/watch?v=wjZofJX0v4M | Seções 3.2 e 3.3 |
| ⭐ | 3Blue1Brown — *Attention in transformers, step-by-step* · https://www.youtube.com/watch?v=eMlx5fFNoYc | Seção 3.4 |
| ⭐ | Andrej Karpathy — *Intro to Large Language Models* · https://www.youtube.com/watch?v=zjkBMFhNj_g | Seções 3.6 e 3.8 |
| ⭐ | Google ML Crash Course — Neural Networks, Embeddings, Intro to LLMs · https://developers.google.com/machine-learning/crash-course/llm | Seções 3.1 e 3.3 |
| ⭐ | Liu et al. — *Lost in the Middle* (2023) · https://arxiv.org/abs/2307.03172 | Seção 3.7 e sessão 5 |
| ➕ | Hugging Face — LLM Course, capítulos 1 e 6 · https://huggingface.co/learn/llm-course 🐍 | Seções 3.2 e 3.9 |
| — | Quickstart, referência da API, página de preços e política de dados do provedor escolhido | Sessões 1, 4 e 6 |
