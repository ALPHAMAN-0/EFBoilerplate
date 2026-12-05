# ADR-0004: Create the schema with SQL scripts, not EF Core migrations

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The comment in `EFBoilerplate/EF/AppDbContext.cs` says the tables are created by the SQL scripts in the docker-sqlserver repository's scripts folder. That is a separate repository, not this one. The repo has no migrations folder. It does reference `Microsoft.EntityFrameworkCore.Design` and `Microsoft.EntityFrameworkCore.Tools`, so migrations are possible (inferred from the packages). The README says the `section_b` database with its `products`, `students` and `employees` tables comes from the Docker setup.

## Decision

We do not use EF Core migrations in this repo. The tables come from SQL scripts in the separate docker-sqlserver repository. The model classes map to those tables with the `[Table]` attribute.

## Alternatives Considered

### Alternative 1: EF Core migrations in this repo
- **Pros**: The schema is in code and versioned with the model.
- **Cons**: A second source of truth next to the SQL scripts.
- **Why not**: (inferred) The database is shared with the separate Docker setup, and the README does not describe migrations.

### Alternative 2: Create the schema at startup with EnsureCreated
- **Pros**: No script needed.
- **Cons**: No way to change the schema later.
- **Why not**: (inferred) Not used in the code.

## Consequences

### Positive
- One database definition is shared by every project made from the template.

### Negative
- The model classes and the SQL scripts can drift apart.
- This repo cannot create its own database.

### Risks
- A column changed in the SQL scripts can break a model at runtime. No automated test catches this, because the repo has none.
