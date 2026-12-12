# Data model

[← Back to README](../README.md)

The data model is shown at entity level only. Column-level details aren't published.

```mermaid
erDiagram
    BRANCH ||--o{ USER : "employs"
    BRANCH ||--o{ CLIENT : "serves"
    CLIENT ||--o{ ENGAGEMENT : "has"
    CLIENT ||--o{ TAX_FILING : "has"
    ENGAGEMENT ||--o{ COMPANY_OFFICER : "lists"
    ENGAGEMENT ||--o{ STAFF_MEMBER : "lists"
    USER ||--o{ ENGAGEMENT : "creates"
    USER ||--o{ TAX_FILING : "creates"
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ ACTIVITY_LOG : "performs"
    CLIENT ||--o{ DOCUMENT : "attached to"
    ENGAGEMENT ||--o{ DOCUMENT : "attached to"
    TAX_FILING ||--o{ DOCUMENT : "attached to"
    CLIENT ||--o{ VENDOR_REQUEST : "raises"
```

| Entity | Role in the system |
|---|---|
| **Branch** | An office of the firm. Users and clients belong to a branch. |
| **User** | A staff account with a role (Admin, Manager, Staff, Audit, Tax, Secretarial) and a home branch. |
| **Client** | A customer of the firm, with category, status, revenue and outstanding balance. |
| **Engagement** | One piece of audit, accounting or secretarial work. A **category** field identifies the module (for example Assurance, Forensic Audit, Company Registration, EPF / ETF). |
| **Tax filing** | One tax return or tax accounting record. A **tax type** field identifies the module (VAT, CIT, IIT, WHT, SSCL, …). |
| **Company officer** | A director, secretary or shareholder listed on a company engagement. |
| **Staff member** | An employee listed on an EPF/ETF engagement, with a contribution history. |
| **Document** | A file attached to a client, engagement or tax filing, with a category such as business registration or tax registration. |
| **Notification** | An in-app message for one user. |
| **Activity log** | A record of who did what, in which module and branch. |
| **Vendor request** | A service request raised to the software vendor from inside the app. |

## Design notes

- **Shared engagement table.** Audit and secretarial modules store their work in one engagement entity, told apart by category. Adding a new service module needs no schema migration, just a category, a code prefix and a controller subclass. The trade-off is a wide entity with fields that are optional for some modules.
- **Polymorphic documents.** A document points to its owner through a *record type* and *record ID*, so one document store and upload pipeline serves clients, engagements and tax filings alike.
- **Shared base entity.** Every main entity inherits a GUID key, a creation timestamp and soft-delete fields, which lets the generic API layer manage delete, restore and purge the same way for all of them.
- **Denormalised display fields.** Engagements and filings keep copies of names (client, branch, creator) next to their foreign keys, so list screens render without joins. The cost is keeping those copies in sync.
- **JSON for history.** A staff member's contribution history is stored as a JSON array, because it is always read and written as a whole.
- **snake_case mapping.** EF Core maps PascalCase properties to snake_case columns in one place, matching PostgreSQL naming conventions.
