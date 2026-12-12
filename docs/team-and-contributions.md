# Team and contributions

[← Back to README](../README.md)

## Team

Two full-stack developers at Nexora Software Solutions built the system:

| Developer | Role | Profile |
|---|---|---|
| **Oshadha Premudith** | Full-stack developer | [GitHub](https://github.com/Oshadha369) |
| **Shan-D** | Full-stack developer | [GitHub](https://github.com/Shan-D) |

## How we worked

We shared the work across the whole stack rather than splitting it into "frontend" and "backend" halves. Both of us worked on:

- **Database:** the PostgreSQL schema, entity design and EF Core mapping
- **Web API:** the layered solution, the generic and family controller hierarchy, authentication, record-code generation, soft-delete lifecycle
- **Integrations:** S3-compatible document storage, SMTP email, one-time-code edit approval
- **Desktop client:** Avalonia MVVM architecture, shared base view models, the module screens, role-based navigation and theming
- **Reporting:** QuestPDF report layouts and in-app PDF preview
- **Quality:** automated backend tests and the GitHub Actions CI pipeline

## Scale of the work

| Measure | Approximate figure |
|---|---|
| Service modules | about 30 |
| Desktop screens (AXAML views) | 89 |
| C# code | about 38,000 lines |
| AXAML markup | about 36,000 lines |
| Backend projects | Domain, Application, Infrastructure, API, Tests |
