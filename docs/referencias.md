# Materiais curados por competência — PDI Engenharia de IA Aplicada

> Revisão de 21/12/2026 dos materiais de `PDI_Engenharia_de_IA_Aplicada_24_Semanas.md`.
> Todos os links abaixo foram abertos e conferidos nesta data (título, autor e, quando relevante, versão).
> Pensado para virar `docs/referencias.md` no repositório do PDI.

**Legenda:** ⭐ essencial · ➕ complementar · 🐍 conteúdo em Python (a stack do PDI é TypeScript; use para conceitos e traduza o código)

---

## 0. Resumo das mudanças

| Tipo | O que mudou |
|---|---|
| Buscas do YouTube → vídeos específicos | 4 links `youtube.com/results?...` trocados por vídeos verificados (Kubernetes, Terraform, GitHub Actions) ou por documentação oficial (padrões de agentes do Google Cloud, que não tinha vídeo identificável). |
| Duplicata NIST | O "Generative AI Profile" apontava para a mesma página do AI RMF. Agora aponta para o NIST AI 600-1 (publicação própria, jul/2024). |
| Fontes fracas | W3Schools (JS e TS) substituído por MDN JavaScript Guide e TypeScript Handbook (oficial). |
| Links redirecionando | Docs da OpenAI migraram de `platform.openai.com/docs` para `developers.openai.com/api/docs` (o antigo responde 302). LangSmith migrou de `docs.smith.langchain.com` para `docs.langchain.com/langsmith`. Links atualizados. |
| Desatualizado | MCP: spec atual é **2026-07-28** e o TypeScript SDK está na **v2**, com pacotes novos (`@modelcontextprotocol/server` e `@modelcontextprotocol/client`). O antigo `@modelcontextprotocol/sdk` é a linha v1. OWASP: além do LLM Top 10 2025, existe o **Top 10 for Agentic Applications 2026**, muito aderente às competências 05, 08 e 10. |
| Equilíbrio de fornecedores | Antes: só OpenAI e Google nas competências 02, 03 e 07. Agora cada tema de API tem OpenAI, Google (Gemini) e Anthropic (Claude) lado a lado, e ferramentas neutras (OpenTelemetry, Ragas, pgvector) aparecem antes das proprietárias. |
| Desalinhamento de linguagem | LangChain Academy (Introduction to LangGraph) e Ragas são Python. Mantidos, mas marcados com 🐍 e com alternativa em TS. |
| Removido | "OpenAI — Function Calling" repetido na Competência 06 (já está na 02). Vídeo freeCodeCamp de Prompt Engineering (2023, centrado em ChatGPT/GPT-4) rebaixado a opcional e substituído por guias oficiais e um tutorial interativo. |
| Específico em vez de genérico | Links para a raiz de sites (`huggingface.co/learn`, `docs.ragas.io`, `opentelemetry.io/docs`) trocados pelas páginas exatas que o módulo usa. |

---

## Competência 01 — Fundamentos de IA e LLMs (semanas 1–2)

| | Material | Por quê | Link |
|---|---|---|---|
| ⭐ | Andrej Karpathy — [1hr Talk] Intro to Large Language Models (nov/2023) | Visão geral de treinamento, inferência e limitações. Continua válido para conceitos. | https://www.youtube.com/watch?v=zjkBMFhNj_g |
| ⭐ | 3Blue1Brown — Transformers, the tech behind LLMs (Deep Learning cap. 5) | Melhor explicação visual de tokens, embeddings e geração. | https://www.youtube.com/watch?v=wjZofJX0v4M |
| ⭐ | 3Blue1Brown — Attention in transformers, step-by-step (cap. 6) | Cobre o item "Attention Mechanism", que não tinha material. | https://www.youtube.com/watch?v=eMlx5fFNoYc |
| ⭐ | Google ML Crash Course — módulos Neural Networks, Embeddings e Intro to LLMs | Use só estes três módulos, não o curso inteiro. | https://developers.google.com/machine-learning/crash-course/llm |
| ➕ | Hugging Face — LLM Course (capítulos 1 e 6, tokenizers) | Prática com tokenização e modelos abertos (cobre "proprietários vs. open source"). 🐍 | https://huggingface.co/learn/llm-course |

---

## Competência 02 — APIs de IA e Prompt Engineering (semanas 3–4)

**Prompting**

| | Material | Link |
|---|---|---|
| ⭐ | OpenAI — Text generation / prompting | https://developers.openai.com/api/docs/guides/text |
| ⭐ | Google — Prompt design strategies (Gemini, atualizado em out/2026) | https://ai.google.dev/gemini-api/docs/prompting-strategies |
| ⭐ | Anthropic — Prompt engineering overview | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview |
| ➕ | Anthropic — Prompt Engineering Interactive Tutorial (exercícios em notebook) | https://github.com/anthropics/prompt-eng-interactive-tutorial |
| ➕ (opcional) | freeCodeCamp — Prompt Engineering Tutorial (set/2023, foco em ChatGPT) | https://www.youtube.com/watch?v=_ZvnD73m40o |

**Function calling / tool use e saídas estruturadas** (estude os três e compare os contratos; é o insumo para a abstração de provedor da Competência 06)

| | Material | Link |
|---|---|---|
| ⭐ | OpenAI — Function calling | https://developers.openai.com/api/docs/guides/function-calling |
| ⭐ | OpenAI — Structured outputs | https://developers.openai.com/api/docs/guides/structured-outputs |
| ⭐ | Gemini — Function calling | https://ai.google.dev/gemini-api/docs/function-calling |
| ⭐ | Gemini — Structured output | https://ai.google.dev/gemini-api/docs/structured-output |
| ⭐ | Claude — Tool use overview | https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview |
| ➕ | Claude — How to implement tool use | https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use |

> Entregável sugerido extra: uma tabela no repositório comparando como cada provedor define ferramentas, força JSON e reporta tokens.

---

## Competência 03 — RAG e Embeddings (semanas 5–7)

| | Material | Por quê | Link |
|---|---|---|---|
| ⭐ | freeCodeCamp — Learn RAG From Scratch (Lance Martin, LangChain, ~2h15) | Indexação, multi-query, RAG Fusion, roteamento. 🐍 | https://www.youtube.com/watch?v=sVcwVQRHIc8 |
| ⭐ | pgvector (v0.8.x) | Índices HNSW/IVFFlat, operadores de distância. | https://github.com/pgvector/pgvector |
| ⭐ | pgvector-node | Cliente oficial para TypeScript (antes faltava). | https://github.com/pgvector/pgvector-node |
| ⭐ | Anthropic — Contextual Retrieval (set/2024) | Cobre "Contextual Retrieval", hybrid search (BM25 + embeddings) e reranking com números de ganho. | https://www.anthropic.com/engineering/contextual-retrieval |
| ⭐ | Google MLCC — Embeddings | Base conceitual de similaridade e espaço vetorial. | https://developers.google.com/machine-learning/crash-course/embeddings |
| ⭐ | Ragas — métricas disponíveis | Faithfulness, context precision/recall. 🐍 (rode como script Python separado ou reimplemente 2–3 métricas em TS) | https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/ |

*Avaliação de RAG da OpenAI foi movida para a Competência 07, onde o tema é tratado de forma completa.*

---

## Competência 04 — MCP (semana 8)

| | Material | Link |
|---|---|---|
| ⭐ | MCP — Architecture (spec 2026-07-28) | https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture |
| ⭐ | MCP — Build a server | https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server |
| ⭐ | MCP — Security best practices | https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices |
| ⭐ | TypeScript SDK v2 — docs | https://ts.sdk.modelcontextprotocol.io/v2/ |
| ⭐ | TypeScript SDK — repositório | https://github.com/modelcontextprotocol/typescript-sdk |
| ➕ | Guia de migração v1 → v2 (útil ao ler exemplos antigos) | https://ts.sdk.modelcontextprotocol.io/v2/migration/upgrade-to-v2 |

> Atenção (substitui a nota genérica do PDI): a maioria dos tutoriais na internet usa a v1 (`@modelcontextprotocol/sdk`). Use a v2 e descarte exemplos que importem o pacote antigo, ou siga o guia de migração.

---

## Competência 05 — Agentes autônomos e multiagentes (semanas 9–11)

| | Material | Por quê | Link |
|---|---|---|---|
| ⭐ | Anthropic — Building effective agents | Workflows vs. agentes, quando *não* usar agentes. Neutro em relação a framework. | https://www.anthropic.com/engineering/building-effective-agents |
| ⭐ | Google Cloud — Choose a design pattern for your agentic AI system (atualizado em nov/2026) | Substitui a busca do YouTube. Cobre single-agent, sequential, parallel, loop, coordinator, hierárquico, ReAct e human-in-the-loop, exatamente a lista do PDI. | https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system |
| ⭐ | LangGraph (JS) — Overview | | https://docs.langchain.com/oss/javascript/langgraph/overview |
| ⭐ | LangGraph (JS) — Persistence (checkpointers) | | https://docs.langchain.com/oss/javascript/langgraph/persistence |
| ⭐ | LangGraph (JS) — Interrupts (human-in-the-loop) | Faltava no PDI. | https://docs.langchain.com/oss/javascript/langgraph/interrupts |
| ⭐ | LangChain (JS) — Memory | Faltava no PDI. | https://docs.langchain.com/oss/javascript/concepts/memory |
| ⭐ | Claude — Tutorial: Build a tool-using agent | Agent loop "na mão", sem framework. Faça antes do LangGraph. | https://platform.claude.com/docs/en/agents-and-tools/tool-use/build-a-tool-using-agent |
| ➕ | LangChain Academy — Introduction to LangGraph (gratuito) | 🐍 Os conceitos valem; o código você porta para TS. | https://academy.langchain.com/collections/build |

---

## Competência 06 — Arquitetura de sistemas inteligentes (semana 12)

| | Material | Link |
|---|---|---|
| ⭐ | Google Cloud — Choose a design pattern for your agentic AI system (seção de trade-offs de custo e latência) | https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system |
| ⭐ | Anthropic — Building effective agents (reler sob a ótica de arquitetura) | https://www.anthropic.com/engineering/building-effective-agents |
| ⭐ | OpenTelemetry — JavaScript getting started | https://opentelemetry.io/docs/languages/js/getting-started/ |
| ➕ | Google MLCC — Production ML Systems | https://developers.google.com/machine-learning/crash-course/production-ml-systems |

*Removidos daqui: "OpenAI — Function Calling" (duplicado da 02) e LangSmith (fica na 07, onde é usado).*

---

## Competência 07 — Avaliação e observabilidade (semanas 13–14)

| | Material | Por quê | Link |
|---|---|---|---|
| ⭐ | Hamel Husain — Your AI Product Needs Evals | O texto de referência sobre como montar evals a partir de análise de erros. Independente de fornecedor. | https://hamel.dev/blog/posts/evals/ |
| ⭐ | OpenAI — Evaluation best practices | | https://developers.openai.com/api/docs/guides/evaluation-best-practices |
| ⭐ | OpenTelemetry — GenAI semantic conventions | Padrão aberto para atributos de traces de LLM (modelo, tokens, ferramentas). Migrou para repositório próprio. | https://github.com/open-telemetry/semantic-conventions-genai |
| ⭐ | Ragas — métricas | 🐍 | https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/ |
| ➕ | LangSmith — Observability | Opcional: só se quiser uma plataforma pronta. Com OTel + Grafana você já cobre o entregável sem dependência proprietária. | https://docs.langchain.com/langsmith/observability |
| ➕ | LangSmith — Evaluation concepts | | https://docs.langchain.com/langsmith/evaluation-concepts |

---

## Competência 08 — DevOps, AIOps e observabilidade de infraestrutura (semanas 15–17)

**Vídeos (substituem as buscas do YouTube)**

| | Material | Link |
|---|---|---|
| ⭐ | TechWorld with Nana — Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours] (2020) | https://www.youtube.com/watch?v=X48VuDVv0do |
| ⭐ | TechWorld with Nana — Terraform explained in 15 mins | https://www.youtube.com/watch?v=l5k1ai_GBDE |
| ⭐ | TechWorld with Nana — GitHub Actions Tutorial: Basic Concepts and CI/CD Pipeline with Docker (2020) | https://www.youtube.com/watch?v=R8_veQiYBjI |

> Os vídeos são de 2020–2021. Os conceitos continuam válidos, mas confira comandos e versões na documentação oficial abaixo.

**Documentação oficial (páginas de início exatas)**

| | Material | Link |
|---|---|---|
| ⭐ | Kubernetes — Learn Kubernetes Basics (6 módulos com minikube) | https://kubernetes.io/docs/tutorials/kubernetes-basics/ |
| ⭐ | Terraform — Get started com Docker (não exige conta de nuvem) | https://developer.hashicorp.com/terraform/tutorials/docker-get-started |
| ⭐ | Argo CD — Getting started (v3.x) | https://argo-cd.readthedocs.io/en/stable/getting_started/ |
| ⭐ | Prometheus — First steps | https://prometheus.io/docs/introduction/first_steps/ |
| ⭐ | Grafana — Get started (v13) | https://grafana.com/docs/grafana/latest/fundamentals/getting-started/ |
| ⭐ | OpenTelemetry — JavaScript getting started | https://opentelemetry.io/docs/languages/js/getting-started/ |
| ⭐ | GitHub Docs — GitHub Actions | https://docs.github.com/en/actions |

> Sobre Helm: está no conteúdo, mas não tem atividade associada. Recomendo tirá-lo do escopo ou usá-lo só se o Argo CD exigir.

---

## Competência 09 — Fine-Tuning e processamento de dados (semana 18)

| | Material | Por quê | Link |
|---|---|---|---|
| ⭐ | Hugging Face — a smol course (post-training) | Curso curto e prático de SFT e LoRA, roda em GPU gratuita (Colab). 🐍 | https://huggingface.co/learn/smol-course |
| ⭐ | PEFT — LoRA (v0.22) | | https://huggingface.co/docs/peft/package_reference/lora |
| ➕ | Hugging Face — LLM Course, capítulo de fine-tuning | 🐍 | https://huggingface.co/learn/llm-course |
| ➕ | Transformers docs (v5) | Consulta, não leitura linear. | https://huggingface.co/docs/transformers/ |

*Trocado: `huggingface.co/learn` (índice com 13 cursos) pela página exata do curso.*
*Fine-tuning é o único módulo inevitavelmente em Python. Isso é aceitável: é um experimento isolado, não entra no projeto integrador.*

---

## Competência 10 — Segurança e governança (semana 19)

| | Material | Link |
|---|---|---|
| ⭐ | OWASP — Top 10 for LLM Applications 2025 | https://genai.owasp.org/llm-top-10/ |
| ⭐ | OWASP — Top 10 for Agentic Applications 2026 (dez/2025) | https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ |
| ⭐ | MCP — Security best practices | https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices |
| ⭐ | NIST AI RMF 1.0 (AI 100-1) — página | https://www.nist.gov/itl/ai-risk-management-framework |
| ⭐ | NIST AI 600-1 — Generative AI Profile (jul/2024) | https://doi.org/10.6028/NIST.AI.600-1 |
| ➕ | NIST AI RMF Playbook (ações sugeridas por função) | https://airc.nist.gov/airmf-resources/playbook/ |

> Ajuste no conteúdo do PDI: "Model Denial of Service" era o nome do item na lista de 2023. Na versão 2025 virou **LLM10: Unbounded Consumption**. Atualize o termo.

---

## Competência 11 — UX/UI e gestão com IA (semana 20)

| | Material | Link |
|---|---|---|
| ⭐ | Figma Learn — Get started | https://help.figma.com/hc/en-us/categories/360002051613-Get-started |
| ⭐ | MDN — JavaScript Guide (substitui W3Schools JS) | https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide |
| ⭐ | TypeScript Handbook (substitui W3Schools TS) | https://www.typescriptlang.org/docs/handbook/intro.html |

> Observação: JS/TS são pré-requisitos da semana 3 em diante, não da semana 20. Sugiro mover MDN e o TypeScript Handbook para uma seção "Pré-requisitos" no início do PDI.

---

## Links do PDI original que foram conferidos e estão OK

Karpathy, freeCodeCamp RAG, freeCodeCamp Prompt Engineering, Google MLCC, Gemini prompting, LangGraph JS overview/persistence, LangChain Academy, pgvector, MCP site, MCP TS SDK, Ragas, OWASP LLM Top 10, NIST AI RMF, Terraform tutorials, Kubernetes Basics, Argo CD, Prometheus, Grafana, OpenTelemetry, Hugging Face Learn/PEFT/Transformers, Figma Learn.

Redirecionando (funcionam, mas foram atualizados): os três links `platform.openai.com/docs/...` e `docs.smith.langchain.com`.

Não eram links válidos de conteúdo: as 4 buscas `youtube.com/results?...`.
