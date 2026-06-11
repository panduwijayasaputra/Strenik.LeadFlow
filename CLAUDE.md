# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

Strenik LeadFlow is an AI-powered lead qualification and conversion platform. Businesses provide a website URL or description; AI generates a qualification funnel (form schema, lead scoring rules, CRM pipeline, notification workflows, and a brand-matching UI theme). The platform is **not a form builder** — its focus is lead qualification intelligence.

---

## Development Workflow

This repo uses a three-stage workflow driven by the templates in [templates/](templates/):

1. **PRD** — Use [templates/create-prd.md](templates/create-prd.md) to generate `docs/prd/prd-[feature-name].md`. Always ask clarifying questions before writing.
2. **Task List** — Use [templates/generate-tasks.md](templates/generate-tasks.md) to generate `docs/tasks/tasks-prd-[feature-name].md` from a PRD. Generate high-level tasks first, pause for "Go" confirmation, then generate sub-tasks.
3. **Implementation** — Use [templates/process-task-list.md](templates/process-task-list.md). Implement **one sub-task at a time**, pause for user approval between each. Use `pnpm` as the package manager.

When all sub-tasks in a parent task are complete: run the full test suite → stage changes → commit with conventional commit format (`feat:`, `fix:`, `refactor:`) → mark parent task complete.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular (latest stable), TypeScript, Tailwind CSS, DaisyUI, Angular Signals, Angular CDK |
| Backend | ASP.NET Core (.NET latest LTS), Entity Framework Core |
| Database | SQL Server / Azure SQL Database |
| AI | OpenAI (future: Azure OpenAI, Anthropic) |
| Cache | Redis / Azure Cache for Redis |
| Queue | Hangfire with SQL Server storage |
| Storage | Azure Blob Storage |
| Cloud | Microsoft Azure (App Service, Static Web Apps, Key Vault, Application Insights) |

---

## Core Architecture

### Configuration-Driven

Everything is configuration. AI generates schemas; renderers generate UI. Never hardcode funnel structures, form layouts, lead scoring rules, or CRM pipelines.

```
Business Logic (Qualification Schema)  ≠  Presentation Layer (Theme Schema)
```

### Domain Hierarchy

```
Organization
 ├─ Users
 ├─ Workspaces
 │   ├─ Funnels
 │   │   ├─ Pages
 │   │   ├─ Forms (SchemaJson)
 │   │   ├─ CRM Pipeline
 │   │   ├─ Lead Scoring
 │   │   └─ Notifications
 │   └─ Leads
 │       └─ LeadAnswers
 └─ Subscription
```

All entities are multi-tenant: every record traces back to `Organization → Workspace → Funnel`.

### Key Schemas (Stored as JSON columns)

- **Form Schema** (`Forms.SchemaJson`): fields, validation, qualification logic, scoring rules — independent from UI
- **Field Configuration** (`Fields.ConfigurationJson`): per-field display and validation config
- **Theme Schema**: colors, fonts, component styles — independent from qualification logic
- **Lead Answers** (`LeadAnswers.ValueJson`): flexible storage for heterogeneous field types

### AI Modules

- **Business Analyzer**: URL/description → `{ industry, targetAudience, painPoints, goal }`
- **Qualification Generator**: business profile → `{ criteria, recommendedFields, scoringRules }`
- **Theme Analyzer**: website URL → `{ colors, fonts, style }`

### Lead Scoring

Three modes: Rule-Based (deterministic), AI Score (contextual), Hybrid (recommended). Outputs: Hot / Warm / Cold.

### Publishing Targets

Hosted page, embedded script, Angular SDK (`<leadflow-funnel>`), React SDK (`<LeadFlowFunnel />`).

---

## Database Conventions

- Primary keys: `UNIQUEIDENTIFIER`
- Timestamps: `DATETIMEOFFSET` named `CreatedAt`
- Slugs: `NVARCHAR(200)` — used on Organizations for URL-safe identifiers
- Flexible data: `NVARCHAR(MAX)` JSON columns (e.g., `SchemaJson`, `ConfigurationJson`, `ValueJson`)
- MVP search: SQL Server Full-Text Search on Leads, Funnels, Organizations

---

## MVP Scope

**In scope (Phase 1):** AI Business Analysis, AI Qualification Recommendations, Form Builder, Rule-Based Lead Scoring, CRM Pipeline (default 7 stages), Email + WhatsApp Notifications, Hosted Funnels, Embed Script.

**Out of scope:** AI SDR Agent, AI Chatbot, Marketplace, Template Store, A/B Testing, Workflow Automation.
