# 3. Context and Scope

**Last updated:** 2026-12-05

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Template user (student or developer, inferred) | Runs `dotnet new`, edits the connection string, adds tables | A new ASP.NET Core project with CRUD pages |
| Browser user of a generated project | Product forms and clicks | HTML pages |
| SQL Server database (`section_b`) | Stored product, student and employee rows | Query results |
| docker-sqlserver repository (external) | SQL scripts and Docker setup | A running SQL Server with the tables |

## Technical context

| Channel | Protocol | Notes |
|---------|----------|-------|
| Browser to app | HTTP on localhost port 5173, HTTPS on localhost port 7207 | Ports from `EFBoilerplate/Properties/launchSettings.json` |
| App to SQL Server | TCP on port 1433 on localhost | Connection string name `DefaultConnection` |
| Developer to template | `dotnet new install` and `dotnet new efmvc` | Packaging from `.template.config/template.json` |

The app calls no external web services or APIs.

## Context diagram

```mermaid
flowchart LR
    User["Browser user"] -->|"HTTP and HTTPS"| App["EFBoilerplate web app"]
    Dev["Template user"] -->|"dotnet new efmvc"| Template[".template.config template"]
    Template -.->|"creates project"| App
    App -->|"SQL over TCP 1433"| DB[("SQL Server section_b")]
    Docker["docker-sqlserver repo"] -.->|"SQL scripts and container"| DB
```

## Out of scope

- Authentication and user accounts. The README diagram mentions ASP.NET Identity, but the code has none.
- Email, file storage, payments and other external services. None are in the code.
