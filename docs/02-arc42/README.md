# Architecture (arc42)

EFBoilerplate is a `dotnet new` template for an ASP.NET Core MVC app with Entity Framework Core and SQL Server. It has full CRUD pages for products, and it has models and tables for students and employees that do not have pages yet. A developer creates a named project from the template and runs it on a local machine against SQL Server in Docker. The sections below follow the [arc42](https://arc42.org) template, one file per section. Diagrams are in the [C4 model](../03-c4-model/README.md), and decisions are in the [ADR index](../04-adr/README.md).

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, quality goals and stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | .NET 10, EF Core 10 with SQL Server only, external SQL scripts, template packaging |
| 3 | [Context and scope](03-context-and-scope.md) | The browser user, the developer, SQL Server and the docker-sqlserver repo, with the ports used |
| 4 | [Solution strategy](04-solution-strategy.md) | MVC, EF Core, SQL scripts, a local secret file, a pinned package and a `dotnet new` template, each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | The seven parts of the Web Application, the product area and the HTTP routes |
| 6 | [Runtime view](06-runtime-view.md) | Three product scenarios: list, create with validation, and delete with confirmation |
| 7 | [Deployment view](07-deployment-view.md) | Local build and run, the run-time settings and the ports |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, validation, errors, security, logging and routing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all seven ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and quality scenarios, with the evidence for each |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks found in the code, with suggested mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms used in these docs |

## Quick tour

For a 10-minute overview, read §1, §3, §4 and §5, then the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/Program.cs`, `.template.config/template.json`
