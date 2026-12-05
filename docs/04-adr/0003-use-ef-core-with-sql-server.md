---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# ADR-0003: Use Entity Framework Core with SQL Server

## Context and Problem Statement

The app needs a database for the product table and for the student and employee tables. Which data access layer and which database should the template use? The project references `Microsoft.EntityFrameworkCore.SqlServer` 10.0.12. `EFBoilerplate/Program.cs` registers `AppDbContext` with `UseSqlServer`, and `EFBoilerplate/EF/AppDbContext.cs` has one `DbSet` per table. The README says the database runs in Docker.

## Decision Drivers

* A simple CRUD pattern that the README can teach (inferred)
* A real SQL database, not an in-memory store
* The README names SQL Server as the database

## Considered Options

* Entity Framework Core with SQL Server
* Entity Framework Core with PostgreSQL (Npgsql)
* Dapper or ADO.NET
* Entity Framework Core with the in-memory provider

## Decision Outcome

Chosen option: "Entity Framework Core with SQL Server", because it gives the simple CRUD pattern that the README teaches, and the repo has the SQL Server provider and its connection setup in place.

### Consequences

* Good, because LINQ queries, change tracking and one consistent CRUD pattern come with EF Core.
* Bad, because the code is tied to the SQL Server provider package.
* Bad, because EF Core adds overhead that simple reads do not need.

### Confirmation

`EFBoilerplate/EFBoilerplate.csproj` references `Microsoft.EntityFrameworkCore.SqlServer`, and `EFBoilerplate/Program.cs` calls `UseSqlServer`. No other provider package is referenced.

## Pros and Cons of the Options

### Entity Framework Core with PostgreSQL (Npgsql)

* Good, because PostgreSQL is an open-source database, and the README diagram names it.
* Bad, because the provider package and the connection setup are missing from the repo. The diagram is ahead of the code.
* Why not: the repo does not set it up. It is listed as a gap in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).

### Dapper or ADO.NET

* Good, because the SQL is explicit and there is less abstraction.
* Bad, because each CRUD operation needs more code.
* Why not: (inferred) EF Core gives the simple CRUD pattern that the README teaches.

### Entity Framework Core with the in-memory provider

* Good, because no database server is needed.
* Bad, because there is no real SQL, and data is not kept between runs.
* Why not: the README requires SQL Server.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/Program.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/appsettings.json`, `README.md`. The date was corrected from unknown to 2026-10-15, the first git commit of the template (`8ea7ed8`). The original reasoning was not recorded; points marked (inferred) are reconstructed.

The placeholder connection string sets `TrustServerCertificate=True`, which turns off certificate checks. That is only appropriate for local use. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).
