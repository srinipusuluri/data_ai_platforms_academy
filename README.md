<div align="center">

# Data + AI Platform Academy

**Datadog · Snowflake · Databricks — and how they fit together in enterprise AI**

An interactive, single-page learning portal covering platform capabilities, reference architectures, environment setup, AI adoption, hands-on labs, the job market and interview prep.

[![Live Portal](https://img.shields.io/badge/Live%20Portal-Open-8b7cff?style=for-the-badge)](https://srinipusuluri.github.io/data_ai_platforms_academy/)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-37d6c0?style=for-the-badge)
![Single file](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-5da9ff?style=for-the-badge)

**[Launch the Academy](https://srinipusuluri.github.io/data_ai_platforms_academy/)**

</div>

---

## Why this exists

Enterprise AI is not one product. Data has to be collected, governed, served, retrieved, reasoned over, acted on and observed. This academy teaches three platforms that each own a different part of that chain, and shows where they complement (not replace) one another.

| Platform | Role in the AI stack |
|---|---|
| **Datadog** | Observe and operate the whole system: infrastructure, apps, LLM and agent telemetry |
| **Snowflake** | Store and serve governed enterprise data: SQL, Snowpark, Cortex |
| **Databricks** | Lakehouse and AI: Delta, Spark, MLflow, Mosaic AI |

## The big picture

The portal opens with an end-to-end reference architecture that follows enterprise data all the way to a business outcome:

```
Enterprise systems -> Integration & ingestion -> Data engineering
   -> Snowflake / Databricks (governed data products)
   -> RAG retrieval -> LLM reasoning -> Agents + MCP tools
   -> Business outcome        (Datadog observes the runtime)
```

## What's inside

Each platform has its own track with the same eight tabs, so you can compare them side by side:

| # | Tab | What you get |
|---|---|---|
| 01 | **Overview** | What the platform does and where it fits in enterprise AI |
| 02 | **Features** | Feature map and learning outcomes |
| 03 | **Architecture** | Reference architecture diagrams (Mermaid) |
| 04 | **Environment setup** | Step-by-step learning-environment setup |
| 05 | **AI adoption** | How the platform participates in LLM, RAG, MCP and agent workflows |
| 06 | **Hands-on labs** | Practical labs to build real skills |
| 07 | **Jobs & salary** | Role families and US pay snapshots |
| 08 | **Interview + quiz** | Interview questions with model answers and a knowledge-check quiz |

Plus shared material across all three tracks:

- AI adoption architecture: choosing the right platform role
- Roles that span the three ecosystems (career map)
- Quick searchable glossary
- Notes, job data and sources

## Highlights

- **Progress tracking** — check off learning checkpoints; progress is saved in your browser
- **Interview prep** — 150 questions with model answers (50 per platform), searchable
- **Knowledge checks** — 30 quiz questions with explanations
- **12 hands-on labs** across the three platforms
- **Architecture diagrams** — rendered with Mermaid, with copy-to-clipboard source and a plain-HTML fallback if the CDN is unavailable
- **Light and dark themes**
- **Responsive** — works on desktop and mobile

## Run it locally

No build step and no dependencies to install.

```bash
git clone https://github.com/srinipusuluri/data_ai_platforms_academy.git
cd data_ai_platforms_academy
open index.html        # macOS; on Linux use xdg-open, on Windows use start
```

Or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

> Diagrams load Mermaid from a CDN, so an internet connection is needed to see them rendered.

## Repository layout

```
.
├── index.html    # the entire academy: markup, styles and scripts
└── README.md
```

## Deployment

Published with GitHub Pages from the `main` branch. Push a change to `index.html` and the live portal updates.

## About the author

Built by **Srini Pusuluri**, Senior Salesforce Architect and AI/CRM specialist.

- GitHub: [@srinipusuluri](https://github.com/srinipusuluri)
- LinkedIn: [pusulurisrinivasa](https://www.linkedin.com/in/pusulurisrinivasa)

## Disclaimer

This is an independent educational project and is not affiliated with or endorsed by Datadog, Snowflake or Databricks. Product names are trademarks of their respective owners. Salary and job figures are point-in-time snapshots for orientation; verify current data before making decisions.
