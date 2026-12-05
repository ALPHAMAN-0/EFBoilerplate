# Architecture Decision Records

This folder records the significant technical decisions of EFBoilerplate in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Accepted records are not rewritten. A new decision supersedes an old one and links back to it.

Decisions 0002 to 0006 were reconstructed from the code on 2026-12-05 and converted to MADR on 2026-12-06. Decision 0007 was added on 2026-12-06. Each date is the first git commit that shows the decision.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-aspnet-core-mvc-with-razor-views.md) | Use ASP.NET Core MVC with Razor views | accepted | 2026-10-15 |
| [0003](0003-use-ef-core-with-sql-server.md) | Use Entity Framework Core with SQL Server | accepted | 2026-10-15 |
| [0004](0004-create-schema-with-sql-scripts-not-migrations.md) | Create the schema with SQL scripts, not EF Core migrations | accepted | 2026-10-15 |
| [0005](0005-keep-database-password-out-of-git.md) | Keep the database password out of git | accepted | 2026-10-15 |
| [0006](0006-pin-pkcs-package-version.md) | Pin System.Security.Cryptography.Pkcs to a patched version | accepted | 2026-10-15 |
| [0007](0007-distribute-as-dotnet-new-template.md) | Distribute the project as a `dotnet new` template | accepted | 2026-10-15 |

Start from [template.md](template.md) for a new record.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and add it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
