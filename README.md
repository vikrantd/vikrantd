# Hi, I'm Vikrant Dubey 👋

**Founder of [Mnemio AI](https://mnemio.ai).** I build AI agents, on-device speech models, and the infrastructure that runs them.

I've spent 10+ years taking products from idea to production across AI, fintech, and data platforms. Before founding Mnemio AI, I spent nearly four years at Resemble AI owning model serving and training infrastructure for production text-to-speech, used by 2M+ people. Along the way I've founded two companies, led engineering teams, and open-sourced tools that thousands of developers use.

---

## 🧠 What I'm building

### [Mnemio AI](https://mnemio.ai): an AI agent for everyone on your team *(founder)*

Every employee gets a personal agent that works across 1,500+ apps, learns how they work, and shares what matters with a company brain. Agents hand work to each other; people approve every action, and private notes stay private.

### 🤗 Open-source models on [Hugging Face](https://huggingface.co/VkrntD)

**[hindi-collections-call-checker](https://huggingface.co/VkrntD/hindi-collections-call-checker)**: listens to a recorded loan-recovery call in Hindi or Hinglish and writes a JSON compliance report, so lenders can screen every call against the RBI recovery-agent directions that take effect on 1 January 2027.

- Fine-tuned Google **Gemma 4 E2B** with LoRA on 3,300 labelled calls
- **96%** of 1,000 held-out calls sorted correctly; **96%** of violations caught, each with the agent's sentence as evidence
- 3.4 GB MLX model, **~2 s per call** on an Apple M5 Pro; no audio leaves the machine
- Also published as a [full-precision bf16 version](https://huggingface.co/VkrntD/hindi-collections-call-checker-bf16) · Apache-2.0

### 🔓 [TLDRGraph](https://github.com/vikrantd/TLDRGraph): code search and code graphs for coding agents *(open source · MIT · [PyPI](https://pypi.org/project/tldrgraph/))*

> *See the flow of your spaghetti code.*

Hybrid file search plus separate, readable flow graphs per feature, so humans and coding agents can find the right files without reading the whole repo.

- Fuses **SQLite FTS5 BM25** with **Model2Vec** static embeddings, Reciprocal Rank Fusion, and dependency-graph boosting
- **77.5% Recall@1** and **0.836 MRR** on 40 SWE-bench Lite tasks, using **~600 context tokens**
- Indexes 160+ files in under a second; finds files in **~1–8 ms**
- Works with Antigravity, Claude, Cursor, and other `AGENTS.md` agents; SHA-256 drift detection for incremental updates

```bash
pip install tldrgraph
```

---

## 🛠️ Products I've built and shipped

| Project | What it is | My role |
| --- | --- | --- |
| [**Krut AI**](https://krut.ai) | AI app builder: describe what you need in plain language and get a published full-stack app (frontend, backend, database), with isolated per-project environments, one-click publishing, and Razorpay billing | Built with a very small team |
| [**SkillMoksha AI**](https://skillmoksha.ai) | AI hiring engine: resume screening, AI screening calls, structured AI interviews, coding rounds, and evaluation reports, with real-time proctoring and AI-fraud detection | Architect (consulting) |
| **AI Paras** | Document intelligence platform for the Comptroller and Auditor General (CAG), Government of India | Consultant |
| [**GovernxONE**](https://governxone.com) | Enterprise AI governance operating system for EmergeAI Technologies: risk, compliance, monitoring, and approvals across the AI lifecycle | Architect (consulting) |
| **Laker.Cloud** | Commercial data lakehouse built on CueLake, with proprietary features for paying customers; **$50K** in revenue | Founder |
| [**CueLake**](https://github.com/cuebook/cuelake) | Open-source lakehouse for SQL-based ELT pipelines on Apache Iceberg and Spark SQL · Apache-2.0 · **290+ ⭐** | Led development at Cuebook |

### Earlier work

- **Resemble AI** (2022–2026): Python/FastAPI inference services with tier-aware routing across warm GPU pools serving multiple TTS model generations; **~25% lower serving cost**, **0.3 s lower latency**; voice training pipelines on Prefect Cloud
- **Cuebook** (2019–2021), Head of Engineering: cloud-native analytics app on Django, React, Elasticsearch, Druid, and Spark; CI/CD and review standards that cut production bugs by 50%
- **SigFig**, **Quaero**, **Spoyl** (acquired by Flipkart): front-end leadership, Kubernetes deployments, and shipping a web app from scratch in 3 months

---

## 🧰 Tech I work with

**AI / ML** &nbsp;`AI agents` · `LLMs` · `PyTorch` · `LoRA fine-tuning` · `Speech / TTS` · `MLX` · `Model serving` · `Latency optimization`

**Backend** &nbsp;`Python` · `FastAPI` · `Django` · `Ruby on Rails` · `Node` · `GraphQL`

**Frontend** &nbsp;`React` · `TypeScript` · `Angular`

**Data** &nbsp;`Spark` · `Apache Iceberg` · `Elasticsearch` · `Redis` · `Druid` · `Celery`

**Cloud & DevOps** &nbsp;`Docker` · `Kubernetes` · `Helm` · `AWS` · `GCP` · `Azure` · `CI/CD`

---

## 🤝 Connect

[![Mnemio AI](https://img.shields.io/badge/Mnemio_AI-mnemio.ai-111827)](https://mnemio.ai)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vikrantdubey-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vikrantdubey)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-VkrntD-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/VkrntD)
[![X](https://img.shields.io/badge/X-@VkrntD-000000?logo=x&logoColor=white)](https://x.com/VkrntD)
[![Email](https://img.shields.io/badge/Email-vikrantdubey94@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:vikrantdubey94@gmail.com)
&nbsp;📍 Bangalore, India

---

<sub>⭐ Building agents that need to find their way around a codebase? Try <a href="https://github.com/vikrantd/TLDRGraph">TLDRGraph</a>. Feedback and stars welcome.</sub>
