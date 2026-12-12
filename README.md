<div align="center">

# Kishor Kumar Paroi

**Principal AI Systems Architect &bull; Forward-Deployed AI Engineer &bull; Founder @ [OmniChannel AI Solutions](https://aisoln.biz)**

*4+ years building production Voice AI, multi-agent systems, lakehouse data pipelines, and low-latency distributed backends.*

[Portfolio](https://kishor.tech) &middot;
[1-Page Resume](https://kishor.tech/resume.pdf) &middot;
[2-Page Technical CV](https://kishor.tech/resume_single_column.pdf) &middot;
[Certificates (34)](https://certificate.kishor.tech) &middot;
[LinkedIn](https://linkedin.com/in/kishor-kumar-paroi-b06344166) &middot;
[X (@Mr_paroi)](https://x.com/Mr_paroi) &middot;
[Book 15m Call](https://calendly.com/kishor-ruet-cse/15min) &middot;
[`kishor.ruet.cse@gmail.com`](mailto:kishor.ruet.cse@gmail.com)

</div>

---

## Products Built

| Product | Description &amp; Architecture | Traction &amp; Metrics | Links |
| :--- | :--- | :--- | :--- |
| **OmniVoice.chat** | Multi-tenant B2B SaaS omnichannel AI voice &amp; chat receptionist across PSTN, WebRTC, WhatsApp, SMS, Instagram, Facebook, LinkedIn (`Unipile`), X, TikTok, Telegram, Gmail, Slack, and GoHighLevel. Built with `Vapi`, `Deepgram Nova-2`, `Cartesia Sonic`, `FastAPI`, `React 19`, `Neon Postgres`, `Clerk` RBAC, `Qdrant` Hybrid RAG (`Agent Brain`), `Composio v3.1`, `BYOM` (`Antigravity` / `Codex` / `Claude` / `OpenRouter`), `Stripe` / `US ACH`, and atomic 2-way `Google Calendar v3` locking. | **10 paid business users** &middot; `<500ms` voice turn latency &middot; zero double-bookings | [omnivoice.chat](https://omnivoice.chat) &middot; [aisoln.biz](https://aisoln.biz) &middot; [GitHub](https://github.com/KishorKumarParoi/omnichannel-voice-chat-ai-receptionist) |
| **KoomAI** | Cross-platform async video &amp; screen recording SaaS spanning an `Electron.js` (`NVENC`) desktop app, `Chrome MV3` extension, `Next.js` web app, `Express` API, `Stripe` billing, and `AWS` CI/CD + `CloudFront` CDN. | **31 active users** &middot; **~$500 revenue** &middot; **1,000+ video minutes** &middot; `<120ms` 60 FPS WebRTC | [koom.kishor.tech](https://koom.kishor.tech) &middot; [Web Repo](https://github.com/KishorKumarParoi/Koom-AI) &middot; [Desktop Repo](https://github.com/KishorKumarParoi/Koom-ai-desktop) |
| **Nimbus Voice Suite** | 5 live `LiveKit` WebRTC voice agents paired with a Voice Latency Lab benchmarking `FAISS` RAG vs. direct-context injection. | **5 live agents** &middot; `<400ms` WebRTC voice latency | [nimbus.kishor.tech](https://nimbus.kishor.tech) &middot; [GitHub](https://github.com/KishorKumarParoi/voice-ai-agent-lab) |
| **kishor.tech Ecosystem** | Interactive engineering &amp; portfolio surfaces: macOS desktop OS (`macos.kishor.tech`), 3D WebGL (`3d.kishor.tech`), cyber telemetry cockpit (`hacker.kishor.tech`), and architecture deck (`pptx.kishor.tech`). | Live visitor &amp; GitHub telemetry APIs | [kishor.tech](https://kishor.tech) &middot; [macOS](https://macos.kishor.tech) &middot; [3D](https://3d.kishor.tech) &middot; [Cockpit](https://hacker.kishor.tech) |

---

## Experience

| Role &amp; Organization | Engineering Scope | Measured Outcome |
| :--- | :--- | :--- |
| **Founder &amp; AI Systems Architect**<br>[OmniChannel AI Solutions Ltd](https://aisoln.biz) | Architected and shipped [OmniVoice.chat](https://omnivoice.chat) end-to-end: sub-500ms telephony/WebRTC orchestration, multi-tenant Neon Postgres + Clerk RBAC, 10+ channel unified social inbox (`Composio v3.1` + `Unipile`), `Qdrant` Agent Brain, and BYOM multi-model runtime. | **10 paid business users**, `<500ms` voice turns, zero double-bookings |
| **Forward Deployed AI Engineer (FDE)**<br>phi0.ai *(Europe, Remote)* | Built 5 concurrent `LangGraph` tool-calling agents, governed Hybrid RAG (`HNSW + BM25 + FlashRank/Cohere`), `NVIDIA NeMo Guardrails`, and Kubernetes canary SLOs. | **`99.4%`** eval completion, **`-46%`** hallucinations, **`<35ms`** semantic cache, **`4x`** faster onboarding |
| **Data &amp; AI Systems Intern**<br>Samsung AI Core / Care Health | Built `AWS S3 / EMR / Athena / PySpark` DataOps pipelines, `H100 FlashAttention-2` inference, and `Kinesis / OpenTelemetry` claim anomaly detection. | **`-34%`** FinOps run cost, **`3.8x`** LLM throughput, **`-52%`** false positives |
| **Founder &amp; Principal Architect**<br>[KoomAI](https://koom.kishor.tech) | Engineered unified desktop (`Electron.js`), browser (`Chrome MV3`), web (`Next.js`), and `AWS CloudFront` video pipeline with `Stripe` monetization. | **31 active users**, **~$500 earned**, **1,000+ video minutes** |
| **Senior Full Stack Engineer**<br>kepi.ai *(3 yrs 9 mos)* | Executed zero-downtime microservices migration to `AWS EKS`, LLM backend services, `Istio mTLS`, and fine-grained RBAC. | **`3x`** throughput, **`-48%`** p95 latency, **`99.99%`** availability SLO, **`-38%`** egress cost |

---

## Open-Source &amp; Systems Engineering

| Project | Technical Architecture &amp; Benchmarks | Code |
| :--- | :--- | :--- |
| **Zero-Trust AI Security &amp; RAG** | `NeMo Guardrails` + WAF (`95%+` PyRIT injection block), `<50ms` semantic cache (`-42%` LLM spend), `FastMCP` HITL gates, and `RAGAS` evaluation. | [AI_Security_Production_App](https://github.com/KishorKumarParoi/AI_Security_Production_App) |
| **Zomato 35M-Row Lakehouse** | `Snowflake` + `PySpark` Delta Lake (`-42%` compute), `Debezium` WAL CDC &rarr; `<5ms` `Redis Feast` feature store, `RPO <60s`. | [zomato-analysis](https://github.com/KishorKumarParoi/zomato-analysis) |
| **Nexus-AI Multi-Cloud Mesh** | `AWS` / `GCP` / `Azure` lakehouse (`18M+` events at `<250ms`), `Go 1.22` + `FastAPI` + `Next.js 16` SSE + `Terraform` IaC. | [Nexus_AI](https://github.com/KishorKumarParoi/Nexus_AI) |
| **Rust SIMD &amp; Multi-LoRA vLLM** | `<0.5ms` `Rust` SIMD vector scoring (`50x` speedup, `NDCG@10=0.94`) + 4-bit AWQ `vLLM` Multi-LoRA serving (`-68%` GPU memory). | [Hybrid-Anime-Recommender](https://github.com/KishorKumarParoi/Hybrid-Anime-Recommender) |
| **CUDA FlashAttention &amp; 4D Trainer** | From-scratch `CUDA` Split-KV attention kernel (`8x` faster decode, `39` tests) + `LLaMA-3` 4D distributed trainer (`49.07%` MFU). | [cuda-attention-kernel](https://github.com/KishorKumarParoi/cuda-attention-kernel) &middot; [distributed-llm-training](https://github.com/KishorKumarParoi/distributed-llm-training) |

---

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Voice AI &amp; LLMOps** | `Vapi`, `LiveKit WebRTC`, `Deepgram Nova-2`, `Cartesia Sonic`, `ElevenLabs`, `Whisper`, `Composio v3.1`, `OpenRouter`, `Unipile`, `vLLM Multi-LoRA`, `CUDA FlashAttention-2/3`, `DeepSpeed ZeRO-3`, `LangGraph`, `FastMCP`, `Hybrid RAG (BM25 + HNSW + FlashRank/Cohere)`, `RAGAS`, `LangSmith / LangFuse` |
| **AI Governance &amp; Security** | `Databricks Unity Catalog (RBAC/RLS)`, `Databricks AI Gateway`, `NVIDIA NeMo Guardrails`, `Microsoft PyRIT`, `BotShield WAF`, `Istio mTLS`, `OAuth2 / OIDC`, `PostgreSQL RLS`, `AWS KMS`, `HMAC-SHA256`, `SOC 2 / ISO 27001 / NIST AI RMF` |
| **Data &amp; Lakehouse** | `PySpark`, `Databricks`, `Snowflake`, `BigQuery`, `Delta Lake`, `Apache Iceberg`, `Google Dataflow (Beam)`, `dbt Core (SCD-2)`, `Apache Kafka`, `Debezium WAL CDC`, `Airflow`, `Feast Redis`, `DuckDB`, `Qdrant`, `Neon Postgres` |
| **Cloud &amp; DevSecOps** | `AWS (EKS, EMR, SageMaker, CloudFront, S3)`, `GCP (GKE, Vertex AI, BigQuery)`, `Azure (ADF, Synapse, ADLS)`, `Kubernetes`, `Terraform`, `ArgoCD`, `KServe`, `MLflow`, `Trivy`, `Prometheus / Grafana / OpenTelemetry` |
| **Languages &amp; App Stack** | `Python 3.12 (FastAPI)`, `Go 1.24 (Gin)`, `Rust 1.85 (Actix, SIMD)`, `C++ / CUDA C`, `TypeScript`, `Next.js 16`, `React 19`, `Electron.js (NVENC)`, `Chrome MV3`, `Three.js / GSAP`, `WebRTC` |

---

## Education, Algorithms &amp; Credentials

- **Education:** B.Sc. in Computer Science &amp; Engineering (CSE), **RUET**
- **Competitive Programming:** **ICPC Regionalist** &middot; **Codeforces Blue** (`Rank 232 Div-2`) &middot; **5-Star CodeChef** &middot; **Meta Hacker Cup Round 3** &middot; **2,000+ DSA problems solved**
- **Hackathons:** **1st Place**, Technobeast AI Agents Hackathon (`Qdrant` negative embeddings &amp; trajectory matching) &middot; **7th Place**, AI Security Hackathon (`97.2%` prompt-injection block at `<30ms`)
- **Verified Certifications ([certificate.kishor.tech](https://certificate.kishor.tech)):** 34 courses (`1,172.5h` total) including AI Security, Guardrails &amp; Gateways (`82h`, `UC-94de281b`), Big Data Engineering on GCP &amp; Azure (`74h`, `UC-93b7fd6f`), GCP K8s MLOps (`54.5h`, `UC-a00d9c6f`), Full-Stack AI DevOps (`40h`, `UC-beb313fa`), GCP Cloud Architect (`33.5h`, `UC-900276eb`), and AI FDE Architect (`21.5h`, `UC-43d06745`).

---

## GitHub Stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=KishorKumarParoi&theme=tokyonight&v=20261212" alt="GitHub Stats" width="49%" />
  <a href="https://macos.kishor.tech/api/github-streak?user=KishorKumarParoi&format=json">
    <img src="https://macos.kishor.tech/api/github-streak?user=KishorKumarParoi&v=20261212" alt="Live GitHub Commit Streak" width="49%" />
  </a>
</div>
<br/>
<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=KishorKumarParoi&theme=tokyonight&v=20261212" alt="Top Languages by Commit" width="49%" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=KishorKumarParoi&theme=tokyonight&v=20261212" alt="Top Languages by Repo" width="49%" />
</div>
