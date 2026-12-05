# EFBoilerplate: documentation

EFBoilerplate is a `dotnet new` template for an ASP.NET Core MVC app with Entity Framework Core and SQL Server. It has product CRUD pages, and it is used to start new projects. The main technologies are .NET 10, ASP.NET Core MVC, EF Core and SQL Server in Docker.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

The top-level [README](../README.md) explains how to install the template and create a project.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `c0312c1` | Whole repository, in the five-pillar layout. Migrated from the 2026-12-05 layout (arc42 in `architecture/`, ADRs in `adr/`, RTM in `requirements/`). |
