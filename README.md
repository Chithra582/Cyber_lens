# 🔍 Cyber Lens

<p align="left">
  <a href="agent.yaml"><img src="https://img.shields.io/badge/OpenGAP-0.1.0-blue.svg" alt="OpenGAP Spec"></a>
  <a href="https://app.hidevs.xyz/passport/submit"><img src="https://img.shields.io/badge/GitAgent%20Passport-Ready-green.svg" alt="GitAgent Passport Ready"></a>
  <a href="agent.yaml"><img src="https://img.shields.io/badge/Category-Developer%20Tools-purple.svg" alt="Category Developer Tools"></a>
  <a href="EXPLAINABILITY.md"><img src="https://img.shields.io/badge/Compliance-FERPA%20%7C%20GDPR-orange.svg" alt="Compliance FERPA | GDPR"></a>
</p>

Cyber Lens is a **Threat Intelligence & IOC Analysis Platform** built as part of a month-long open-source contribution event by the **Cyber Security Wing**.

The project focuses on collecting, analyzing, and correlating Indicators of Compromise (IOCs) such as IPs, domains, URLs, and hashes using multiple threat intelligence providers — all wrapped in a clean full-stack architecture.

---

## 🚀 What is Cyber Lens?

Cyber Lens allows users to:
- Submit an IOC (IP, domain, URL, hash, etc.)
- Query multiple threat intelligence providers in parallel
- Aggregate results into a single **score & verdict**
- View historical lookups
- Read security news with extracted IOCs
- Visualize analytics and threat trends

This repository is intentionally **partially implemented** to encourage learning through contributions.

---

## 🧠 Tech Stack

### Frontend
- React + TypeScript
- Bun
- ESLint
- Tailwind CSS 
- Chart.js / Recharts (for analytics)

### Backend
- Bun (runtime & package manager)
- TypeScript
- Express.js
- PostgreSQL
- External Threat Intelligence APIs


---

## 📁 Project Structure

```text
Cyber-Lens/
│
├── client/
│   └── cyber_lens/
│       ├── public/
│       ├── src/
│       │   ├── pages/
│       │   │   ├── Home.tsx
│       │   │   ├── History.tsx
│       │   │   └── News.tsx
│       │   ├── components/
│       │   ├── App.tsx
│       │   └── main.tsx
│       │
│       ├── index.html
│       ├── vite.config.ts
│       ├── eslint.config.js
│       ├── tsconfig.json
│       ├── tsconfig.app.json
│       ├── tsconfig.node.json
│       ├── package.json
│       └── bun.lock
│
├── server/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.ts
│   │   ├── models/
│   │   ├── providers/
│   │   ├── services/
│   │   ├── routes/
│   │   └── index.ts
│   │
│   ├── .env.example
│   ├── tsconfig.json
│   ├── package.json
│   └── bun.lock
│
├── contributors/
│
├── LICENSE
├── .gitignore
└── README.md

```
## 🧩 Contribution Workflow

1. **Fork** this repository
2. **Clone** your fork locally
3. Pick an issue from the Issues tab
4. Create a new branch
5. Implement your solution
6. Open a **Pull Request**

---

## 📝 Issue-Based Contribution System

All contributions are tracked through GitHub Issues.
Each issue has:
- Difficulty level
- Point value
- Contribution tag

### Sample Issues Include:
- Frontend routing & layout setup
- Backend Express & MongoDB initialization
- Provider integrations (VirusTotal, OTX, AbuseIPDB)
- IOC scoring & verdict engine
- News scraping & IOC extraction
- Analytics dashboard
- Batch lookup & alerting system

> ⚠️ Please read issue descriptions carefully before starting.

---

## 🧪 Rules & Guidelines

- Follow the existing folder structure  
- Do not introduce unnecessary dependencies  
- Write clean, readable code  
- Handle errors properly  
- Respect API rate limits  
- One issue per PR (unless stated otherwise)

---

## 🏆 Scoring & Recognition

- Each merged PR earns points based on issue difficulty  
- Competitive issues reward higher points  
- Top contributors will be recognized at the end of the event

---

## 📊 Final MVP Goals

By the end of the event, **Cyber Lens** should support:

- End-to-end IOC lookup  
- Parallel provider execution  
- Accurate scoring & verdicts  
- Persistent history  
- News ingestion with IOC extraction  
- Analytics dashboard  
- Clean and stable UI

---

## 🤖 GitAgent Passport Qualification

This repository is compliant with the **OpenGAP Spec 0.1.0** standard and qualified for the [HiDevs GitAgent Passport](https://app.hidevs.xyz/passport/submit).

### Clearance Checkpoints Summary

| Checkpoint | Status | Focus Area | Artifact |
| :--- | :--- | :--- | :--- |
| **Checkpoint 1: Validate** | `PASSED` | Schema, Soul, Skills, Tools | [`agent.yaml`](agent.yaml), [`SOUL.md`](SOUL.md), [`skills/`](skills/), [`tools/`](tools/) |
| **Checkpoint 2: Explain** | `PASSED` | Decision Logic, Data Usage, Limitations | [`EXPLAINABILITY.md`](EXPLAINABILITY.md) |
| **Checkpoint 3: Export** | `PASSED` | Interoperability & Tool Schemas | [`tools/`](tools/), [`RULES.md`](RULES.md), [`DUTIES.md`](DUTIES.md) |

### Agent Architecture Overview

- **Identity & Ethics**: [`SOUL.md`](SOUL.md) defines core behavioral traits, ethical white-hat posture, and defensive-only mandates.
- **Operational Rules**: [`RULES.md`](RULES.md) establishes absolute constraints against offensive exploitation, requires mandatory defanging, and enforces rate-limit compliance.
- **Role Duties**: [`DUTIES.md`](DUTIES.md) defines step-by-step responsibilities across indicator ingestion, multi-feed querying, weighted risk scoring, and remediation packaging.
- **Transparent Reasoning**: [`EXPLAINABILITY.md`](EXPLAINABILITY.md) documents step-by-step rationale, multi-factor scoring formulas, temporal decay adjustments, and operational boundaries.
- **Modular Skills**: Located in [`skills/`](skills/) for indicator classification, threat aggregation, advisory extraction, and risk calculation.
- **Tool Schemas**: Standardized JSON schemas located in [`tools/`](tools/) for reputation lookups, threat correlation, feed parsing, and scoring automation.

---

## 🤝 Maintainers

Maintained by the **Cyber Security Wing**  
For queries, check the **Issues** section or reach out to the maintainers.
