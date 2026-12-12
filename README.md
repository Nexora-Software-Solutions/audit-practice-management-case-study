<div align="center">

# Audit Practice Management System: Case Study

**A production desktop system that runs the day-to-day work of a multi-branch accounting firm: audit engagements, tax filings and corporate secretarial services, in one workspace that adapts to each user's role.**

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Avalonia UI](https://img.shields.io/badge/Avalonia%20UI-11.3-8B44AC)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-EF%20Core-4169E1?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20production-2ea44f)

![Dashboard](docs/screenshots/02-dashboard.png)

</div>

> **About this repository.** Nexora Software Solutions built this system for a private client. The source code belongs to the client and is **not included**. This repository documents the product, the architecture and the engineering decisions. Every name, figure and record in the screenshots is synthetic.

---

## Contents

- [At a glance](#at-a-glance)
- [The problem](#the-problem)
- [The solution](#the-solution)
- [Feature tour](#feature-tour)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Engineering highlights](#engineering-highlights)
- [Team and my role](#team-and-my-role)
- [Further reading](#further-reading)

---

## At a glance

| | |
|---|---|
| **Type** | Windows desktop client and REST API, built for a client |
| **Domain** | Accounting practice management: audit, tax, corporate secretarial |
| **Users** | Firm staff across several branches, in Admin, Audit, Tax and Secretarial roles |
| **Scope** | About 30 service modules, 89 screens |
| **Team** | Two full-stack developers |
| **Status** | Running in production |

## The problem

An accounting firm offering audit, tax and secretarial services tracks a large number of engagements in parallel. Each service line has its own data: statutory filing periods, company officers, staff payroll contributions, investment registrations, payment and cheque tracking, and supporting documents. The firm needed:

- **one system of record** for clients and every engagement type, instead of separate files per service line
- **separation by role and branch**, so each team sees the work relevant to them
- **payment visibility**, including partial payments, cheques and outstanding balances per client
- **document handling** for the registration certificates, tax documents and identity documents attached to each engagement
- **controlled changes** to existing records, plus a record of who did what
- **printable reports** for any record

## The solution

A desktop application in Avalonia UI (.NET 10) backed by an ASP.NET Core Web API and PostgreSQL. Each user signs in and gets a workspace shaped by their role. Navigation, visible modules and the accent theme all follow the role, and Staff accounts see client and team data only for their own branch.

```mermaid
flowchart LR
    U["Firm staff<br/>(Admin · Audit · Tax · Secretarial)"] --> D["Desktop client<br/>Avalonia UI · MVVM"]
    D -- "REST / JSON + JWT" --> A["Web API<br/>ASP.NET Core"]
    A --> P[("PostgreSQL")]
    A --> S[("Object storage<br/>S3-compatible · local fallback")]
    A --> M["SMTP email<br/>(OTP and notifications)"]
    D --> R["PDF reports<br/>(generated on the client)"]
```

## Feature tour

| Area | What it covers |
|---|---|
| **Clients** | Client profiles, categories, branch assignment, revenue and outstanding balance, registration and identity documents |
| **Audit & Accounts** | Audit & Assurance, Internal Audit, Internal Control, Forensic Audit, Management Accounts, Tax Accounts, Others |
| **Tax Filing** | VAT, CIT, IIT, WHT, SSCL and other filings, with filing periods and payment status |
| **Secretarial & Advisory** | Company Registration, BOI, EPF/ETF and staff, Form 15, Business Plans, HR Consulting, Import/Export, Trade Licenses, Trademarks, Others |
| **Finance** | Totals, discounts, partial payments, cheque details and an outstanding-balances view |
| **Documents** | Upload, preview, download and delete attachments on clients and records |
| **Governance** | Edits approved by one-time code, activity log, in-app notifications, team management |
| **Reporting** | Dashboard, global module search, one-click PDF report for any record |

Full details are in [docs/features.md](docs/features.md).

<table>
<tr>
<td><img src="docs/screenshots/01-login.png" alt="Sign-in screen"/></td>
<td><img src="docs/screenshots/03-clients-list.png" alt="Clients list"/></td>
</tr>
<tr>
<td><img src="docs/screenshots/05-audit-records-list.png" alt="Audit engagement list"/></td>
<td><img src="docs/screenshots/07-tax-vat-list.png" alt="VAT filings"/></td>
</tr>
<tr>
<td><img src="docs/screenshots/09-secretarial-company-registration.png" alt="Company registration record"/></td>
<td><img src="docs/screenshots/12-pdf-report.png" alt="Generated PDF report"/></td>
</tr>
</table>

## Tech stack

| Layer | Technologies |
|---|---|
| Desktop client | C#, .NET 10, Avalonia UI 11.3, CommunityToolkit.Mvvm, Avalonia XAML Behaviors, LiveCharts2, FontAwesome icons |
| Reporting | QuestPDF (PDF generation), PDFium (in-app PDF preview) |
| Backend | ASP.NET Core Web API (.NET 10), Entity Framework Core, Npgsql, Swagger/OpenAPI |
| Auth | JWT bearer tokens, BCrypt password hashing, one-time codes for edit approval |
| Data | PostgreSQL (hosted on Supabase) |
| Files | Cloudflare R2 through the AWS S3 SDK, with local disk fallback |
| Email | SMTP |
| Quality | xUnit, Moq, EF Core InMemory, GitHub Actions CI |

## Architecture

```mermaid
flowchart TB
    subgraph Client["Desktop client (Avalonia · MVVM)"]
        V["Views (AXAML)"] --> VM["ViewModels<br/>shared list/detail base classes"]
        VM --> SV["Services<br/>API · OTP · reports · notifications"]
    end
    subgraph Server["Web API (ASP.NET Core)"]
        C["Controllers<br/>generic base + one per service family"] --> APP["Application<br/>service interfaces"]
        APP --> INF["Infrastructure<br/>EF Core · repositories · auth · email · storage"]
        INF --> DOM["Domain<br/>entities"]
    end
    SV -- "REST / JSON" --> C
    INF --> DB[("PostgreSQL")]
    INF --> OBJ[("Object storage")]
```

The backend uses a **layered design**: Domain, Application, Infrastructure and API, with dependencies pointing inward. The client uses **MVVM** with source-generated observable properties and commands. Details are in [docs/architecture.md](docs/architecture.md).

## Engineering highlights

- **One controller pattern for about 30 modules.** A generic API base class supplies list, get, create, update, delete, restore and permanent delete. Each service family (audit, tax, secretarial) has its own base controller, and each module is a thin subclass that names its category and record-code prefix.
- **Consistent record lifecycle.** All entities share a base type with soft delete, so deleted items can be restored, and anything left deleted is purged after a 30-day retention window.
- **Data scoped by branch.** The shared API base filters client and team data so Staff accounts see only their own branch, and engagement lists can be filtered by branch.
- **Storage that degrades gracefully.** Documents go to S3-compatible object storage (Cloudflare R2) when configured, and to local disk otherwise. Email sending is skipped when SMTP isn't configured. Developers can run the whole system with only a database.
- **UI driven by role.** Navigation, module visibility and accent theme variants follow the user's role, so one build serves every team.
- **Readable record codes.** Each module generates sequential codes such as `AUD-AS 000042`, so staff can quote a record easily.
- **Reports on the client.** QuestPDF builds a formatted PDF for any client, engagement or filing, with no server-side reporting load.
- **Shared base view models.** Common list, filter and detail logic lives in base classes, which kept 89 screens consistent and maintainable.

The reasoning behind each decision is in [docs/engineering-decisions.md](docs/engineering-decisions.md).

## Team and my role

Two full-stack developers built this system and shared the work across the whole stack:

| Developer | Role |
|---|---|
| **Oshadha Premudith**: [GitHub](https://github.com/Oshadha369) | Full-stack developer |
| **Shan-D**: [GitHub](https://github.com/Shan-D) | Full-stack developer |

We shared responsibility for the database design, the Web API, the desktop client and the integrations (storage, email, PDF). More in [docs/team-and-contributions.md](docs/team-and-contributions.md).

## Further reading

| Document | Contents |
|---|---|
| [Features](docs/features.md) | Every module and what it does |
| [Architecture](docs/architecture.md) | Solution layout, layers, client structure, configuration |
| [Data model](docs/data-model.md) | Entity relationships |
| [Workflows](docs/workflows.md) | Sign-in, record lifecycle, document upload, edit approval |
| [Engineering decisions](docs/engineering-decisions.md) | Key choices and trade-offs |
| [Team and contributions](docs/team-and-contributions.md) | Who built it and how |

---

<sub>© Nexora Software Solutions. All rights reserved. Documentation only; see [NOTICE](NOTICE.md).</sub>
