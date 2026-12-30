### Noah Davidson (`@VelumSpiritus`)
**Applied AI Evaluation & Research Systems Engineer · M.S. Applied Anthropology**  
Fort Worth, TX · [arkrising.org/vault](https://arkrising.org/vault/) · [LinkedIn](https://www.linkedin.com/in/noah-davidson-881043230) · [Apify](https://apify.com/equ1n0x)

I build **deterministic, zero-LLM evaluation and structural telemetry systems**—bridging socio-cultural and linguistic methodology (codebook design, closed-class discourse analysis, inter-rater reliability) with Python, Rust, and serverless cloud infrastructure to make automated reasoning auditable and grounded in source evidence.

---

### Core Systems & Open-Source Tooling

* **[reledger](https://github.com/VelumSpiritus/reledger)** — *Zero-training structural discovery & reasoning-drift telemetry (Python / Rust)*  
  Projects closed-class grammatical scaffolding and time-series signals onto an 8-channel flat torus (T²) for unsupervised regime and genre clustering via Jensen-Shannon divergence. Includes automated Cohen's κ stability checks and adversarial boundary ("witness") detection to flag ambiguous classifications and agentic reasoning drift without verifier-model latency.
* **[thematic-reliability](https://github.com/VelumSpiritus/thematic-reliability)** — *Longitudinal coding agreement & drift auditing (Python)*  
  Tracks inter-coder and model classification stability across repeated runs, flagging category overuse, omission, and drift with automated regression checks for shifting calibration panels.
* **[torus-projector](https://github.com/VelumSpiritus/torus-projector)** — *Geometric time-series feature extraction (PyTorch)*  
  Maps multivariate sequential data onto a 2D flat torus using Real Fast Fourier Transforms (`rfft2`) to capture winding numbers, structural coprimality, and learnable polar projections.
* **[Quartz-Piezo-Circuit](https://github.com/VelumSpiritus/Quartz-Piezo-Circuit)** — *Empirical hardware verification & evidence separation*  
  Circuit simulations, original oscilloscope captures, and structured evidence logs separating raw physical measurements from model interpretation.

---

### Production & Applied Work

* **Evidence-Quoted Text Coder (Apify Actor & MCP Server):** Published a containerized, zero-weight qualitative coding tool on [Apify](https://apify.com/equ1n0x) that binds user-defined labels to verbatim source quotes, enforces two-reading consensus, and outputs explicit boundary residuals or `no-quote-held` fallbacks instead of guessing.
* **ARKrising Workbench & AWS Serverless Suite:** Architected and deployed five analysis tools on AWS Lambda (submitted for AWS Marketplace public review) alongside a hosted research workbench featuring source-passage traceability, human-in-the-loop review controls, and ordered execution receipts.
* **Enterprise Extraction & Codebook Pipelines:** Designed a 300+ line production API schema connecting automated search, crawling, and weighted qualitative scoring for Fortune 500 consulting workflows.

---

### Stack & Methodology
* **Languages & Compute:** Python (`NumPy`, `PyTorch`), Rust, R, SQL, TypeScript / React
* **Evaluation & Auditing:** Verbatim quote binding, Cohen's κ, Krippendorff's α, closed-class cognitive semantics, longitudinal regression checks, source-linked provenance
* **Infrastructure:** MCP Servers, Apify Actors, AWS Lambda, IAM, Docker, Linux, REST / JSON Schema, Git

---

### Applications

Because classification relies solely on closed-class grammatical structure and signal geometry rather than neural embeddings or domain labels, the engine runs locally without training data, GPUs, or external API calls:

* **Reasoning-drift & hallucination telemetry:** Tracks shifts in closed-class epistemic scaffolding (modals, deictic pointers, causal connectives) alongside token or tool-loop telemetry across sliding windows, flagging structural cadence changes for downstream span verification.
* **Air-gapped & privacy-sensitive document triage:** Separates mixed, unlabeled archives (contracts, clinical notes, transcripts, logs) by structural form prior to semantic extraction, keeping sensitive text on local hardware.
* **Auditable evaluation & regime detection:** Pairs unsupervised Jensen-Shannon clustering with perturbed-rerun Cohen's κ stability checks and boundary-witness detection so ambiguous cases are surfaced explicitly rather than silently assigned.
