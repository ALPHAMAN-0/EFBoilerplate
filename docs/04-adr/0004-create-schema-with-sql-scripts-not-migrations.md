---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# ADR-0004: Create the schema with SQL scripts, not EF Core migrations

## Context and Problem Statement

The product, student and employee tables must exist before the app runs. Who owns the schema, and how is it created? The comment in `EFBoilerplate/EF/AppDbContext.cs` says the tables are created by SQL scripts in the docker-sqlserver repository, which is a separate repository. This repo has no migrations folder. It references `Microsoft.EntityFrameworkCore.Design` and `Microsoft.EntityFrameworkCore.Tools`, so migrations are possible (inferred from the packages).

## Decision Drivers

* One database definition is shared by every project made from the template
* The database is created by a separate Docker setup (README)

## Considered Options

* SQL scripts in the separate docker-sqlserver repository
* EF Core migrations in this repo
* Create the schema at startup with `EnsureCreated`

## Decision Outcome

Chosen option: "SQL scripts in the separate docker-sqlserver repository", because the database is shared with that Docker setup, and the README does not describe migrations. The model classes map to those tables with the `[Table]` attribute.

### Consequences

* Good, because one database definition is shared by every project made from the template.
* Bad, because the model classes and the SQL scripts can drift apart.
* Bad, because this repo cannot create its own database.

### Confirmation

There is no `Migrations` folder in the repo. `EFBoilerplate/EF/AppDbContext.cs` has the comment that names the external scripts. No code calls `EnsureCreated` or `Database.Migrate`.

## Pros and Cons of the Options

### EF Core migrations in this repo

* Good, because the schema is in code and versioned with the model.
* Bad, because it is a second source of truth next to the SQL scripts.
* Why not: (inferred) The database is shared with the separate Docker setup, and the README does not describe migrations.

### Create the schema at startup with `EnsureCreated`

* Good, because no script is needed.
* Bad, because the schema cannot be changed later in a controlled way.
* Why not: (inferred) It is not used in the code.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/EFBoilerplate.csproj`, `README.md`. The date was corrected from unknown to 2026-10-15, the first git commit of the template (`8ea7ed8`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
