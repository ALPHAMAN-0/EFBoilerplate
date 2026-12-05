# 2. Architecture constraints

This section lists the technical, organisational and convention limits that shape the design.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| .NET 10 (`net10.0`) with the ASP.NET Core Web SDK (`Microsoft.NET.Sdk.Web`) | `EFBoilerplate/EFBoilerplate.csproj` |
| Entity Framework Core 10.0.12 with the SQL Server provider, plus the Design and Tools packages | `EFBoilerplate/EFBoilerplate.csproj` |
| SQL Server is the only database provider | `EFBoilerplate/Program.cs` calls `UseSqlServer`. See [ADR-0003](../04-adr/0003-use-ef-core-with-sql-server.md) |
| The tables come from SQL scripts in a separate repository (docker-sqlserver), not from migrations | `EFBoilerplate/EF/AppDbContext.cs` comment, [ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md) |
| SQL Server runs in Docker on the developer machine, on `localhost` port 1433 | `EFBoilerplate/appsettings.json` (connection string), `README.md` |
| Nullable reference types and implicit usings are on | `EFBoilerplate/EFBoilerplate.csproj` |
| `System.Security.Cryptography.Pkcs` is pinned to 10.0.13 | `EFBoilerplate/EFBoilerplate.csproj`, [ADR-0006](../04-adr/0006-pin-pkcs-package-version.md) |
| The repo is packaged as a `dotnet new` template (short name `efmvc`) | `.template.config/template.json`, [ADR-0007](../04-adr/0007-distribute-as-dotnet-new-template.md) |
| The UI is server-rendered Razor views | `EFBoilerplate/Views/`, [ADR-0002](../04-adr/0002-use-aspnet-core-mvc-with-razor-views.md) |

## Organisational constraints

- Docs and code live in one repo. Docs change in the same commit (or pull request) as the code. See [docs as code](../01-docs-as-code/README.md).
- Real secrets are kept out of git by a `.gitignore` rule ([ADR-0005](../04-adr/0005-keep-database-password-out-of-git.md)).
- The repo has no CI workflow, no test project and no hosting configuration. Checks are manual (from the file list).

## Conventions

- Model class names are singular (`Product`, `Student`, `Employee`). Property names are lowercase (`name`, `price`). Each model has a `[Table]` attribute with the plural table name.
- `DbSet` names in `AppDbContext` are singular (`product`, `student`, `employee`).
- Controllers follow the MVC conventions. The route is `{controller=Home}/{action=Index}/{id?}`.
- A new table is added by copying the existing CRUD code, as the README describes. There is no shared generic base class.

## Not applicable

- Regulatory constraints: Not applicable: none are stated in the repo.
- Browser support: Not applicable: none is stated in the repo.

**Evidence:** `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/Program.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/Models/Product.cs`, `.template.config/template.json`, `.gitignore`, `README.md`
