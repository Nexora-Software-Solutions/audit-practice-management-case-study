# Architecture

[← Back to README](../README.md)

- [System context](#system-context)
- [Backend](#backend)
- [Desktop client](#desktop-client)
- [Integrations](#integrations)
- [Configuration](#configuration)
- [Testing and CI](#testing-and-ci)

---

## System context

```mermaid
flowchart LR
    subgraph Firm["Accounting firm (several branches)"]
        U1["Admin"]
        U2["Audit team"]
        U3["Tax team"]
        U4["Secretarial team"]
    end
    U1 & U2 & U3 & U4 --> D["Desktop client<br/>Windows · Avalonia UI"]
    D -- "REST / JSON<br/>JWT bearer token" --> API["Web API<br/>ASP.NET Core"]
    API --> DB[("PostgreSQL")]
    API --> OS[("Object storage<br/>Cloudflare R2 (S3 API)<br/>or local disk")]
    API --> SMTP["SMTP email"]
```

The desktop client holds no business data of its own. Everything comes from the Web API, which owns persistence, file storage and email.

## Backend

The backend is a .NET solution split into layers, with dependencies pointing inward:

```mermaid
flowchart TB
    API["API<br/>controllers · response envelope · DI composition"]
    APP["Application<br/>service and repository interfaces"]
    INF["Infrastructure<br/>EF Core DbContext · generic repository<br/>auth · email · storage · record services"]
    DOM["Domain<br/>entities · enums · shared base entity"]
    TST["Tests<br/>xUnit · Moq · EF Core InMemory"]

    API --> APP
    API --> INF
    INF --> APP
    INF --> DOM
    APP --> DOM
    TST -.-> API
    TST -.-> INF
```

| Project | Responsibility |
|---|---|
| **Domain** | Entities (client, engagement, tax filing, officer, staff member, document, user, branch, notification, activity log) and a shared base entity with ID, timestamps and soft-delete fields |
| **Application** | Interfaces for authentication, email, record services and the generic repository |
| **Infrastructure** | EF Core with Npgsql, snake_case column mapping, generic repository, JWT issuing and BCrypt hashing, SMTP email, S3-compatible storage, record-code generation |
| **API** | REST controllers, a standard `{ success, data, error }` response envelope, JSON options (enum-as-string, cycle handling), Swagger in development |
| **Tests** | Controller and service tests against an in-memory database |

### The controller hierarchy

The API serves about 30 modules without copying CRUD code into each one:

```mermaid
classDiagram
    class BaseApiController~T~ {
        GetAll()
        GetById()
        Create()
        Update()
        Delete()  soft
        Restore()
        PermanentDelete()
        branch-scoped filtering
    }
    class AuditRecordController {
        records by category
        create with code prefix
    }
    class TaxRecordController {
        records by tax type
    }
    class SecretarialRecordController {
        records by category
        officers and staff lists
    }
    class MoreAudit["+4 more audit modules"]
    class MoreTax["+5 more tax modules"]
    class MoreSecretarial["+9 more secretarial modules"]
    BaseApiController <|-- ClientsController
    BaseApiController <|-- UsersController
    BaseApiController <|-- BranchesController
    AuditRecordController <|-- AuditAssuranceController
    AuditRecordController <|-- ForensicAuditController
    AuditRecordController <|-- MoreAudit
    TaxRecordController <|-- VatFilingController
    TaxRecordController <|-- CitFilingController
    TaxRecordController <|-- MoreTax
    SecretarialRecordController <|-- CompanyRegistrationsController
    SecretarialRecordController <|-- EpfEtfController
    SecretarialRecordController <|-- MoreSecretarial
```

Each module controller is a few lines long: it names its category and its record-code prefix, and the family base class does the rest.

## Desktop client

A single Avalonia application that follows **MVVM**:

| Folder | Contents |
|---|---|
| `Views/` | 89 AXAML screens grouped by area (AuditAndAccounts, TaxFiling, SecretarialAdvisory, Clients, Team, Reports, …) |
| `ViewModels/` | One view model per screen, built on shared bases: a table base for audit-style lists, one for tax lists, and a detail base for record screens |
| `Services/` | API client, OTP approval, PDF reports, notifications, logging, theme |
| `Styles/` | Global styles, theme resources and role theme variants |
| `Converters/`, `Utils/`, `Helpers/` | Value converters, attached behaviours (numeric input, autocomplete keyboard navigation), validation helpers |
| `Models/` | Client-side models matching the API contracts |

Key choices:
- **CommunityToolkit.Mvvm source generators** (`[ObservableProperty]`, `[RelayCommand]`) keep view models short.
- **A view locator plus data templates** map each view model to its view, so navigation means setting the current view model in the shell.
- **Compiled bindings are on by default**, so binding errors fail at build time and bindings run faster.
- **Role theme variants** inherit from the dark theme, so each team gets its own accent colours without a separate theme.

```mermaid
flowchart LR
    Shell["Main shell view model<br/>sidebar · search · profile · OTP modal"] -->|CurrentPage| VMs["Module view models"]
    VMs --> Base["Shared base classes<br/>list · filter · detail · edit"]
    Base --> ApiSvc["API service<br/>HttpClient + bearer token"]
    Base --> Rpt["Report service<br/>QuestPDF"]
    Shell --> Otp["OTP service"]
```

## Integrations

| Integration | Approach | Fallback |
|---|---|---|
| Object storage | Cloudflare R2 through the AWS S3 SDK (path-style addressing, `auto` region) | Local `wwwroot/uploads` folder, served as static files |
| Email | SMTP (OTP codes, password-reset requests, notifications) | When SMTP isn't configured, sending is skipped with a logged warning |
| PDF | QuestPDF on the client; PDFium for in-app preview | none needed |
| Database | PostgreSQL through EF Core and Npgsql | none needed |

## Configuration

- All environment-specific settings come from configuration and environment variables: connection string, JWT settings, SMTP and storage credentials. Development templates ship with placeholders only.
- At startup the API looks for a `.env` file and loads it into environment variables, which keeps secrets out of `appsettings.json`.
- When credentials are missing, storage switches to local disk and email sending is skipped, so a fresh clone runs with only a database.

## Testing and CI

- **xUnit** tests cover authentication and users, clients and documents, and the audit, tax, secretarial, system and upload controllers. They use **EF Core InMemory** and **Moq**.
- **GitHub Actions** builds and tests the backend on Ubuntu and builds the Windows desktop client on every push and pull request.
