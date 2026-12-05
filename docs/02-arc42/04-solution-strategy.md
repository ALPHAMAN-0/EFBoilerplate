# 4. Solution strategy

This section gives the main technology choices and how each quality goal is met. The strategy is to keep the template small and conventional, so readers can copy a working pattern.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| A complete CRUD flow with few moving parts | ASP.NET Core MVC with server-rendered Razor views | [ADR-0002](../04-adr/0002-use-aspnet-core-mvc-with-razor-views.md) |
| Data access for the three tables | Entity Framework Core with SQL Server as the only provider | [ADR-0003](../04-adr/0003-use-ef-core-with-sql-server.md) |
| One schema shared by every project | SQL scripts in the docker-sqlserver repository, no EF Core migrations | [ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md) |
| No real password in git | Real password only in a git-ignored local `appsettings.Development.json` | [ADR-0005](../04-adr/0005-keep-database-password-out-of-git.md) |
| A known vulnerable transitive package | Reference the patched `System.Security.Cryptography.Pkcs` 10.0.13 directly | [ADR-0006](../04-adr/0006-pin-pkcs-package-version.md) |
| A renamed project with one command | A `dotnet new` template, `efmvc` | [ADR-0007](../04-adr/0007-distribute-as-dotnet-new-template.md) |
| Decisions that stay with the code | Numbered MADR records in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## How the quality goals are met

- **Security:** anti-forgery checks on every POST action, HTTPS redirection, HSTS outside Development, and a generic error page. See [§8](08-crosscutting-concepts.md).
- **Maintainability:** one model per table, one controller per entity, and the same CRUD pattern in each. A new table is added by copying the product code (inferred from the README and the code).
- **Reliability:** data annotations and `ModelState` checks stop invalid rows from being saved ([§10](10-quality-requirements.md)).
- **Usability:** the README gives the setup steps in order. See [§7](07-deployment-view.md).

## Structure choices

- **One model per table.** Each class in `EFBoilerplate/Models/` maps to one table with `[Table]`.
- **One `DbContext`.** `AppDbContext` holds one `DbSet` per table.
- **One controller per entity.** Only `ProductController` exists. The README shows how to copy it for students. This pattern has no ADR yet (see [§9](09-architecture-decisions.md)).
- **Composition in one place.** Services and middleware are registered in `EFBoilerplate/Program.cs`.

**Evidence:** `EFBoilerplate/Program.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/EFBoilerplate.csproj`, `.template.config/template.json`, `.gitignore`, `README.md`
