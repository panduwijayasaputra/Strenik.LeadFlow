# Strenik LeadFlow

**AI-Powered Lead Qualification & Conversion Platform**

Strenik LeadFlow helps businesses capture, qualify, score, and convert leads by turning website visitors into qualified sales opportunities. Unlike traditional form builders, LeadFlow analyzes a business's website or description and automatically generates a complete qualification funnel — including forms, lead scoring models, CRM pipelines, notification workflows, and a website-matching UI theme.

---

## What It Does

1. **Provide context** — give a website URL, a business description, or both
2. **AI analysis** — LeadFlow identifies your industry, target audience, and funnel goals
3. **Qualification recommendations** — AI proposes qualification criteria, questions, and scoring factors
4. **Customize** — review, edit, add, or remove any AI-generated recommendation
5. **Publish** — deploy as a hosted page or embed it on your existing website

---

## Key Features

- **AI Business Analyzer** — extracts industry, audience, pain points, and funnel goals from a URL or description
- **AI Qualification Generator** — recommends qualification criteria, form fields, and lead scoring rules
- **AI Theme Analyzer** — generates a brand-matching UI theme by analyzing website colors, typography, and layout
- **Form Builder** — supports text, email, phone, number, select, multi-select, radio, checkbox, textarea, file upload, and more
- **Lead Scoring Engine** — rule-based, AI, or hybrid scoring; outputs Hot / Warm / Cold
- **CRM Pipeline** — customizable stages (New → Qualified → Contacted → Demo Scheduled → Proposal Sent → Won / Lost)
- **Notification Engine** — Email, WhatsApp, and Webhook triggers
- **Publishing** — hosted funnel page, embed script, Angular SDK, and React SDK

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular, TypeScript, Tailwind CSS, DaisyUI |
| Backend | ASP.NET Core (.NET LTS), Entity Framework Core |
| Database | SQL Server / Azure SQL Database |
| AI | OpenAI |
| Cache | Redis / Azure Cache for Redis |
| Queue | Hangfire |
| Storage | Azure Blob Storage |
| Cloud | Microsoft Azure |

---

## Architecture

Everything is **configuration-driven**. AI generates schemas; renderers generate UI. Business logic (qualification schema) and presentation layer (theme schema) are fully independent.

```
Organization → Workspace → Funnel → Pages / Forms / Lead Scoring / CRM Pipeline / Notifications
```

---

## Roadmap

| Phase | Target | Highlights |
|---|---|---|
| 1 — MVP | Internal validation | AI analysis, form builder, lead scoring, CRM, notifications, hosting |
| 2 — AI Enhancement | Public beta | AI theme analyzer, AI form generation, AI lead summary |
| 3 — Visual Builder | Commercial launch | Block-based editor, responsive designer, theme system |
| 4 — AI Sales Assistant | Product differentiation | Lead insights, follow-up suggestions, lead prioritization |
| 5 — Enterprise | Large organizations | Multi-team, workflow automation, advanced analytics |

---

## Documentation

- [Project Overview](docs/PROJECT_OVERVIEW.md)
- [Technical Architecture](docs/TECHNICAL_ARCHITECTURE.md)
- [Product Roadmap](docs/PRODUCT_ROADMAP.md)
