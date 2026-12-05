# 2. Architecture Constraints

**Last updated:** 2026-12-05

## Technical constraints

| Constraint | Source |
|------------|--------|
| .NET 10 (`net10.0`) with the ASP.NET Core Web SDK | `EFBoilerplate/EFBoilerplate.csproj` |
| Entity Framework Core 10.0.12 with the SQL Server provider | `EFBoilerplate/EFBoilerplate.csproj` |
| SQL Server is the only database provider | `EFBoilerplate/Program.cs` and `EFBoilerplate/EF/AppDbContext.cs` |
| Tables come from SQL scripts that live in a separate repository (docker-sqlserver) | `EFBoilerplate/EF/AppDbContext.cs` comment and [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md) |
| Nullable reference types and implicit usings are on | `EFBoilerplate/EFBoilerplate.csproj` |
| Pinned `System.Security.Cryptography.Pkcs` 10.0.13 | `EFBoilerplate/EFBoilerplate.csproj` and [ADR-0006](../adr/0006-pin-pkcs-package-version.md) |

## Organisational constraints

- The docs and the code live in one repo. Docs change in the same pull request as the code ([docs index](../README.md)).
- Real secrets are kept out of git by a `.gitignore` rule ([ADR-0005](../adr/0005-keep-database-password-out-of-git.md)).
- The repo has no CI workflow, no test project and no hosting configuration. Any checks are manual (static fact from the file list).

## Conventions

- Model class names are singular and property names are lowercase (the name and price properties of Product). Each model has a `[Table]` attribute that gives the plural table name.
- Controllers follow the MVC conventions. The default route template is controller, action, then optional id, with Home and Index as defaults.
- The `DbSet` names in `AppDbContext` are singular (`product`, `student`, `employee`).
- Copy the existing CRUD code to add a new table, as the README describes.

## Not applicable

- Hosting constraints: Not applicable: the repo has no deployment target.
- Regulatory constraints: Not applicable: none are stated in the repo.
