# Engineering decisions

[← Back to README](../README.md)

Short records of the main design choices: the situation, the decision, and its consequences, including the costs.

1. [Generic controllers for about 30 modules](#1-generic-controllers-for-about-30-modules)
2. [One engagement entity, told apart by category](#2-one-engagement-entity-told-apart-by-category)
3. [Soft delete with a retention window](#3-soft-delete-with-a-retention-window)
4. [Storage behind a service with a local fallback](#4-storage-behind-a-service-with-a-local-fallback)
5. [PDF reports generated on the client](#5-pdf-reports-generated-on-the-client)
6. [MVVM with source generators and shared base view models](#6-mvvm-with-source-generators-and-shared-base-view-models)
7. [Role-driven navigation and theme variants](#7-role-driven-navigation-and-theme-variants)
8. [Human-readable record codes](#8-human-readable-record-codes)
9. [One-time-code approval for edits](#9-one-time-code-approval-for-edits)
10. [Configuration from the environment](#10-configuration-from-the-environment)

---

### 1. Generic controllers for about 30 modules

**Context.** The firm offers about 30 distinct services. Each needs list, view, create, update and delete, and most need restore and attachments as well.

**Decision.** A generic `BaseApiController<T>` over a generic repository handles the shared entities. Three family base controllers (audit, tax, secretarial) add family-specific behaviour such as category filtering, code generation and related officer or staff lists. Each module is a thin subclass.

**Consequences.**
- ✅ Adding a module mostly means writing a short subclass. Fixes to shared behaviour apply everywhere at once.
- ✅ The API stays uniform, so the desktop client can talk to every module the same way.
- ⚠️ Behaviour that varies between modules has to fit the base-class hooks, or it ends up as an override.

### 2. One engagement entity, told apart by category

**Context.** Audit and secretarial engagements share most of their data: client, company, assignment, period, process stage, payments and documents.

**Decision.** Use one engagement entity with a `Category` field. Tax filings get their own entity with a `TaxType` field, because their shape is different.

**Consequences.**
- ✅ A new service line needs no schema migration.
- ✅ Audit and secretarial modules share one set of list, payment and document logic.
- ⚠️ The entity is wide, and some fields are only used by certain categories.

### 3. Soft delete with a retention window

**Context.** Practice records are business-critical, and accidental deletion is costly.

**Decision.** All main entities inherit `IsDeleted` and `DeletedAt` from a shared base. Delete marks the record. Restore clears the mark. Records left deleted for more than 30 days are purged, and a permanent delete is also available.

**Consequences.**
- ✅ Users can recover their own mistakes without a database restore.
- ✅ One implementation serves every entity.
- ⚠️ Every query has to respect the soft-delete flag.

### 4. Storage behind a service with a local fallback

**Context.** Documents (registration certificates, tax documents, identity documents) need durable storage in production, but developers shouldn't need cloud credentials to run the system.

**Decision.** A storage service talks to Cloudflare R2 through the AWS S3 SDK. If no credentials are configured, it writes to a local uploads folder that the API serves as static files.

**Consequences.**
- ✅ Production gets cheap object storage that is compatible with S3. Development needs only a database.
- ✅ The S3 API keeps the door open to other providers.

### 5. PDF reports generated on the client

**Context.** Users need a printable report for any client, engagement, filing or team member.

**Decision.** Build reports in the desktop client with QuestPDF's fluent layout API, and preview them in the app before saving.

**Consequences.**
- ✅ No reporting load on the server, and reports work with data already loaded on screen.
- ✅ Report layouts are plain C# and live under version control.
- ⚠️ A report layout change ships with a client release.

### 6. MVVM with source generators and shared base view models

**Context.** 89 screens following a handful of patterns: list with filters, detail, add/edit form.

**Decision.** Use CommunityToolkit.Mvvm source generators for observable properties and commands. Put list, filter, detail and edit behaviour in shared base view models. Turn on compiled bindings by default.

**Consequences.**
- ✅ Much less boilerplate per screen, and consistent behaviour across modules.
- ✅ Binding errors show up at build time instead of at runtime.
- ⚠️ The base classes are large and central, so changes to them need care.

### 7. Role-driven navigation and theme variants

**Context.** Audit, tax and secretarial teams work in different parts of the system and shouldn't have to wade through the others.

**Decision.** The shell exposes access properties derived from the signed-in user's role (`CanAccessAudit`, `CanAccessTax`, …) that drive sidebar visibility. Admin-only areas are flagged per item. Custom Avalonia theme variants that inherit from the dark theme give each role its own accent.

**Consequences.**
- ✅ One build, a focused workspace per team, and a visual cue for which workspace you're in.

### 8. Human-readable record codes

**Context.** Staff refer to engagements by phone and in email, so GUIDs are impractical.

**Decision.** Generate a sequential code per module with a readable prefix, for example `AUD-AS 000042`, on top of the GUID primary key.

**Consequences.**
- ✅ Codes are easy to quote and search for, and the prefix shows the module at a glance.

### 9. One-time-code approval for edits

**Context.** Existing records shouldn't change without oversight, but a full approval-queue system was more than the firm needed.

**Decision.** Opening an edit form requires a six-digit code that is emailed to administrators and expires after five minutes. Once verified, the session stays approved until sign-out.

**Consequences.**
- ✅ Light oversight that fits how the firm works.
- ⚠️ Approval is per session, not per record.

### 10. Configuration from the environment

**Context.** The system runs against hosted PostgreSQL, object storage and SMTP, whose credentials must stay out of source control.

**Decision.** All settings come from configuration and environment variables, with a small `.env` loader at API startup. The committed settings files contain placeholders only.

**Consequences.**
- ✅ Secrets stay out of the repository, and each environment configures itself.
