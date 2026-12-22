<div align="center">

<img src="assets/header.png" alt="Legion Cunningham — Software Developer" width="100%">

<p>
  <a href="https://portfolio-cqls.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/legion-cunningham-48bb55348/">LinkedIn</a> ·
  <a href="mailto:legioncunningham@gmail.com">Email</a> ·
  <a href="https://github.com/Legionaka?tab=repositories">Repositories</a>
</p>

**Software Developer · Backend & Full-Stack Engineering**

*Building practical software with Python, TypeScript and PostgreSQL.*

<sub>Johannesburg, South Africa · Open to software development internships and junior roles</sub>

</div>

<img src="assets/section-about.png" alt="About" width="100%">

## About

I'm Legion Cunningham, an IT Programming student at UniCollege (expected graduation: **April 2027**) focused on backend engineering and full-stack application development.

I build software around real workflows: monitoring services and incidents, retail operations, vulnerability intelligence and data-driven research. I enjoy working across the application stack, with particular interest in API design, data integrity, access control, background processing and automated testing.

My approach is to make systems understandable and verifiable: document trade-offs, test important behaviour, expose limitations and avoid claiming more than the evidence supports.

- **Education:** IT Programming, UniCollege
- **Certifications:** Seven Certiport IT Specialist certifications
- **Location:** Johannesburg, South Africa
- **Seeking:** Software development internships and junior developer opportunities

## Selected engineering work

<img src="assets/section-featured-projects.png" alt="Selected engineering work" width="100%">

### VulnWatch — Vulnerability Intelligence

<a href="https://github.com/Legionaka/vuln_checker"><img src="https://img.shields.io/badge/Repository-Public-238636?style=flat-square&logo=github&logoColor=white" alt="Public repository"></a>
<a href="https://github.com/Legionaka/vuln_checker/blob/main/STAGE4_REPORT.md"><img src="https://img.shields.io/badge/Engineering%20report-Stage%204-30363d?style=flat-square" alt="Stage 4 engineering report"></a>

A vulnerability-intelligence application that brings CVE records, advisory evidence, patch context and observed threat signals into a searchable interface. Verification levels are determined by documented rules and source evidence, not by an AI-generated verdict.

- **Backend:** FastAPI, PostgreSQL, Redis and Celery workers for ingestion and enrichment.
- **Frontend:** Next.js and React, with feed, CVE detail, source-health, changelog and live-observation views.
- **Data engineering:** source-aware ingestion, deduplication, freshness metadata and background backfill workflows.
- **Responsible presentation:** evidence trails and source context; geographic observations are not presented as attribution.

<img src="https://raw.githubusercontent.com/Legionaka/vuln_checker/main/docs/screenshots/feed-1280.png" alt="VulnWatch vulnerability intelligence feed at desktop width" width="100%">

**Verification note:** the Stage 4 report records 97 backend tests, 22 frontend unit tests and 18 Playwright browser tests passing, plus zero reported axe violations across the documented pages and viewport sizes. A later source-freshness follow-up records a focused frontend test attempt that stalled before returning a result. Treat these as recorded validation snapshots, not proof that the current HEAD has a fully green CI run or that the application is deployed.

**[Explore the public repository](https://github.com/Legionaka/vuln_checker)** · **[Read the engineering report](https://github.com/Legionaka/vuln_checker/blob/main/STAGE4_REPORT.md)**

---

### TrueMarket — Retail POS & Store Operations

<a href="https://github.com/Legionaka/pos-system"><img src="https://img.shields.io/badge/Repository-Public-238636?style=flat-square&logo=github&logoColor=white" alt="Public repository"></a>
<a href="https://pos-system-kappa-nine.vercel.app/demo"><img src="https://img.shields.io/badge/Live%20demo-Open-238636?style=flat-square" alt="Open live demo"></a>

A point-of-sale and store-operations application designed around the workflows of a South African shop. It brings checkout, inventory, staff operations and reporting into role-specific workspaces.

- **Checkout:** product search, barcode-scanner workflows, held carts, receipt handling, cash/card/EFT/QR payment recording and ZAR/VAT support.
- **Inventory:** product catalogue, deliveries, purchase orders, stock adjustments and reviewed stock counts.
- **Operations:** separate Cashier, Manager, Owner and Dev workspaces, with access enforced through Supabase Row Level Security.
- **Reliability:** an offline sale queue that synchronises when connectivity returns.

<img src="https://raw.githubusercontent.com/Legionaka/pos-system/master/docs/screenshots/cashier-point-of-sale.webp" alt="TrueMarket cashier point-of-sale workspace" width="100%">

**Stack:** Next.js 16, React 19, TypeScript, Supabase, PostgreSQL, Tailwind CSS 4 and Zod.

**[Explore the public repository](https://github.com/Legionaka/pos-system)** · **[Try the demo](https://pos-system-kappa-nine.vercel.app/demo)**

---

### OGNIVAR Monitor — Application Reliability

**Private source repository · public technical overview below**

An application-reliability backend for registering HTTP/HTTPS services, scheduling health checks, recording availability history and managing incidents.

- **Monitoring:** scheduled and manual checks processed by a separate worker.
- **Incident lifecycle:** failure detection, deduplication, acknowledgement, recovery and event history.
- **Multi-tenancy:** organisation memberships, role-based permissions and tenant-scoped API keys.
- **Security engineering:** Argon2id password hashing, hashed credentials, audit history and validated outbound monitoring targets.
- **Engineering quality:** PostgreSQL-backed jobs, Alembic migrations, pytest, Ruff and Docker-based CI.

The latest checked CI run on the private repository's `main` branch passed on **22 December 2026**, including lint, formatting, PostgreSQL-backed tests, Docker image build and runtime import smoke test. The project is not presented as a publicly deployed production service.

**[Read the public engineering case study](projects/ognivar-monitor.md)**

---

## Additional engineering work

### Stock AI — Market Research Agent

**Private source repository · public technical overview below**

A Python research application combining a historical market-data pipeline, statistical forecasting, walk-forward model evaluation and an LLM interface that calls validated backend tools.

The work includes leakage-aware feature engineering, chronological validation, probability calibration, baseline comparisons, uncertainty reporting and explicit limits on what the forecasts can establish.

The repository records **328 offline tests passing** in a local verification on 21 December 2026. The project has no demonstrated directional forecasting edge, no completed prospective forward test and no hosted production API.

**[Read the public engineering case study](projects/stock-ai.md)**

## Technical skills in context

| Area | Technologies and project evidence |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL, HTML and CSS |
| **Backend and APIs** | FastAPI (OGNIVAR, VulnWatch), Flask (Stock AI), REST API design |
| **Frontend** | React and Next.js (TrueMarket, VulnWatch), Tailwind CSS |
| **Databases** | PostgreSQL (OGNIVAR, VulnWatch, TrueMarket), SQLite (Stock AI), Supabase |
| **Background processing** | PostgreSQL-backed workers, Redis and Celery |
| **Testing and quality** | pytest, pytest-cov, Ruff, Playwright, Vitest, axe, GitHub Actions |
| **Delivery and tooling** | Docker, Docker Compose, Git and GitHub |

I am currently developing my knowledge of **C#/.NET**, system design and distributed-systems fundamentals. Technologies in this section are not intended as proficiency ratings; project links and case studies show where they have been applied.

## Certifications

Seven Certiport IT Specialist certifications:

- Python
- JavaScript
- HTML and CSS
- Computational Thinking
- HTML5 Application Development
- Software Development
- Databases

## Current focus

<img src="assets/section-currently.png" alt="Current focus" width="100%">

- Continuing OGNIVAR Monitor's incident-management and reliability milestones.
- Improving VulnWatch's source freshness, ingestion and evidence presentation.
- Strengthening software design, automated testing, data integrity and secure API development.
- Building a portfolio of documented work with reproducible checks and honest project status.

## Engineering principles

**Build for real workflows.** Start with the people and processes the software is meant to support.

**Make behaviour testable.** Prefer clear boundaries, repeatable checks and useful failure handling.

**Treat security as part of the design.** Consider access control, credential handling, tenant isolation and safe defaults early.

**Be precise about evidence.** Distinguish completed implementation from planned work, test results from production reliability, and research output from proven outcomes.

---

<div align="center">

### Let's connect

I'm looking for an opportunity to contribute to a software team, learn from experienced engineers and take ownership of meaningful development work.

**[Portfolio](https://portfolio-cqls.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/legion-cunningham-48bb55348/)** · **[Email](mailto:legioncunningham@gmail.com)**

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:21262d,100:30363d&height=110&section=footer" width="100%">
