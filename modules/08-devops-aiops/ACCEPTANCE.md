# M08 · Critérios de aceite

> Extraído do [PDI v2](../../docs/pdi/PDI.md). O módulo só fica ✅ com **N3** e com a evidência linkada em cada linha. "Assisti/li X" não é evidência.

## DevOps, AIOps e operação

**Semanas:** 16–18 · **Horas:** 21 (4 estudo · 14 prática · 3 documentação) · **Prioridade:** alta

**Problema real:** operar a solução em contêineres, com infraestrutura reproduzível e deploy rastreável, e usar IA para acelerar o troubleshooting: coletar evidências, formular hipóteses e recomendar ações, sem dar ao agente poder de alterar o ambiente sem aprovação.

**Escopo (confirmado):** Docker (multi-stage), Kubernetes local (kind), Helm, GitHub Actions, **Terraform**, **Argo CD/GitOps**, Prometheus e Grafana, e OpenTelemetry (já feito no C07). Tudo roda localmente e de graça. Nuvem gerenciada continua opcional.

**Foco de cada semana:**

| Semana | Foco | Saída |
|---|---|---|
| 16 | Docker multi-stage, Kubernetes (kind), Helm chart da aplicação, CI publicando imagens no GHCR | API, MCP server e Postgres rodando no cluster |
| 17 | Terraform provisionando o cluster kind, namespaces e releases Helm base (Argo CD, kube-prometheus-stack); Argo CD sincronizando a aplicação a partir do repositório | `terraform destroy && terraform apply` recria tudo; um commit muda o deploy |
| 18 | Métricas e dashboards, incidentes injetados, agente de troubleshooting | 3 investigações documentadas |

**Materiais:** os da v1 (TechWorld with Nana, Terraform Tutorials, Kubernetes Basics, Argo CD, Prometheus e Grafana). Complementos: a documentação do kind e a do provider Helm do Terraform.

### Do setup ao uso produtivo

- **E0 Preparação:** kind, kubectl, Helm, Terraform CLI e Argo CD CLI instalados. GitHub Container Registry habilitado. Entender cada arquivo gerado: `Dockerfile`, `Chart.yaml`, `values.yaml`, `main.tf`, `terraform.tfstate` e a `Application` do Argo CD.
- **Teste de bypass:** O bypass vale por ferramenta. Docker/Kubernetes: em 30 min, sem consulta, subir a API em kind com Deployment, Service e probes; se passar, use a S16 para o Helm e a CI. Terraform: escrever do zero um módulo que cria um namespace e um release Helm; se passar, use as horas na integração com o Argo CD. Argo CD: instalar e sincronizar uma aplicação a partir de um repositório; se passar, avance para o desafio de drift.
- **E4 Uso produtivo (checklist):** Ambiente reproduzível do zero; state do Terraform fora do Git; secrets fora dos manifests; RBAC somente leitura para o agente; dashboards e alertas; rollback por Git.

### Critérios por nível

| Nível | Critério de aceite objetivo |
|---|---|
| **N1** | Explicar sem consulta: imagem vs contêiner e por que usar multi-stage; pod, deployment, service, probes, configmap e secret; o que o Helm resolve; ciclo `init/plan/apply` do Terraform, o papel do state e por que ele não vai para o Git; o modelo pull do GitOps e o que acontece quando alguém altera o cluster na mão (*drift*); métricas RED e USE; como correlacionar log, métrica, trace e deploy de um mesmo incidente; leitura de `CrashLoopBackOff`, `OOMKilled` e `ImagePullBackOff`; onde a IA ajuda e onde atrapalha em AIOps. |
| **N2** (S16–17) | API, MCP server e Postgres containerizados e implantados em kind via Helm. Terraform provisiona o cluster e os componentes base. Argo CD sincroniza a aplicação a partir do repositório. CI com build, testes, suíte de avaliação do C07 e publicação de imagem. Prometheus coletando métricas e dashboard Grafana da aplicação. |
| **N3** (S17–18) | **Desafio de adaptação:** ver abaixo. |
| **N4** (S18) | Política de autonomia por tipo de ação (somente sugerir; executar com aprovação; executar automaticamente), com justificativa de risco para cada ação possível do agente, incluindo a opção de rollback por *revert* no Git em vez de alteração direta no cluster. ADR-010. |

### Desafio de adaptação (N3)

1. **Drift e rollback GitOps (S17):** altere uma réplica ou uma variável direto no cluster com `kubectl`, mostre o Argo CD detectando e corrigindo o drift, e depois faça um rollback por `git revert` de uma versão com defeito.
2. **Troubleshooting assistido (S18):** novas tools MCP **somente leitura** (`kubectl get/describe/logs` restritos, consultas PromQL e histórico de sync do Argo CD, para responder "o que mudou antes do incidente?"). Injetar 3 incidentes: memory leak que leva a `OOMKilled`, deploy com configuração errada que leva a `CrashLoopBackOff` e latência no banco. Pelo menos 1 deles você só cria **depois** de terminar o agente, para provar que ele generaliza. Para cada um, o agente produz um relatório com evidências, hipótese, confiança e ação recomendada.

### Evidência verificável

- `terraform apply` + sync do Argo CD sobem o ambiente do zero; README com o passo a passo testado em máquina limpa.
- Histórico do Argo CD mostrando o drift corrigido e o rollback.
- `evidence/incidentes/` com os 3 relatórios do agente e a causa real anotada por você ao lado.
- `docs/adr/ADR-010-politica-de-autonomia.md`.

> Segurança: o ServiceAccount do agente tem RBAC somente leitura. Qualquer ação de escrita passa pelo HITL do C05, de preferência como um PR no repositório GitOps.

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
- [ ] Tag `m08-concluido` criada
