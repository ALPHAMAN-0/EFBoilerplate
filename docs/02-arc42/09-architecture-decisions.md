# 9. Architecture decisions

This section lists every architecture decision record. Each record is in [`docs/04-adr/`](../04-adr/README.md), in the MADR format from [template.md](../04-adr/template.md).

| ADR | Title | Status | Date | Where it shows up |
|-----|-------|--------|------|-------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | Decision records practice |
| [0002](../04-adr/0002-use-aspnet-core-mvc-with-razor-views.md) | Use ASP.NET Core MVC with Razor views | accepted | 2026-10-15 | UI and request handling, [§4](04-solution-strategy.md) |
| [0003](../04-adr/0003-use-ef-core-with-sql-server.md) | Use Entity Framework Core with SQL Server | accepted | 2026-10-15 | Data access, [§5](05-building-block-view.md) |
| [0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md) | Create the schema with SQL scripts, not EF Core migrations | accepted | 2026-10-15 | Schema ownership, [§8](08-crosscutting-concepts.md) |
| [0005](../04-adr/0005-keep-database-password-out-of-git.md) | Keep the database password out of git | accepted | 2026-10-15 | Secrets, [§8](08-crosscutting-concepts.md) |
| [0006](../04-adr/0006-pin-pkcs-package-version.md) | Pin System.Security.Cryptography.Pkcs to a patched version | accepted | 2026-10-15 | Dependency security, [§2](02-architecture-constraints.md) |
| [0007](../04-adr/0007-distribute-as-dotnet-new-template.md) | Distribute the project as a `dotnet new` template | accepted | 2026-10-15 | Distribution, [§2](02-architecture-constraints.md) |

Not yet recorded as ADRs:

- The one-controller-per-entity copy pattern. The README shows the pattern, and no ADR records why it was chosen (inferred: it keeps each entity easy to copy).

**Evidence:** `docs/04-adr/README.md`, `.template.config/template.json`, `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/EF/AppDbContext.cs`, `.gitignore`
