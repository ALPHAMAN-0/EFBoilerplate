# Architecture (arc42)

EFBoilerplate is an ASP.NET Core MVC template with Entity Framework Core and SQL Server. It has CRUD pages for products, and it has models for students and employees that do not yet have pages. The template is packaged for `dotnet new`. The web app runs on a developer machine against a local SQL Server in Docker. The documents below follow the [arc42](https://arc42.org) template, one file per section.

| Section | File | Content |
|---------|------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [Solution strategy](04-solution-strategy.md) | Main technology choices, each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | Level 1 and level 2 diagrams, source paths |
| 6 | [Runtime view](06-runtime-view.md) | Three product scenarios as sequence diagrams |
| 7 | [Deployment view](07-deployment-view.md) | Local build and run, environment setting names |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, validation, errors, security, logging |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table linking every ADR |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code, with mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Decision records are in [`docs/adr/`](../adr/README.md). Requirements are in the [traceability matrix](../requirements/traceability-matrix.md).
