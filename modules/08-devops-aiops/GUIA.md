# Guia de estudo — M08 DevOps, AIOps e operação

> **PDI Engenharia de IA Aplicada · Semanas 16–18 · 21 h** · Versão 0.1, 21/12/2026.
> Tudo roda localmente e de graça: Kubernetes com kind, Terraform sem conta de nuvem e Argo CD dentro do cluster. Critérios em [ACCEPTANCE.md](ACCEPTANCE.md); referências em [REFERENCES.md](REFERENCES.md).

------------------------------------------------------------------------

## 0. Como usar este guia

| Sessão | Semana | Conteúdo | Etapa | Tempo |
|---|---|---|---|---|
| 1 | 16 | Pré-teste, ferramentas, conceitos de contêiner e Kubernetes | E0 + E1 | 2,5 h |
| 2 | 16 | Imagens, cluster kind, Helm chart e CI publicando imagens | E2 (N2) | 4,5 h |
| 3 | 17 | Conceitos de IaC e GitOps | E1 | 1,5 h |
| 4 | 17 | Terraform provisionando o ambiente; Argo CD sincronizando | E2 (N2) | 3,5 h |
| 5 | 17 | Desafio parte 1: drift e rollback GitOps | E3 (N3) | 2 h |
| 6 | 18 | Conceitos de AIOps; métricas e dashboards | E1 + E2 | 2 h |
| 7 | 18 | Desafio parte 2: incidentes injetados e agente de troubleshooting | E3 (N3) | 4 h |
| 8 | 18 | Política de autonomia, uso produtivo e pós-teste | E4 (N4) | 1 h |

**Teste de bypass (por ferramenta, 30 min cada, sem consulta):**
- **Docker/Kubernetes:** subir a API em kind com Deployment, Service e probes. Se passar, use a sessão 1 só para o pré-teste e invista no Helm.
- **Terraform:** escrever do zero um módulo que cria um namespace e instala um release Helm. Se passar, pule a parte de Terraform da sessão 3.
- **Argo CD:** instalar e sincronizar uma aplicação a partir de um repositório. Se passar, vá direto ao desafio de drift.

------------------------------------------------------------------------

## 1. Pré-teste (15 min, sem consulta)

1. Qual a diferença entre imagem e contêiner, e por que usar build multi-stage?
2. O que são Pod, Deployment e Service?
3. Qual a diferença entre liveness, readiness e startup probe?
4. O que o Helm resolve?
5. O que é o state do Terraform e por que ele não vai para o Git?
6. O que é GitOps no modelo *pull*, e o que é drift?
7. O que significam `CrashLoopBackOff`, `OOMKilled` e `ImagePullBackOff`?
8. O que são as métricas RED e USE?
9. Onde a IA ajuda e onde atrapalha em AIOps?

------------------------------------------------------------------------

## 2. Semana 16 — Contêineres, Kubernetes, Helm e CI

### 2.1 Setup (E0)

Instale e verifique: Docker, **kind**, **kubectl**, **Helm**, **Terraform CLI** e **Argo CD CLI**. Habilite o GitHub Container Registry (GHCR) no seu usuário. Para cada ferramenta, rode o comando de versão e registre as versões no README do módulo.

### 2.2 Conceitos (E1)

- **Imagem** é o pacote imutável (código + dependências + sistema base); **contêiner** é uma imagem em execução. Build **multi-stage**: um estágio compila com todas as ferramentas e o estágio final copia só o necessário, gerando imagens menores e com menos superfície de ataque.
- **Pod:** a menor unidade do Kubernetes (um ou mais contêineres juntos). **Deployment:** mantém N réplicas de um Pod e faz atualizações graduais. **Service:** endereço estável que distribui tráfego entre os Pods. **ConfigMap/Secret:** configuração e segredos injetados como variáveis ou arquivos (Secrets são só codificados em base64, não criptografados por padrão).
- **Probes:** *liveness* (se falhar, o contêiner é reiniciado), *readiness* (se falhar, sai do balanceamento sem reiniciar) e *startup* (protege aplicações lentas para iniciar).
- **Requests e limits:** quanto de CPU e memória o Pod reserva e o máximo que pode usar. Passar do limite de memória gera `OOMKilled`.
- **Helm:** empacota os manifests em um *chart* com valores parametrizáveis (`values.yaml`) por ambiente, e versiona releases (instalar, atualizar, reverter).

**Para aprofundar:** TechWorld with Nana — Kubernetes Tutorial for Beginners (https://www.youtube.com/watch?v=X48VuDVv0do), as partes de componentes e arquitetura; Kubernetes — Learn Kubernetes Basics (https://kubernetes.io/docs/tutorials/kubernetes-basics/). Os vídeos são de 2020: os conceitos valem, mas confira comandos na documentação.

### 2.3 Prática guiada (E2, N2)

1. Dockerfiles multi-stage para a API e o MCP server em `infra/docker/`.
2. Cluster kind com configuração versionada (`infra/k8s/kind-config.yaml`).
3. Helm chart da aplicação em `infra/k8s/chart/` (API, MCP server; Postgres pode vir de um chart público) com probes, requests/limits, ConfigMap e Secret.
4. CI: a cada push na `main`, build e publicação das imagens no GHCR com a tag do commit, depois dos testes e da suíte de avaliação do M07.

**Checkpoint:** `helm install` sobe a aplicação no kind e o agente responde a uma investigação dentro do cluster.

------------------------------------------------------------------------

## 3. Semana 17 — Terraform e Argo CD

### 3.1 Conceitos (E1)

**Terraform (infraestrutura como código):**
- Você **declara** o estado desejado em HCL; o Terraform compara com o real e calcula as mudanças.
- Ciclo: `init` (baixa providers), `plan` (mostra o que vai mudar), `apply` (aplica), `destroy`.
- **Providers** falam com cada plataforma. Aqui você vai usar um provider para criar o cluster kind (há providers mantidos pela comunidade; avalie e registre a escolha) e os providers oficiais `helm` e `kubernetes`.
- **State:** o arquivo em que o Terraform guarda o que criou. Contém dados sensíveis e é a fonte da verdade do Terraform: **nunca** vai para o Git (já está no `.gitignore`). Em equipe, fica num backend remoto com trava.

**GitOps com Argo CD:**
- O **Git é a fonte da verdade** do que roda no cluster. Em vez de a CI "empurrar" (`kubectl apply`), o Argo CD, dentro do cluster, **puxa** o estado desejado do repositório e reconcilia continuamente (modelo *pull*).
- **Drift:** diferença entre o que está no Git e o que está no cluster (ex.: alguém mudou algo com `kubectl`). Com *self-heal*, o Argo CD desfaz o drift.
- **Rollback** vira `git revert`: auditável e reproduzível.
- Divisão de responsabilidades: **Terraform** cria a plataforma (cluster, namespaces, Argo CD, stack de observabilidade); **Argo CD** implanta a aplicação.

**Para aprofundar:** TechWorld with Nana — Terraform explained in 15 mins (https://www.youtube.com/watch?v=l5k1ai_GBDE); Terraform — Get started com Docker (https://developer.hashicorp.com/terraform/tutorials/docker-get-started), que não exige conta de nuvem; Argo CD — Getting started (https://argo-cd.readthedocs.io/en/stable/getting_started/).

### 3.2 Prática guiada (E2, N2)

Em `infra/terraform/`:
1. Cluster kind criado pelo Terraform.
2. Namespaces e os releases Helm de base: Argo CD e a stack de observabilidade (ex.: o chart `kube-prometheus-stack`).
3. Em `infra/argocd/`, uma `Application` apontando para o chart da aplicação no seu repositório, com sync automático e self-heal.
4. A CI do passo 2.3 passa a **atualizar a tag da imagem no Git** (em vez de aplicar no cluster), e o Argo CD implanta.

**Checkpoint N2:** `terraform destroy` seguido de `terraform apply` recria tudo, e o Argo CD sincroniza a aplicação sozinho. Teste em uma pasta limpa, seguindo só o README.

### 3.3 Desafio parte 1: drift e rollback (E3, N3)

Sem tutorial:
1. Mude as réplicas da API direto com `kubectl scale` e mostre o Argo CD detectando e corrigindo o drift.
2. Faça um commit com uma configuração defeituosa (ex.: variável obrigatória ausente) que leva a `CrashLoopBackOff`. Diagnostique e faça o rollback por `git revert`.
3. Registre o histórico do Argo CD (prints ou export) em `evidence/`.

------------------------------------------------------------------------

## 4. Semana 18 — AIOps

### 4.1 Conceitos (E1)

- **RED** (para serviços): *Rate* (requisições/s), *Errors* (taxa de erro), *Duration* (latência). **USE** (para recursos): *Utilization*, *Saturation*, *Errors*.
- **Correlação:** um incidente aparece em vários sinais ao mesmo tempo: o alerta de latência (métrica), o erro no log, o span lento no trace e, muitas vezes, um **deploy recente**. Boa parte do troubleshooting é responder "o que mudou?".
- **AIOps:** usar IA para acelerar a operação. Onde **ajuda**: correlacionar sinais, resumir logs longos, sugerir hipóteses e o runbook certo, redigir o relatório. Onde **atrapalha**: inventar causas com confiança, agir sem entender o impacto e criar dependência de uma ferramenta que pode falhar justo no incidente. Por isso: ferramentas **somente leitura**, evidências obrigatórias em cada hipótese e humano aprovando qualquer ação.
- **Leitura de estados:** `CrashLoopBackOff` (o contêiner inicia e cai repetidamente: veja os logs do contêiner anterior), `OOMKilled` (passou do limite de memória), `ImagePullBackOff` (não conseguiu baixar a imagem: tag ou credencial errada).

**Para aprofundar:** Prometheus — First steps (https://prometheus.io/docs/introduction/first_steps/) e Grafana — Get started (https://grafana.com/docs/grafana/latest/fundamentals/getting-started/).

### 4.2 Métricas e dashboards (E2)

A API exporta métricas no formato Prometheus (ou via Collector do M07). Crie o dashboard RED da aplicação no Grafana, versionado como JSON em `infra/observability/`.

### 4.3 Desafio parte 2: troubleshooting assistido (E3, N3)

Sem tutorial:
1. Novas tools no `mcp-ops-server`, **somente leitura**: `get/describe/logs` restritos ao namespace da aplicação, consultas PromQL pré-definidas (não PromQL livre) e histórico de sync do Argo CD.
2. ServiceAccount do server com **RBAC somente leitura**.
3. Injete 3 incidentes: (a) memory leak que leva a `OOMKilled`; (b) deploy com configuração errada que leva a `CrashLoopBackOff`; (c) latência no banco. Pelo menos um deles você cria **depois** de terminar o agente.
4. Para cada um, o agente produz relatório com evidências, hipótese, confiança e ação recomendada. Ao lado, você anota a causa real e avalia o acerto.

------------------------------------------------------------------------

## 5. Decisão e uso produtivo (E4, N4)

**Política de autonomia (ADR):** para cada ação possível do agente (consultar, reiniciar um Pod, escalar, reverter um deploy), defina o nível: somente sugerir, executar com aprovação ou executar automaticamente. Justifique pelo risco e pela reversibilidade. Considere propor ações como **pull request** no repositório GitOps em vez de alterar o cluster.

### 5.1 Checklist de uso produtivo

- [ ] Ambiente reproduzível do zero (`terraform apply` + sync), testado seguindo só o README.
- [ ] State do Terraform fora do Git; Secrets fora dos manifests versionados.
- [ ] Imagens com tag imutável (commit), nunca `latest`.
- [ ] Probes e requests/limits em todos os contêineres.
- [ ] RBAC somente leitura para o agente; ações com efeito via HITL.
- [ ] Dashboard e pelo menos um alerta versionados.
- [ ] Rollback por Git documentado.

Faça o **pós-teste** da seção 1.

------------------------------------------------------------------------

## 6. Ligação com o projeto integrador

Este módulo entrega a plataforma onde o copiloto roda (`infra/`) e as ferramentas que fazem dele um copiloto de operações de verdade. Na Consolidação 3, os testes de caos do M06 rodam contra este cluster.

------------------------------------------------------------------------

## 7. Perguntas prontas para a IA tutora

- "Explique a diferença entre GitOps pull e push com um exemplo de falha que cada um trata melhor. Depois me pergunte."
- "Este é o relatório que meu agente gerou para o incidente X. Que afirmações não estão sustentadas por evidência?"
- "Revise meu RBAC (escrito por mim). Que verbo ou recurso dá mais acesso do que o necessário?"
- "Me faça 5 perguntas de leitura de `kubectl describe pod` e corrija minhas respostas."

------------------------------------------------------------------------

## 8. Gabarito

<details>
<summary>Abra só depois do pós-teste</summary>

1. Imagem: pacote imutável; contêiner: imagem em execução. Multi-stage separa build e execução, gerando imagens menores e mais seguras.
2. Pod: menor unidade, um ou mais contêineres juntos. Deployment: mantém réplicas e faz atualizações graduais. Service: endereço estável que distribui tráfego entre Pods.
3. Liveness: se falhar, reinicia o contêiner. Readiness: se falhar, tira do balanceamento. Startup: dá tempo para aplicações lentas iniciarem antes das outras probes.
4. Empacota manifests em charts parametrizáveis e versiona releases (instalar, atualizar, reverter).
5. O registro do que o Terraform criou, usado para calcular mudanças. Contém dados sensíveis e precisa de controle de concorrência, por isso fica fora do Git (em backend remoto com trava, em equipe).
6. O Git é a fonte da verdade e um agente no cluster puxa e reconcilia o estado desejado. Drift é a diferença entre o que está no Git e o que roda no cluster.
7. CrashLoopBackOff: contêiner cai repetidamente ao iniciar. OOMKilled: passou do limite de memória. ImagePullBackOff: falha ao baixar a imagem.
8. RED (serviços): taxa de requisições, erros e duração. USE (recursos): utilização, saturação e erros.
9. Ajuda a correlacionar sinais, resumir logs, sugerir hipóteses e runbooks e redigir relatórios. Atrapalha quando inventa causas, age sem entender o impacto ou cria dependência no momento crítico.

</details>
