# M01 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## Fundamentos de IA e LLMs

**Semana:** 1 · **Horas:** 7 (2 estudo · 3,5 prática · 1,5 documentação) · **Prioridade:** alta

**Problema real que passo a resolver:** explicar a um time por que o modelo "inventou" uma resposta ou ignorou parte do contexto, e escolher modelo e parâmetros com base em custo, latência e limitações medidas, não em reputação.

**Materiais:** os da v1 (Karpathy, Intro to LLMs; Google ML Crash Course). Complemento: a documentação de tokenização e preços do provedor escolhido.

### Do setup ao uso produtivo

- **E0 Preparação:** Criar conta e chave de API no provedor escolhido e configurar um limite de gasto no painel. Guardar a chave em `.env`, com o `.env` no `.gitignore` desde o primeiro commit. Instalar Node.js LTS e `tsx`. Fazer a primeira chamada no playground do provedor e depois por script. Opcional: instalar Ollama para rodar um modelo local e comparar.
- **Teste de bypass:** Se você já chama uma API de LLM por script, pule o E0. Faça o teste N1 sem estudar: com ≥7 de 8 acertos, pule o E1 e vá direto ao desafio N3.
- **E4 Uso produtivo (checklist):** Limite de gasto ativo, chave fora do código e custo de cada chamada registrado em log desde o primeiro script.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Sem consulta, responder por escrito às 8 perguntas: (1) diferença entre IA, ML, DL e LLM; (2) o que é um token e por que pt-BR costuma gastar mais tokens que inglês; (3) intuição do mecanismo de attention; (4) o que é a janela de contexto e o que acontece quando ela estoura; (5) pré-treino vs fine-tuning vs alinhamento; (6) como temperature e top-p alteram a geração; (7) três causas de alucinação; (8) diferença de custo entre tokens de entrada e de saída. Critério: ≥7 de 8 corretas, conferidas contra as fontes. |
| **N2** | Script (`pnpm run exp:tokens`) que conta tokens de 3 textos (pt-BR, inglês, código) e chama um modelo 5 vezes para cada temperatura (0; 0,7; 1,2), salvando as saídas em `evidence/temperatura.csv`. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | ADR-001 escolhendo o modelo (ou par de modelos) do integrador com matriz ponderada: custo por 1.000 requisições calculado com preços atuais, latência p50 medida (10 chamadas), janela de contexto, privacidade de dados e opção local vs API. |

### Desafio de adaptação (N3)

**"Agulha no palheiro em português".** Pegue um documento técnico longo (≥30 páginas) e insira um fato inventado e verificável ("o timeout do serviço checkout é 4.731 ms") no início, no meio e no fim. Para cada posição, faça 10 perguntas sobre o fato a 2 modelos diferentes. Meça a taxa de acerto por posição, os tokens consumidos e o custo. Nenhum tutorial cobre este experimento exato em português com o seu documento: você precisa desenhar a medição.

### Evidência verificável

- `modules/01-fundamentos-llm/evidence/agulha.md` com tabela posição × modelo × acerto, gerada por `pnpm run exp:agulha`.
- `notes/autoavaliacao.md` com as respostas N1 de antes e depois.
- `docs/adr/ADR-001-escolha-de-modelo.md`.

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
- [ ] Tag `m01-concluido` criada
