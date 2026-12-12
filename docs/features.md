# Features

[← Back to README](../README.md)

The system is organised around **clients** and the **engagements** the firm carries out for them. Every engagement belongs to one of three service lines, and a set of shared features (documents, payments, approvals, reporting) works the same way across all of them.

- [Roles and branches](#roles-and-branches)
- [Dashboard and navigation](#dashboard-and-navigation)
- [Clients](#clients)
- [Audit & Accounts](#audit--accounts)
- [Tax Filing](#tax-filing)
- [Secretarial & Advisory](#secretarial--advisory)
- [Payments and outstanding balances](#payments-and-outstanding-balances)
- [Documents](#documents)
- [Governance](#governance)
- [Reporting](#reporting)

---

## Roles and branches

| Role | Workspace |
|---|---|
| **Admin** | Every module, plus Team, Activity Log and the vendor service-request channel |
| **Audit** | Audit & Accounts modules |
| **Tax** | Tax Filing modules |
| **Secretarial** | Secretarial & Advisory modules |
| **Staff** | Client and team data limited to their own branch |

The client builds the sidebar from the role of the signed-in user and applies an accent theme variant for that role, so each team gets a focused workspace from the same build.

![Role-specific workspaces](screenshots/13-role-themes.png)

## Dashboard and navigation

- Headline figures: total clients, total audits, total revenue and outstanding balance.
- Module summary across Accounts & Audit, Tax Filing and Secretarial & Advisory.
- Breakdowns by payment status, client category and branch.
- Recent activity feed and quick actions (for example *New Audit Record*, *File CIT*, *Register Company*).
- Filters by date, month, year or date range. Engagement lists can also be filtered by branch and status.
- **Global module search** in the shell, with keyboard navigation through the results.

![Dashboard](screenshots/02-dashboard.png)

## Clients

- Client profile: code, name, contact details, branch, category (for example Active, Loyal, Corporate, Suspended), status, notes and logo.
- Financial summary per client: total revenue and outstanding balance.
- Attachments grouped by purpose: business registration, tax registration, incorporation forms, articles of association and identity documents.
- List, detail and add/edit screens with filtering and search.

![Client detail](screenshots/04-client-detail.png)

## Audit & Accounts

| Module | Purpose |
|---|---|
| Audit & Assurance | Statutory and assurance engagements |
| Internal Audit | Internal audit assignments |
| Internal Control | Control reviews |
| Forensic Audit | Investigative engagements |
| Management Accounts | Periodic management accounting work |
| Tax Accounts | Tax accounting records |
| Others | Engagements that don't fit the above |

Each engagement records the client and company, the assignment, the period, a process stage (for example *Draft*, *Bookkeeping*, *In Progress*, *Review*, *Finalize*, *Completed*), payment details and attachments.

![Audit engagement detail](screenshots/06-audit-record-detail.png)

## Tax Filing

| Module | Purpose |
|---|---|
| VAT | Value-added tax returns |
| CIT | Corporate income tax |
| IIT | Individual income tax |
| WHT | Withholding tax |
| SSCL | Social security contribution levy |
| Others | Other filings |

Each filing tracks the client, tax identification, the period (number and type), the amount, the process stage and the payment status through to confirmation by the tax authority.

![VAT filing detail](screenshots/08-tax-vat-detail.png)

## Secretarial & Advisory

| Module | Purpose |
|---|---|
| Company Registration | Incorporations, including directors, secretaries and shareholders |
| BOI | Investment board registrations, including investment value |
| EPF / ETF | Employee provident and trust fund work, with a staff list and contribution history per employee |
| Form 15 | Annual return filings |
| Business Plans | Business plan preparation |
| HR Consulting | HR advisory assignments |
| Import / Export | Import and export registrations |
| Trade Licenses | Trade licence applications and renewals |
| Trademarks | Trademark applications |
| Others | Other advisory work |

![EPF/ETF staff list](screenshots/10-secretarial-epf-staff.png)

## Payments and outstanding balances

- Every engagement carries a subtotal, discount, total, payment option (online, cash, cheque or transfer) and payment status (paid, unpaid or partial).
- Cheque details (bank, number, date, amount, status) are recorded on the engagement.
- The **Outstanding Balances** view brings together unpaid and partially paid work across all modules, with overdue amounts, days overdue, pending cheques and collection history.

![Outstanding balances](screenshots/11-outstanding-balances.png)

## Documents

- Upload one or more files to a client or an engagement, with a description and category.
- Preview PDFs and images inside the app; download or delete attachments.
- Files go to S3-compatible object storage (Cloudflare R2) when configured, or to local disk otherwise.

## Governance

- **Edit approval by one-time code.** Changing an existing record requires a six-digit code that is emailed to administrators and expires after five minutes. Once a user enters a valid code, edits are unlocked for that session.
- **Activity log.** Actions are recorded with user, branch, module and description. Only admins can view the log.
- **Notifications.** In-app notifications per user, with a "mark all as read" action.
- **Team management.** Admins manage user accounts, roles and branch assignments.
- **Soft delete and restore.** Deleted records can be restored, and anything left deleted is purged after 30 days.
- **Password reset requests** go to administrators by email.

## Reporting

- **One-click PDF report** for any client, engagement, filing or team member, generated on the client with QuestPDF and previewed in the app before download.

![PDF report](screenshots/12-pdf-report.png)
