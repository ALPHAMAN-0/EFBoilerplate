# ADR-0003: Use Entity Framework Core with SQL Server

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The project references `Microsoft.EntityFrameworkCore.SqlServer` (version 10.0.12). `EFBoilerplate/Program.cs` registers `AppDbContext` with `UseSqlServer`. `EFBoilerplate/EF/AppDbContext.cs` has one `DbSet` per table. The README says the database runs in Docker. The README diagram also says "SQL Server/PostgreSQL", but no PostgreSQL package or connection code is in the repo.

## Decision

We use Entity Framework Core as the data access layer, with SQL Server as the only database provider.

## Alternatives Considered

### Alternative 1: PostgreSQL through an Npgsql provider
- **Pros**: Open-source database. The README diagram names it.
- **Cons**: Not set up in the code.
- **Why not**: The provider package and connection setup are missing from the repo. The diagram is ahead of the code.

### Alternative 2: Dapper or ADO.NET
- **Pros**: Explicit SQL and less abstraction.
- **Cons**: More code for each CRUD operation.
- **Why not**: (inferred) EF Core gives the simple CRUD pattern that the README teaches.

### Alternative 3: EF Core with the in-memory provider
- **Pros**: No database server needed.
- **Cons**: No real SQL. Data is not kept between runs.
- **Why not**: The README requires SQL Server.

## Consequences

### Positive
- LINQ queries, change tracking and a consistent CRUD pattern.

### Negative
- The code is tied to the SQL Server provider package.
- EF Core adds overhead that simple reads do not need.

### Risks
- The placeholder connection string sets `TrustServerCertificate=True`. This turns off certificate checks. It is only safe for local use.
