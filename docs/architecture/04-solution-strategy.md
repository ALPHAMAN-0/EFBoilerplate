# 4. Solution Strategy

**Last updated:** 2026-12-05

The strategy is to keep the template small and conventional, so readers can copy a working pattern. Each choice below links to the decision record that explains it.

| Area | Choice | Decision record |
|------|--------|-----------------|
| UI and request handling | ASP.NET Core MVC with server-rendered Razor views | [ADR-0002](../adr/0002-use-aspnet-core-mvc-with-razor-views.md) |
| Data access | Entity Framework Core with SQL Server | [ADR-0003](../adr/0003-use-ef-core-with-sql-server.md) |
| Schema ownership | SQL scripts in a separate repo, not EF migrations | [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md) |
| Secrets | Real password only in a git-ignored local file | [ADR-0005](../adr/0005-keep-database-password-out-of-git.md) |
| Dependency security | Pinned patched `System.Security.Cryptography.Pkcs` | [ADR-0006](../adr/0006-pin-pkcs-package-version.md) |
| Decision records | Numbered ADRs in `docs/adr/` | [ADR-0001](../adr/0001-record-architecture-decisions.md) |
| Distribution | A `dotnet new` template with `.template.config/template.json` | Not recorded in an ADR yet |

## Structure choices

- **One model per table.** Each class in `EFBoilerplate/Models/` maps to one table with `[Table]`.
- **One `DbContext`.** `AppDbContext` holds one `DbSet` per table.
- **One controller per entity.** Only `ProductController` exists. The README shows how to copy it for students.
- **Vertical copying for new entities.** The README describes copying the controller and views, rather than a generic CRUD base class (inferred from the code).
- **Composition in `EFBoilerplate/Program.cs`.** Services and middleware are registered in one file.

## Quality strategy

- Validation: data annotations on models, plus `ModelState` checks in controllers.
- Forgery protection: `[ValidateAntiForgeryToken]` on every POST action.
- Error pages: a generic error route in non-development environments.

See [§8](08-crosscutting-concepts.md) for details.
