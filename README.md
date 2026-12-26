# Hello 👋 I'm Pavel Chowdhury

<div align="center">
  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/pavel-chowdhury)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pavelchowdhury99)
[![Website](https://img.shields.io/website?style=for-the-badge&url=https%3A%2F%2Fpavel-chowdhury.vercel.app%2F)](https://pavel-chowdhury.vercel.app/)
[![Location](https://img.shields.io/badge/Bangalore-India-orange?style=for-the-badge&logo=google-maps&logoColor=white)](https://maps.app.goo.gl/GfZDuqRdA9NXXAFg6)

</div>

## 🚀 About Me

I'm a **Senior Data & AI Platform Engineer** with **6+ years of experience** scaling real-time streaming platforms, cloud lakehouses, and enterprise Generative AI infrastructure. Currently working on core data and AI platform capabilities at Maersk, with earlier experience across Walmart Global Tech, FairMoney, and Unacademy.

<!-- Currently building mission-critical data and AI platforms at **Maersk**, with prior impact across **Walmart Global Tech**, **FairMoney**, and **Unacademy**. -->

<!-- **Highlights & Impact:**
- ⚡ **Real-Time at Scale:** Architected sub-second streaming ingestion & serving layers powering 99% global shipment tracking.
- 🧠 **Enterprise GenAI & Agents:** Spearheaded AI platform adoption across **30+ engineering teams**, deploying production MCP servers and LangGraph agents that deflected 30% of support queries and slashed on-call workload by 70%.
- 🏗️ **Multi-Tenant Platform Engineering:** Core maintainer of central data platforms supporting **100+ products**, custom Kubernetes Operators/CRDs, and Write-Audit-Publish (WAP) lakehouse governance.
- 💰 **FinOps & Cost Engineering:** Delivered **\$2M+ in annualized cloud savings** and recovered **€1.5M in financial discrepancies** through automated reconciliation and compute optimization. -->

---


## 🌐 Upstream Open Source Contributions

### ☄️ [Apache DataFusion Comet](https://github.com/apache/datafusion-comet)
- **([PR #7946](https://github.com/apache/datafusion-comet/pull/7946)):** Enabled native Rust-accelerated Delta Lake scans for Azure ADLS Gen2 (abfs:// / abfss://) workloads, unlocking faster query execution and lower Spark compute costs by eliminating JVM reader fallbacks while enforcing single-container authority safety (`Scala`, `Apache Spark`, `Delta Lake`, `ADLS`).

## 🏗️ Featured Open Source & Architecture Projects

### 🛡️ [kube-finops-guard](https://github.com/pavelchowdhury99/kube-finops-guard)
*Kubernetes-native FinOps & chargeback engine with self-healing budget guardrails for multi-tenant Data & AI platforms.*
- **Zero-Trust Attribution & Unit Economics:** Enforces tenant attribution via Kubernetes `ValidatingAdmissionPolicy` (CEL) and computes `cost_per_million_rows_usd` using stateless DuckDB over S3 Parquet.
- **Self-Healing Budget Guardrails:** Custom `TenantBudgetPolicy` operator (Kopf) that dynamically downgrades LLM routing (`gpt-4o` → `gpt-4o-mini`) at 80% spend, throttles non-SLA workloads at 100%, and auto-restores baselines upon budget recovery.
- **AI Cost Copilot:** Built a **FastMCP** server and **Streamlit** simulator to detect Apache Iceberg small-file penalties and forecast tenant spend directly from AI assistants.
- **Tech:** `Python` `Kubernetes Operators (Kopf)` `DuckDB` `Apache Iceberg` `FastMCP` `Streamlit`

### ⚡ [spark-stateful-autoscaler](https://github.com/pavelchowdhury99/spark-stateful-autoscaler)
*State-aware Kubernetes autoscaler for Apache Spark 4.1+ Structured Streaming (`transformWithState` + RocksDB).*
- **Zero-Downtime State Scaling:** Scales executors dynamically without application restarts or costly checkpoint rebuilds via driver-native `requestExecutors` / `killExecutors`.
- **Multi-Signal Intelligence:** Combines 4 telemetry signals (batch duration ratio, Kafka consumer lag, RocksDB commit latency, and executor CPU) alongside `shuffle.partitions` ceiling caps to eliminate idle compute.
- **Tech:** `Apache Spark 4.1+` `RocksDB` `Apache Kafka` `Kubernetes Operators (Kopf)` `Prometheus`

### 🦀 [delta-pulse](https://github.com/pavelchowdhury99/delta-pulse)
*Zero-JVM, event-driven Delta Lake small-file compaction & lakehouse maintenance daemon for Kubernetes.*
- **Sub-Second Rust Execution:** Compacts fragmented streaming partitions in-process via native delta-rs inside a lightweight pod (256Mi–1Gi RAM), eliminating expensive JVM Spark clusters and cold starts.
- **Incremental Log Tailing & Smart Tiering:** Tracks _delta_log commits in O(Δ commits) with zero full-bucket LIST scans, using hot/warm partition cooldowns, adaptive target sizing, and crash-resilient state snapshots to avoid OCC conflicts.
- **Tech:** Delta Lake, `delta-rs` (Rust), Python 3.11+, FastAPI, Kubernetes (KinD), S3 / MinIO, Prometheus

---

## 🛠️ Tech Arsenal

```python
pavel = {
    "languages": ["Python", "Scala", "Java", "SQL", "JavaScript"],
    "streaming_&_data_eng": [
        "Apache Spark (Structured Streaming)",
        "Apache Flink",
        "Apache Kafka",
        "Airflow",
        "dbt",
        "Presto/Trino",
        "Dremio",
        "Polars",
        "Dask",
    ],
    "lakehouses_&_formats": [
        "Apache Iceberg",
        "Delta Lake",
        "Apache Hudi",
        "Apache Paimon",
        "Nessie",
    ],
    "ai_ml_&_agents": [
        "LangGraph",
        "LangChain",
        "Model Context Protocol (MCP / FastMCP)",
        "LightRAG",
        "MLflow",
        "DeepEval",
        "PyTorch",
        "TensorFlow",
    ],
    "databases_&_engines": [
        "PostgreSQL",
        "AlloyDB",
        "MongoDB",
        "DynamoDB",
        "Snowflake",
        "BigQuery",
        "Redshift",
        "DuckDB",
        "RocksDB",
    ],
    "cloud_&_platform": {
        "kubernetes": [
            "Custom Operators & CRDs (Kopf)",
            "CEL Admission Policies",
            "Docker",
            "Terraform",
        ],
        "aws": ["S3", "EMR", "Glue", "Lambda", "Athena", "Redshift", "Bedrock"],
        "gcp": ["BigQuery", "Dataproc", "Dataflow", "Composer", "BigLake", "Vertex AI"],
        "azure": ["ADLS", "ADF", "Azure AI Foundry"],
        "platforms": ["Databricks", "GitHub Actions", "FastAPI", "Streamlit"],
    },
}
```

---

## 🌟 Engineering Philosophy

- **Automation First:** From self-healing K8s operators to automated DLQ replay frameworks, eliminate toil by design.
- **AI in Production:** Focus on evaluation guardrails (DeepEval), observability (MLflow), and agentic orchestration (LangGraph, MCP) over fragile demos.
- **Cost-Conscious Architecture:** Treat FinOps as a first-class engineering metric—fast, reliable, and unit-cost optimized.
- **Real-Time by Default:** Stateful streaming, sub-second serving, and immediate feedback loops.

---

## 🏆 Knowledge Sharing

- 🎥 **[Technical Course Playlist on YouTube](https://youtube.com/playlist?list=PL_oCQb8en1Gs0wkpC-Hs1C_z6jJZZ1L30&feature=shared):** Freelance Technical Educator for **Naukri Learning (Shiksha)**, delivering industry data engineering courses with **200K+ learner views**.

---


## 📫 Let's Connect!

- 💼 **Open to:** Technical discussions, open-source collaborations, and architectural deep-dives in Data Platforms, Stateful Streaming, FinOps, and Agentic AI.
- 💬 **Reach out:** [LinkedIn](https://www.linkedin.com/in/pavel-chowdhury)

<!-- sync check: 2026-12-26 #2 -->
