# 3. Context and scope

This section describes who and what the system talks to, and where its boundary lies.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Developer (template user, student or developer, inferred) | Runs `dotnet new`, edits the local connection settings, adds tables | A new ASP.NET Core project with CRUD pages |
| Browser user | Product forms, clicks and requests | HTML pages |
| SQL Server database `section_b` | Product, student and employee rows | Query results |
| docker-sqlserver repository (external) | SQL scripts and the Docker setup | A running SQL Server with the tables |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to the app | HTTP on `localhost` port 5173 and HTTPS on `localhost` port 7207 | Ports from `EFBoilerplate/Properties/launchSettings.json` |
| App to SQL Server | SQL over TCP, EF Core | `localhost` port 1433, connection string name `DefaultConnection` |
| Developer to the template | `dotnet new install` and `dotnet new efmvc` | `.template.config/template.json` |

The connection string can be overridden with the environment variable `ConnectionStrings__DefaultConnection` (standard ASP.NET Core behaviour, inferred). The value is never written in these docs.

The app calls no external web services or APIs.

## Context diagram

See [C4 Level 1: System Context](../03-c4-model/01-system-context.md) for the diagram.

## Scope

Inside the system:

- The `dotnet new` template and the generated web app (product CRUD, home and privacy pages).
- The model classes and the `DbContext` for the product, student and employee tables.

Outside the system:

- The SQL Server instance and its tables, which come from the docker-sqlserver repository.
- Authentication and user accounts. The README diagram mentions ASP.NET Identity, but the code does not use it.
- Email, file storage and payments. None are in the code.

**Evidence:** `EFBoilerplate/Properties/launchSettings.json`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/Program.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `.template.config/template.json`, `README.md`
