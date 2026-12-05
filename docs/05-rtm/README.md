# Requirements Traceability Matrix

The requirements come from two places. The README describes the features, and the code shows what is built. A requirement marked `Inferred from code` has no written source and was read from the code. The matrix was traced against commit `c0312c1` on 2026-12-06. Nothing was run, and no test exists, so no requirement is verified by an automated test.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | List all products on one page. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [C4 L3](../03-c4-model/03-component.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Index.cshtml` | None (no automated test) | Implemented |
| FR-02 | Show the details of one product. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Details.cshtml` | None (no automated test) | Implemented |
| FR-03 | Create a product with a form. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0002](../04-adr/0002-use-aspnet-core-mvc-with-razor-views.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Create.cshtml`, `EFBoilerplate/Models/Product.cs` | None (no automated test) | Implemented |
| FR-04 | Edit and save changes to a product. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Edit.cshtml` | None (no automated test) | Implemented |
| FR-05 | Delete a product after an "are you sure" page. | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Delete.cshtml` | None (no automated test) | Implemented |
| FR-06 | Show validation messages on the product forms for required fields. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [C4 L3](../03-c4-model/03-component.md) | `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/Views/Shared/_ValidationScriptsPartial.cshtml` | None (no automated test) | Implemented |
| FR-07 | Provide a data model and table set for students. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md) | `EFBoilerplate/Models/Student.cs`, `EFBoilerplate/EF/AppDbContext.cs` | None (no automated test) | Partial |
| FR-08 | Provide a data model and table set for employees. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md) | `EFBoilerplate/Models/Employee.cs`, `EFBoilerplate/EF/AppDbContext.cs` | None (no automated test) | Partial |
| FR-09 | Create a new project from the template with `dotnet new efmvc`. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0007](../04-adr/0007-distribute-as-dotnet-new-template.md) | `.template.config/template.json` | None (no automated test) | Implemented |
| FR-10 | Connect to a local SQL Server database named `section_b`. | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [ADR-0003](../04-adr/0003-use-ef-core-with-sql-server.md) | `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/EF/AppDbContext.cs` | None (no automated test) | Implemented |
| FR-11 | Sign users in with ASP.NET Identity. | `README.md` (architecture diagram only) | [§8](../02-arc42/08-crosscutting-concepts.md) | None | None (no automated test) | Not implemented |
| FR-12 | Support PostgreSQL as a database, as well as SQL Server. | `README.md` (architecture diagram only) | [ADR-0003](../04-adr/0003-use-ef-core-with-sql-server.md) | None | None (no automated test) | Not implemented |
| FR-13 | Show a home page with a link to the products, and a privacy page. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `EFBoilerplate/Controllers/HomeController.cs`, `EFBoilerplate/Views/Home/Index.cshtml`, `EFBoilerplate/Views/Home/Privacy.cshtml` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The real database password must not be committed to git. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-keep-database-password-out-of-git.md) | `.gitignore`, `EFBoilerplate/appsettings.json` | None (no automated test) | Implemented |
| NFR-02 | Every form POST must check the anti-forgery token. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `EFBoilerplate/Controllers/ProductController.cs` | None (no automated test) | Implemented |
| NFR-03 | The app must redirect HTTP to HTTPS in all environments. Outside Development it must also use HSTS and show a generic error page. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/HomeController.cs` | None (no automated test) | Implemented |
| NFR-04 | The project must use the patched `System.Security.Cryptography.Pkcs` version 10.0.13 or later. | Inferred from code | [ADR-0006](../04-adr/0006-pin-pkcs-package-version.md) | `EFBoilerplate/EFBoilerplate.csproj` | None (no automated test) | Implemented |
| NFR-05 | The project must target .NET 10. | `README.md` | [§2](../02-arc42/02-architecture-constraints.md) | `EFBoilerplate/EFBoilerplate.csproj` | None (no automated test) | Implemented |
| NFR-06 | The database connection string must come from configuration, not from code. | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [§3](../02-arc42/03-context-and-scope.md) | `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json` | None (no automated test) | Implemented |
| NFR-07 | The pages must use a responsive Bootstrap layout. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `EFBoilerplate/Views/Shared/_Layout.cshtml`, `EFBoilerplate/wwwroot/lib/bootstrap/dist/css/bootstrap.min.css` | None (no automated test) | Implemented |
| NFR-08 | A developer can add CRUD for another table by copying the product pattern (controller, views, model and DbSet). | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [§5](../02-arc42/05-building-block-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/` | None (no automated test) | Implemented |
| NFR-09 | A developer can run the template with the steps in the README: .NET 10 SDK, SQL Server in Docker, `dotnet new install`, `dotnet run`. | `README.md` | [§7](../02-arc42/07-deployment-view.md) | `README.md`, `.template.config/template.json`, `EFBoilerplate/Properties/launchSettings.json` | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 22 (13 FR, 9 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 17 / 2 / 2 / 1 / 0 |

## Gaps

- **No automated test:** all 22 requirements. The repo has no test project.
- **Partial:** FR-07 and FR-08. The student and employee models and `DbSet`s exist. There are no controllers or views.
- **Stated but not implemented:** FR-11 (ASP.NET Identity, shown in the README diagram, with no package or code) and FR-12 (PostgreSQL, shown in the README diagram, with no provider package).
- **Unverified:** NFR-09. Whether the steps work depends on Docker, the separate docker-sqlserver scripts and the .NET 10 SDK, which reading the code cannot show.
- **Documented in the diagram but missing in the code:** a service layer between the controllers and `AppDbContext`. The README diagram shows one, but the repo has no service folder or service classes.
- **Risk, not a requirement gap:** the template can copy a local password file into new projects. See [R-08](../02-arc42/11-risks-and-technical-debt.md).

**Evidence:** `README.md`, `.gitignore`, `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/Controllers/`, `EFBoilerplate/Views/`, `EFBoilerplate/Models/`, `.template.config/template.json`
