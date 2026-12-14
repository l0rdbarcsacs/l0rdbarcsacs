<div align="center">

<a href="https://jose.cerberus.cl">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hero/v2/hero-light.webp">
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero/v2/hero-dark.webp">
    <img alt="CERBERUS // PUBLIC TERMINAL — José Ignacio Concha Araya’s portfolio" src="assets/hero/v2/hero-static.png" width="100%">
  </picture>
</a>

**<!-- BEGIN:headline --><!-- END:headline -->**<br>
<!-- BEGIN:role-primary --><!-- END:role-primary --> · <!-- BEGIN:role-parallel --><!-- END:role-parallel --><br>
B.Sc. in Physics, Universidad de Chile · Santiago, Chile

[**Portfolio**](https://jose.cerberus.cl) · [**ATS CV (PDF)**](https://jose.cerberus.cl/cv/jose-concha-cv-en.pdf) · [**LinkedIn**](https://www.linkedin.com/in/jose-ignacio-concha-araya/)

</div>

**Featured case:** <!-- BEGIN:case-maia --><!-- END:case-maia -->. With Polars, median (p50) latency for concurrent BI sessions fell from **<!-- BEGIN:baseline-bi --><!-- END:baseline-bi --> to <!-- BEGIN:metric-bi --><!-- END:metric-bi -->**.
I led post-handoff delivery of Mallplaza’s enterprise AI portal and isolated agent services on Cloud Run.

---

```console
$ whoami
```

<!-- BEGIN:about -->
<!-- END:about -->

- **<!-- BEGIN:metric-agents --><!-- END:metric-agents --> production AI agents** shipped across my career.
- **<!-- BEGIN:metric-rows --><!-- END:metric-rows --> rows** used for footfall forecasting.
- **<!-- BEGIN:metric-malls --><!-- END:metric-malls --> shopping centers** in Mallplaza’s current footprint across Chile, Peru and Colombia.

<sub>Portfolio evidence reviewed <!-- BEGIN:reviewed --><!-- END:reviewed -->.</sub>

---

## Selected work

### <!-- BEGIN:case-forecasting --><!-- END:case-forecasting -->

I used LightGBM to forecast visitor counts across the 10th to 90th percentiles. The flagship forecast
reached **<!-- BEGIN:metric-wape --><!-- END:metric-wape --> WAPE**; the false-alert rate fell from **<!-- BEGIN:baseline-alerts --><!-- END:baseline-alerts --> to <!-- BEGIN:metric-alerts --><!-- END:metric-alerts -->**.

### <!-- BEGIN:case-compliance --><!-- END:case-compliance -->

I designed five specialist reviewers for Chilean financial regulation and helped build a copilot
that validates citations and declines unsupported answers. The [Python SDK](https://pypi.org/project/cerberus-compliance/)
checks for API drift against OpenAPI.

### <!-- BEGIN:case-prescience --><!-- END:case-prescience -->

I built GPU inference and helped design the valuation API. Each price carries a timestamp and
status. A partial valuation lists the positions it excludes rather than treating missing prices as zero.

## Engineering

- **<!-- BEGIN:case-document-ai --><!-- END:case-document-ai -->** — six document workflows for contracts, bids and CAD files.
- **<!-- BEGIN:case-serverless-gpu --><!-- END:case-serverless-gpu -->** — a scale-to-zero ComfyUI deployment on Cloud Run GPU with a measured **<!-- BEGIN:metric-gpu --><!-- END:metric-gpu -->** cold start.
- **<!-- BEGIN:case-market-state --><!-- END:case-market-state -->** — a Rust, CUDA and SpacetimeDB prototype that nowcasts market conditions without trading signals or order execution.
- **Geospatial modeling** — retail-asset valuation modeling with H3 and PostGIS reached **<!-- BEGIN:metric-correlation --><!-- END:metric-correlation --> Pearson correlation** in a sales benchmark.

<details>
<summary><b>Architecture — Market-State Engine</b></summary>

```mermaid
flowchart LR
  S["Scraper · Rust<br/>84 instruments"] --> DB[("SpacetimeDB<br/>WASM module<br/>14 tables · 14 reducers")]
  DB --> I["Inference · Rust<br/>burn-cuda"]
  I --> M1["LSTM<br/>2-layer, h=512"]
  I --> M2["Kalman filter"]
  I --> M3["Ornstein-Uhlenbeck"]
  I --> M4["Heuristic ensemble"]
  M1 & M2 & M3 & M4 --> C{"Auto-calibration<br/>60s eval / 30s recalibrate"}
  C --> DB
  DB --> F["Astro 5 + React 19<br/>real-time dashboard"]
```

</details>

<details>
<summary><b>Architecture — Compliance review pipeline</b></summary>

```mermaid
flowchart TD
  A["API Gateway · FastAPI + JWT"] --> O["Orchestrator · LangGraph + Celery"]
  O --> V1["Capital ratios verifier"]
  O --> V2["Cybersecurity verifier"]
  O --> V3["FinTech law verifier"]
  O --> V4["Operational risk verifier"]
  O --> V5["Reporting verifier"]
  V1 & V2 & V3 & V4 & V5 --> B["Amazon Bedrock<br/>Claude + Titan Embeddings"]
  O --> Q[("Qdrant<br/>semantic search")]
  O --> P[("PostgreSQL 15")]
  O --> S3[("MinIO S3")]
  O --> R[("Redis")]
```

</details>

---

## Research & computational physics

My <!-- BEGIN:case-cuda-thesis --><!-- END:case-cuda-thesis --> simulated quantum systems on classical hardware
and received the Faculty of Sciences’ Best Final Project award at Universidad de Chile.
See <!-- BEGIN:case-qutrit --><!-- END:case-qutrit --> for reproducible experiments
in qutrit-state geometry and quantum information.

## Work with Cerberus Soluciones

For AI systems, data platforms or infrastructure projects, see
[services](https://cerberus.cl/servicios/) and [case studies](https://cerberus.cl/casos/),
or [contact the company](https://cerberus.cl/contacto/) at [contacto@cerberus.cl](mailto:contacto@cerberus.cl).
For hiring, reach me on [LinkedIn](https://www.linkedin.com/in/jose-ignacio-concha-araya/) or
[download my CV](https://jose.cerberus.cl/cv/jose-concha-cv-en.pdf).

---

## Live telemetry

GitHub contributions in the past year: <!-- BEGIN:commits --><!-- END:commits -->

<!-- BEGIN:stats -->
<!-- END:stats -->

<div align="center">

<!-- BEGIN:contrib3d -->
<!-- END:contrib3d -->

<img src="assets/panels/languages.svg" alt="Language distribution across owned repositories, log-scaled, vendored third-party source excluded" width="100%">

</div>

---

## The rig

I use these machines for local development, model serving and GPU experiments.

| Node | Spec | Role |
|---|---|---|
| **CERBERUS-MAINFRAME** | Ryzen 7 7700 · RTX 3070 8 GB · 32 GB DDR5-6400 · 4 TB NVMe · Arch Linux + Hyprland | ML training, GPU inference, daily driver |
| **CERBERUS-HPC** | IBM X6 3850 · 48 vCPU · 512 GB RAM | Local LLM cluster — vLLM + RAG + hybrid web search |
| **CERBERUS-MOBILE** | ThinkPad T14 · i7-1165G7 · 32 GB · Arch Linux | Remote development |

`CUDA 13/12.x` `cuDNN` `eBPF` `ZFS` `SLURM` `Kubernetes` `Docker Swarm` `Terraform` `Ansible`

---

## Writing

Essays on AI governance, model training and infrastructure, with English summaries of
Spanish articles in the [writing archive](https://jose.cerberus.cl/?plain=1#blog-h).

<!-- BEGIN:writing -->
<!-- END:writing -->

---

<div align="center">

### Enter the mainframe

**[▸ l0rdbarcsacs.github.io](https://l0rdbarcsacs.github.io)** — this account rendered in WebGL:
the contribution calendar extruded into a city, the language distribution, and the systems
above in orbit. Static by construction, data baked from the API at deploy time.
[Source](https://github.com/l0rdbarcsacs/l0rdbarcsacs.github.io).

**[▸ jose.cerberus.cl](https://jose.cerberus.cl)** — my portfolio on an interactive IBM PC,
with a CRT desktop, a 3D desk view and a [plain-text edition](https://jose.cerberus.cl/?plain=1).

<!-- BEGIN:footer -->
<!-- END:footer -->

</div>
