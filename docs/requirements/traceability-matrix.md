# Requirements Traceability Matrix

**Last updated:** 2026-12-05

## 1. Sources and legend

Requirements come from two places. The README describes the features, and the code shows what is built. Requirements marked `Inferred from code` have no written source. They were read from the code.

Nothing was run. Every status below comes from reading the code and config files. No test exists, so no requirement is verified by a test.

| Status | Meaning |
|--------|---------|
| Implemented | The code or config does what the requirement says. |
| Partial | Some of the requirement is in the code. Other parts are missing. |
| Not implemented | The README or docs describe it, but the code does not have it. |
| Unverified | Cannot be checked by reading the code. |

## 2. Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | List all products on one page. | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Index.cshtml` | None (no automated test) | Implemented |
| FR-02 | Show the details of one product. | `README.md` | [§5](../architecture/05-building-block-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Details.cshtml` | None (no automated test) | Implemented |
| FR-03 | Create a product with a form. | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-use-aspnet-core-mvc-with-razor-views.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Create.cshtml`, `EFBoilerplate/Models/Product.cs` | None (no automated test) | Implemented |
| FR-04 | Edit and save changes to a product. | `README.md` | [§5](../architecture/05-building-block-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Edit.cshtml` | None (no automated test) | Implemented |
| FR-05 | Delete a product after an "are you sure" page. | `README.md` | [§6](../architecture/06-runtime-view.md) | `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Delete.cshtml` | None (no automated test) | Implemented |
| FR-06 | Show validation messages on the product forms for required fields. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/Views/Shared/_ValidationScriptsPartial.cshtml` | None (no automated test) | Implemented |
| FR-07 | Provide a data model and table set for students. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md) | `EFBoilerplate/Models/Student.cs`, `EFBoilerplate/EF/AppDbContext.cs` | None (no automated test) | Partial (no controller or views) |
| FR-08 | Provide a data model and table set for employees. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md) | `EFBoilerplate/Models/Employee.cs`, `EFBoilerplate/EF/AppDbContext.cs` | None (no automated test) | Partial (no controller or views) |
| FR-09 | Create a new project from the template with `dotnet new efmvc`. | `README.md` | [§7](../architecture/07-deployment-view.md) | `.template.config/template.json` | None (no automated test) | Implemented |
| FR-10 | Connect to a local SQL Server database named `section_b`. | `README.md` | [§3](../architecture/03-context-and-scope.md), [ADR-0003](../adr/0003-use-ef-core-with-sql-server.md) | `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/EF/AppDbContext.cs` | None (no automated test) | Implemented |
| FR-11 | Sign users in with ASP.NET Identity. | `README.md` (architecture diagram only) | [§8](../architecture/08-crosscutting-concepts.md) | None | None (no automated test) | Not implemented |
| FR-12 | Support PostgreSQL as a database, as well as SQL Server. | `README.md` (architecture diagram only) | [ADR-0003](../adr/0003-use-ef-core-with-sql-server.md) | None | None (no automated test) | Not implemented |

## 3. Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The real database password must not be committed to git. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-keep-database-password-out-of-git.md) | `.gitignore`, `EFBoilerplate/appsettings.json` | None (no automated test) | Implemented |
| NFR-02 | Every form POST must check the anti-forgery token. | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `EFBoilerplate/Controllers/ProductController.cs` | None (no automated test) | Implemented |
| NFR-03 | Outside Development, the app must redirect to HTTPS, use HSTS, and show a generic error page. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/HomeController.cs` | None (no automated test) | Implemented |
| NFR-04 | The project must use the patched `System.Security.Cryptography.Pkcs` version 10.0.13 or later. | Inferred from code | [ADR-0006](../adr/0006-pin-pkcs-package-version.md) | `EFBoilerplate/EFBoilerplate.csproj` | None (no automated test) | Implemented |
| NFR-05 | The project must target .NET 10. | `README.md` | [§2](../architecture/02-architecture-constraints.md) | `EFBoilerplate/EFBoilerplate.csproj` | None (no automated test) | Implemented |

## 4. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 12 |
| Non-functional requirements (NFR) | 5 |
| Total requirements | 17 |
| With automated tests | 0 |
| Implemented | 13 |
| Partial | 2 |
| Not implemented | 2 |
| Unverified | 0 |

## 5. Gaps

**Requirements without automated tests:** all 17. The repo has no test project.

**Partial:**
- FR-07 and FR-08: the student and employee models and `DbSet`s exist. There are no controllers or views.

**Documented but missing in the code:**
- FR-11: ASP.NET Identity. The README diagram shows it, but no package or code uses it.
- FR-12: PostgreSQL. The README diagram names it, but no provider package is referenced.
- A service layer between the controllers and `AppDbContext`. The README diagram shows one, but the repo has no service folder or service classes.

**Risk, not a gap:** the template may copy a local password file into new projects. See [R-08](../architecture/11-risks-and-technical-debt.md).
