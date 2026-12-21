# Guia de estudo — M09 Fine-tuning e preparação de dados

> **PDI Engenharia de IA Aplicada · Semana 21 (primeira metade) · 3,5 h** · Versão 0.1, 21/12/2026.
> Escopo enxuto. O objetivo não é virar especialista em treino, e sim **decidir com dados** se fine-tuning vale a pena para o copiloto. Este é o único módulo em Python. Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

| Sessão | Conteúdo | Etapa | Tempo |
|---|---|---|---|
| Antes (Consolidação 3) | Gerar e revisar o dataset | E0 | (horas de dívida técnica da S19) |
| 1 | Pré-teste, Colab e Hugging Face, conceitos | E0 + E1 | 1 h |
| 2 | Treino LoRA de um modelo pequeno | E2 (N2) | 1,5 h |
| 3 | Comparação de 3 opções, ADR e pós-teste | E3 + E4 | 1 h |

**Teste de bypass:** se você já fez fine-tuning com LoRA e acertar 6 de 7 no pré-teste, vá direto à sessão 3.

------------------------------------------------------------------------

## 1. Pré-teste (10 min, sem consulta)

1. O que é SFT (*supervised fine-tuning*)?
2. O que é LoRA e por que ele é mais barato que um fine-tuning completo?
3. Qual a diferença entre LoRA e QLoRA?
4. Por que separar treino, validação e teste?
5. O que é overfitting e como ele aparece nas curvas de perda?
6. O que é esquecimento catastrófico?
7. Quando fine-tuning é a escolha certa, e quando RAG ou prompt são melhores?

------------------------------------------------------------------------

## 2. Antes do módulo — o dataset (E0)

Use as horas de dívida técnica da Consolidação 3 (semana 19). Gere com IA cerca de **200 incidentes rotulados** para a tarefa do M02 (severidade e componente), no formato JSONL de conversas (instrução, entrada, saída esperada). Revise **pelo menos 30** por amostragem e corrija os rótulos errados; registre a taxa de erro encontrada. Separe em treino (70%), validação (15%) e teste (15%), **sem** usar os 15 casos do golden set do M02 no treino (eles entram no teste).

------------------------------------------------------------------------

## 3. Sessão 1 — Setup e conceitos (E0 + E1)

**Setup:** conta no Google Colab (GPU gratuita, com limites de uso) e no Hugging Face com token de leitura. Se Python for novo para você, faça antes o nivelamento do PDI.

**Conceitos:**
- **SFT:** continuar o treino de um modelo com pares de entrada e saída desejada da sua tarefa.
- **Fine-tuning completo vs PEFT:** o completo atualiza todos os parâmetros (caro em memória e tempo). **PEFT** (*parameter-efficient fine-tuning*) atualiza só uma pequena parte.
- **LoRA:** congela o modelo e treina pequenas matrizes adicionais, de baixo *rank*, nas camadas escolhidas. Treina uma fração mínima dos parâmetros, gera um "adaptador" de poucos MB e pode ser ligado e desligado. **QLoRA:** o mesmo, com o modelo base carregado quantizado (4 bits), cabendo em GPUs menores.
- **Hiperparâmetros principais:** rank (`r`), alpha, taxa de aprendizado, número de épocas, módulos-alvo.
- **Overfitting:** a perda de treino cai, mas a de validação para de cair ou sobe: o modelo decorou os exemplos. Com dataset pequeno, poucas épocas.
- **Esquecimento catastrófico:** ao especializar, o modelo piora em outras habilidades. LoRA reduz, mas não elimina.
- **Quando faz sentido:** formato ou estilo muito específico e estável, tarefa estreita e repetitiva em alto volume (onde um modelo pequeno ajustado substitui um grande e caro), latência ou execução local. **Quando não:** conhecimento que muda ou precisa de fonte (RAG), e problemas que um prompt melhor resolve.

**Para aprofundar:** Hugging Face — a smol course (https://huggingface.co/learn/smol-course) 🐍, a unidade de fine-tuning com SFT e LoRA; PEFT — LoRA (https://huggingface.co/docs/peft/package_reference/lora) para consulta.

------------------------------------------------------------------------

## 4. Sessão 2 — Treino LoRA (E2, N2)

1. Notebook em `modules/09-fine-tuning/` (versionado sem as saídas pesadas) com **seed fixa**.
2. Modelo pequeno instruído, de ~0,5 B parâmetros, com licença que permita o uso (registre qual e por quê).
3. Treino LoRA sobre o conjunto de treino, monitorando a perda de treino e de validação.
4. Salve o adaptador (fora do Git se passar do limite de tamanho; registre onde está).

**Checkpoint N2:** curvas de perda salvas em `evidence/` e o adaptador carrega e responde no formato esperado.

------------------------------------------------------------------------

## 5. Sessão 3 — Comparação e decisão (E3 + E4)

**Desafio (sem tutorial):** no mesmo conjunto de teste, compare:

| Opção | Acurácia de severidade | % no formato | Custo por 1.000 classificações | Latência |
|---|---|---|---|---|
| Modelo pequeno base | | | | |
| Modelo pequeno + LoRA | | | | |
| Modelo de API usado no M02 | | | | |

Para o custo do modelo local, estime GPU-hora e amortize o treino. Documente **pelo menos um caso** em que o ajustado erra e o de API acerta, e explique por quê.

**ADR:** fine-tuning vs RAG vs prompt para o copiloto, com os números. Um "não usar" bem justificado é um N4 completo.

**Uso produtivo (checklist):**
- [ ] Dataset versionado, com a taxa de erro da revisão registrada.
- [ ] Seed, versões das bibliotecas e hiperparâmetros registrados.
- [ ] Teste sem vazamento de dados de treino.
- [ ] Model card curto: tarefa, dados, métricas, limitações, licença.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 6. Ligação com o projeto integrador

O resultado é uma decisão: o ADR diz se o router do M06 ganha uma rota para um modelo ajustado ou se o copiloto segue só com prompt e RAG.

------------------------------------------------------------------------

## 7. Perguntas prontas para a IA tutora

- "Estas são minhas curvas de perda. O que elas sugerem? Me faça perguntas antes de concluir."
- "Meu dataset tem esta distribuição de rótulos. Que problema isso pode causar no treino?"
- "Critique a conclusão do meu ADR de fine-tuning como um revisor cético."

------------------------------------------------------------------------

## 8. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. Continuar o treino de um modelo com pares de entrada e saída desejada de uma tarefa específica.
2. Congela o modelo e treina pequenas matrizes de baixo rank adicionadas às camadas; treina uma fração mínima dos parâmetros, com menos memória e tempo, e gera um adaptador pequeno.
3. QLoRA aplica LoRA sobre o modelo base quantizado (ex.: 4 bits), reduzindo ainda mais a memória necessária.
4. Treino para ajustar; validação para escolher hiperparâmetros e detectar overfitting; teste, nunca visto, para medir o resultado final sem viés.
5. O modelo decora os exemplos de treino e generaliza mal; a perda de treino continua caindo enquanto a de validação para ou sobe.
6. Perda de habilidades gerais que o modelo tinha antes, ao ser especializado.
7. Fine-tuning: formato ou estilo específico e estável, tarefa estreita em alto volume, necessidade de modelo pequeno ou local. RAG: conhecimento que muda ou exige fontes. Prompt: quando instruções e exemplos já resolvem.

</details>
