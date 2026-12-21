# M09 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## Fine-tuning e preparação de dados

**Semana:** 21 (primeira metade) · **Horas:** 3,5 (1 estudo · 2 prática · 0,5 documentação) · Escopo enxuto para abrir espaço ao C08

**Problema real:** decidir, com dados, se adaptar um modelo compensa em relação a prompt engineering e RAG, em vez de fazer fine-tuning por moda.

**Materiais:** os da v1 (Hugging Face Learn, PEFT, Transformers).

### Do setup ao uso produtivo

- **E0 Preparação:** Conta no Google Colab (GPU gratuita) e no Hugging Face com token de leitura. Python básico em notebooks (ver nivelamento).
- **Teste de bypass:** Se você já fez fine-tuning com LoRA, faça o teste N1 e vá direto à comparação do N3.
- **E4 Uso produtivo (checklist):** Dataset versionado, seed fixa, separação treino/validação/teste documentada e um model card curto.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: SFT; LoRA vs QLoRA; PEFT; overfitting e esquecimento catastrófico; separação treino/validação/teste; quando fine-tuning ajuda (formato, estilo, tarefa estreita e estável) e quando não ajuda (conhecimento que muda, que pede RAG). |
| **N2** | Fine-tuning com LoRA de um modelo pequeno (~0,5 B parâmetros) em GPU gratuita **[S9]**, para a tarefa de classificação de incidentes do C02, com cerca de 200 exemplos (gerados com IA e revisados por amostragem) separados em treino, validação e teste. O dataset pode ser gerado nas semanas anteriores, nas horas de dívida técnica da Consolidação 3. |
| **N3** | **Desafio de adaptação:** ver abaixo. |
| **N4** | ADR-011 "fine-tuning vs RAG vs prompt" para o integrador, com os números do N3. Um "não usar" bem justificado conta como N4 completo. |

### Desafio de adaptação (N3)

No **mesmo conjunto de teste**, comparar 3 opções: modelo pequeno base, modelo ajustado e o modelo de API usado no C02. Medir acurácia e custo por 1.000 classificações. Documentar pelo menos um caso em que o modelo ajustado erra e o de API acerta, e explicar por quê.

### Evidência verificável

- Notebook ou script reproduzível com seed fixa, dataset versionado e `evidence/finetuning.md` com a tabela das 3 opções.
- `docs/adr/ADR-011-finetuning.md`.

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
- [ ] Tag `m09-concluido` criada
