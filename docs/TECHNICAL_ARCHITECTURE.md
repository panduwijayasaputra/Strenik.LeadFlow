# Strenik LeadFlow - Technical Architecture

## Technology Stack

### Frontend

* Angular (Latest Stable)
* TypeScript
* Tailwind CSS
* DaisyUI
* Angular Signals
* Angular CDK

### Backend

* ASP.NET Core (.NET Latest LTS)
* Entity Framework Core
* SQL Server
* Azure SQL Database

### AI Services

* OpenAI

Future:

* Azure OpenAI
* Anthropic

### Storage

* Azure Blob Storage

Used for:

* File Uploads
* Images
* Documents
* Funnel Assets
* Theme Assets

### Queue & Background Jobs

* Hangfire
* SQL Server Storage

### Cache

* Redis
* Azure Cache for Redis

### Search

#### MVP

* SQL Server Full-Text Search

Used for:

* Lead Search
* Funnel Search
* Organization Search

#### Enterprise

* Azure AI Search

Used for:

* Semantic Search
* AI-Powered Search
* Knowledge Search
* Lead Intelligence

---

# Cloud Architecture

## Microsoft Azure First

### Application Layer

* Azure App Service
* Azure Container Apps (Future)

### Database Layer

* Azure SQL Database

### Storage Layer

* Azure Blob Storage

### Cache Layer

* Azure Cache for Redis

### Monitoring

* Azure Application Insights
* Azure Log Analytics

### Secrets

* Azure Key Vault

---

# Architecture Principles

## Multi-Tenant First

Every entity belongs to:

Organization
→ Workspace
→ Funnel

---

## Configuration Driven

Everything is configuration.

Never hardcode:

* Funnel Structures
* Form Layouts
* Lead Scoring Rules
* CRM Pipelines

---

## Schema First

AI generates schemas.

Renderer generates UI.

---

# Core Domain

## Organization

Organization
├─ Users
├─ Workspaces
├─ Subscription
└─ Settings

---

## Workspace

Workspace
├─ Funnels
├─ Leads
├─ Assets
└─ Settings

---

## Funnel

Funnel
├─ Pages
├─ Forms
├─ CRM Pipeline
├─ Lead Scoring
├─ Notifications
└─ Analytics

---

# Database Design

## Organizations

```sql
Organizations
-------------
Id UNIQUEIDENTIFIER
Name NVARCHAR(200)
Slug NVARCHAR(200)
CreatedAt DATETIMEOFFSET
```

## Users

```sql
Users
-----
Id UNIQUEIDENTIFIER
OrganizationId UNIQUEIDENTIFIER
Email NVARCHAR(256)
Name NVARCHAR(200)
Role NVARCHAR(50)
CreatedAt DATETIMEOFFSET
```

## Workspaces

```sql
Workspaces
----------
Id UNIQUEIDENTIFIER
OrganizationId UNIQUEIDENTIFIER
Name NVARCHAR(200)
```

## Funnels

```sql
Funnels
-------
Id UNIQUEIDENTIFIER
WorkspaceId UNIQUEIDENTIFIER
Name NVARCHAR(200)
Description NVARCHAR(MAX)
Status NVARCHAR(50)
PublishedAt DATETIMEOFFSET
```

## Forms

```sql
Forms
-----
Id UNIQUEIDENTIFIER
FunnelId UNIQUEIDENTIFIER
Name NVARCHAR(200)
SchemaJson NVARCHAR(MAX)
```

## Fields

```sql
Fields
------
Id UNIQUEIDENTIFIER
FormId UNIQUEIDENTIFIER
FieldKey NVARCHAR(200)
FieldType NVARCHAR(100)
SemanticType NVARCHAR(100)
ConfigurationJson NVARCHAR(MAX)
```

## Leads

```sql
Leads
-----
Id UNIQUEIDENTIFIER
FunnelId UNIQUEIDENTIFIER
Status NVARCHAR(50)
Score INT
AIScore INT
CreatedAt DATETIMEOFFSET
```

## LeadAnswers

```sql
LeadAnswers
-----------
Id UNIQUEIDENTIFIER
LeadId UNIQUEIDENTIFIER
FieldId UNIQUEIDENTIFIER
ValueJson NVARCHAR(MAX)
```

---

# Search Strategy

## MVP

SQL Server Full-Text Search

Searchable Entities:

* Leads
* Organizations
* Funnels
* Form Submissions

Benefits:

* Zero additional infrastructure
* Fast implementation
* Native SQL Server support

---

## Future

Azure AI Search

Capabilities:

* Semantic Search
* Natural Language Search
* AI Ranking
* Vector Search
* RAG Integration

Example:

"Show hot leads from BPR organizations interested in implementation within 3 months."

---

# File Storage Strategy

## Azure Blob Containers

leadflow-assets

Stores:

* Images
* Logos
* Backgrounds

---

leadflow-uploads

Stores:

* Attachments
* Documents
* Qualification Files

---

leadflow-system

Stores:

* Generated Exports
* Temporary Files
* AI Artifacts

---

# AI Architecture

## Business Analyzer

Input:

* Website URL
* Landing Page URL
* Business Description

Output:

```json
{
  "industry": "",
  "targetAudience": [],
  "painPoints": [],
  "goal": ""
}
```

---

## Qualification Generator

Output:

```json
{
  "criteria": [],
  "recommendedFields": [],
  "scoringRules": []
}
```

---

## Theme Analyzer

Output:

```json
{
  "colors": [],
  "fonts": [],
  "style": ""
}
```

---

# Security

## Authentication

* JWT
* Refresh Tokens

## Authorization

Roles:

* Owner
* Admin
* Editor
* Viewer

## Data Protection

* Encryption At Rest
* HTTPS Only
* Azure Key Vault
* Managed Identity

---

# Deployment

## Frontend

* Azure Static Web Apps

## Backend

* Azure App Service

## Database

* Azure SQL Database

## Storage

* Azure Blob Storage

## Cache

* Azure Cache for Redis

## Monitoring

* Application Insights

---

# Future Architecture

## AI Agent Layer

Future Modules:

* AI Funnel Consultant
* AI Lead Analyst
* AI Sales Assistant
* AI Funnel Optimizer

---

# Guiding Principle

Business Logic
≠
Presentation Layer

AI Generates Configuration

Renderer Generates Experience
