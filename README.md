<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/hero/v2/hero-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero/v2/hero-dark.webp">
  <img alt="CERBERUS // PUBLIC TERMINAL — José Ignacio Concha Araya, AI Engineer & Systems Architect" src="assets/hero/v2/hero-static.png" width="100%">
</picture>

**AI Engineer & Systems Architect**<br>
AI Engineer at Mallplaza · Co-founder & CTO at [Cerberus Soluciones](https://cerberus.cl)<br>
B.Sc. in Physics, Universidad de Chile · Santiago, Chile

`35+` production AI agents · `2.19B` rows used for forecasting · <!-- BEGIN:commits -->5.5k<!-- END:commits --> GitHub contributions/year

[**Portfolio** ▸ jose.cerberus.cl](https://jose.cerberus.cl) · [**CV** ▸ PDF](https://l0rdbarcsacs.github.io/cv/Jose_Ignacio_Concha_Araya_CV.pdf) · [**Company** ▸ cerberus.cl](https://cerberus.cl) · [**LinkedIn** ▸ jose-ignacio-concha-araya](https://www.linkedin.com/in/jose-ignacio-concha-araya/)

</div>

---

```console
$ whoami
```

At **Mallplaza**, I build AI tools for teams across **37 shopping centers in Chile, Peru and Colombia**.
I work on visitor forecasts, document review and the AI portal that teams use to query their data.
Since August 2026, I’ve also built geospatial models for 657 assets across four countries.

At **Cerberus Soluciones**, I work on a different question: what can a system establish from
the data it has? A portfolio valuation should flag a missing price. A regulatory answer should
point to a source the reviewer can open.

I started in computational physics, simulating quantum systems with CUDA. My thesis received
the Faculty of Sciences’ Best Final Project award. I still publish reproducible experiments in
[Qutrit Open Problems](https://github.com/l0rdbarcsacs/qutrit-open-problems).

---

## Selected systems

<table>
<tr><td width="50%" valign="top">

### Mallplaza · Footfall forecasts
I used LightGBM to forecast visitor counts across the 10th to 90th percentiles. The flagship
forecast reached **9.49% WAPE**. The false-alert rate fell **from 54% to 5.2%**.

`BigQuery` `LightGBM` `Python`

</td><td width="50%" valign="top">

### Mallplaza · AI portal
I led delivery after handoff, isolating agent services on Cloud Run. Moving analytics to Polars
cut median BI session latency under concurrent load **from 29.6 s to 57.7 ms**.

`Google ADK` `Cloud Run` `PostgreSQL 18` `Polars`

</td></tr>
<tr><td width="50%" valign="top">

### [Cerberus Prescience](https://jose.cerberus.cl/work/prescience/)
I built GPU inference and helped design the valuation API. Each price carries a timestamp and
status. A partial valuation lists the positions it excludes rather than counting them as zero.

`Python` `FastAPI` `TimescaleDB` `Chronos-2` `MCP`

</td><td width="50%" valign="top">

### [Cerberus Compliance](https://jose.cerberus.cl/work/compliance/)
I designed five specialist reviewers for Chilean financial regulation, then helped build a
copilot that checks citations and declines unsupported answers.
The [Python SDK](https://pypi.org/project/cerberus-compliance/) checks for API drift against OpenAPI.

`Python` `FastAPI` `pgvector` `Qdrant` `LangGraph`

</td></tr>
<tr><td width="50%" valign="top">

### [Market-State Engine](https://jose.cerberus.cl/work/market-state/)
Our prototype tracks **84 instruments**. A GPU-backed LSTM and statistical filters produce a
dashboard nowcast. The system does not generate trading signals or place orders.

`Rust` `burn-cuda` `SpacetimeDB` `Astro` `LSTM`

</td><td width="50%" valign="top">

### Mallplaza · Document review
I built six workflows for contracts, bids and CAD files. The construction auditor covers
**4,690 requirements** and passed all 20 evaluation cases without inventing a citation.

`Vertex AI` `Google Cloud` `Document AI`

</td></tr>
</table>

<details open>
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

## Live telemetry

<!-- BEGIN:stats -->
> Regenerated daily from the GitHub API, private repositories included in aggregate.
> **98.3% of my commits and pull requests land in private repositories** —
> 5,365 against 91 public, across 30 closed repos. The code stays closed, the volume does not.
<!-- END:stats -->

<div align="center">

<!-- BEGIN:contrib3d -->
<img src="assets/contrib/contrib-3d.svg" alt="Isometric 3D contribution matrix including private repositories" width="100%">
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

Long-form essays on AI governance, ontological auditing and infrastructure. Published in
Spanish at [jose.cerberus.cl](https://jose.cerberus.cl).

<!-- BEGIN:writing -->
- **[Mythos, Roko y la zona ciega: el test epistémico que le hice a HAL 9000-CS](https://jose.cerberus.cl/blog/mythos-roko-test-epistemico/)** · <sub>2026-05-06</sub>
- **[Autoresearch mar14: Cuando HAL Optimizó un GPT Mientras Dormías](https://jose.cerberus.cl/blog/autoresearch-experimento-mar14/)** · <sub>2026-03-14</sub>
- **[Génesis: Cuando las Máquinas Comenzaron a Hablarme](https://jose.cerberus.cl/blog/genesis-fascinacion-inteligencia-artificial/)** · <sub>2026-02-02</sub>
- **[La Emergencia Silenciosa: Por Qué Su IA Corporativa Necesita Auditoría Ontológica](https://jose.cerberus.cl/blog/auditoria-ontologica-ia-empresarial/)** · <sub>2025-07-17</sub>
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
<sub>Regenerated Dec 14, 2026, 8:20 a.m. · Santiago, Chile · every panel on this page is produced by a workflow in this repository</sub>
<!-- END:footer -->

</div>
