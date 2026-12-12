# Key workflows

[← Back to README](../README.md)

- [Sign-in and role workspace](#sign-in-and-role-workspace)
- [Engagement lifecycle](#engagement-lifecycle)
- [Document upload](#document-upload)
- [Edit approval by one-time code](#edit-approval-by-one-time-code)
- [Password reset request](#password-reset-request)

---

## Sign-in and role workspace

```mermaid
sequenceDiagram
    actor U as Staff member
    participant D as Desktop client
    participant A as Web API
    participant DB as PostgreSQL

    U->>D: Enter username or email and password
    D->>A: Sign-in request
    A->>DB: Look up user
    A->>A: Verify BCrypt hash
    A-->>D: Signed JWT (user ID, name, role)
    D->>D: Keep token and attach it to later requests
    D->>A: Fetch profile
    A-->>D: Profile with role and branch
    D->>D: Build sidebar for the role<br/>and apply the role's theme
```

## Engagement lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: Add record form
    Created --> InProgress: Process stage updated<br/>(e.g. Bookkeeping, In Progress, Review)
    InProgress --> Completed: Finalized
    Created --> Deleted: Delete
    InProgress --> Deleted: Delete
    Completed --> Deleted: Delete
    Deleted --> Created: Restore
    Deleted --> [*]: Purged after 30 days<br/>or deleted permanently
```

1. **Create.** The user fills in the module's add form. The API sets the category and generates the next sequential code for that module (for example `AUD-AS 000042`).
2. **Work.** The user moves the process stage forward, records payments (full, partial or by cheque), adds officers or staff where relevant, and attaches documents.
3. **Track.** Unpaid and partially paid work counts towards outstanding balances, and actions are written to the activity log.
4. **Report.** A PDF of the record can be generated at any point.
5. **Delete and restore.** Deleting is soft, so the record can be restored. Anything left deleted for 30 days is purged.

## Document upload

```mermaid
sequenceDiagram
    actor U as User
    participant D as Desktop client
    participant A as Web API
    participant S as Storage service
    participant R2 as Cloudflare R2
    participant L as Local disk

    U->>D: Choose files and category
    D->>A: Multipart upload (files, record type, record ID)
    A->>S: Store each file
    alt R2 configured
        S->>R2: PutObject (S3 API)
        R2-->>S: OK
    else not configured
        S->>L: Write to uploads folder
    end
    S-->>A: File name, URL, size
    A-->>D: Uploaded file metadata
    D->>A: Save record with document references
    A->>A: Store document entries linked by record type and ID
```

## Edit approval by one-time code

Changing an existing record needs an administrator's approval. That stops accidental or unauthorised edits without a full approval-queue system.

```mermaid
sequenceDiagram
    actor S as Staff member
    actor AD as Administrator
    participant D as Desktop client
    participant A as Web API
    participant M as Email

    S->>D: Click Edit on a record
    D->>D: Is this session already approved?
    alt not approved
        D->>A: Request code for this user
        A->>A: Generate a 6-digit code (valid for 5 minutes)
        A->>M: Email the code to administrators
        M-->>AD: Approval code
        AD-->>S: Share code
        S->>D: Enter code
        D->>A: Verify code
        A-->>D: Verified
        D->>D: Mark session as approved
    end
    D->>S: Open edit form
```

## Password reset request

Users don't reset passwords themselves. A reset request emails the administrators, who then handle the reset, so account control stays with the firm.
