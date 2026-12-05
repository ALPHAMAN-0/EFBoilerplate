# 11. Risks and technical debt

This section lists the risks and the technical debt found in the code, the most urgent first. Each item comes from reading the code. The mitigations are suggestions, and none of them is in the repo yet.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | `Create` binds the whole `Product` model, so a client can send an `id` value. | `EFBoilerplate/Controllers/ProductController.cs`, `Create(Product product)`. `Update` copies only the form fields. | A client can choose the key of a new row, which can clash with existing data. This is the only input problem that changes data. | Bind only the form fields on `Create`, for example with a `[Bind]` attribute or a separate input model. |
| R-08 | A local `appsettings.Development.json` is copied into generated projects, so a real password can spread. | `.template.config/template.json` does not exclude that file. See [ADR-0005](../04-adr/0005-keep-database-password-out-of-git.md). | A real password can leave the machine with the template. | Exclude that file in the `sources` exclude list of `.template.config/template.json`. |
| R-02 | No automated tests. | No test project in the repo. See [§8 Testing approach](08-crosscutting-concepts.md). | Changes cannot be checked automatically, so the other risks here cannot be verified by a test. | Add a test project for the controllers, using a test database. |
| R-09 | The README tells readers to connect as the SA login, and the placeholder connection string sets `TrustServerCertificate=True`. | `EFBoilerplate/appsettings.json` placeholder and `README.md`. | A high-privilege login and disabled certificate checks can be copied into real use. | Use a least-privilege login. Do not turn off certificate checks outside local use. |
| R-04 | Database save errors are not handled. | No try and catch around `SaveChanges` in `EFBoilerplate/Controllers/ProductController.cs`. | A failed write shows the generic error page, and the user cannot correct the input. | Catch `DbUpdateException` and show a message. |
| R-03 | Most database calls are synchronous. | `FirstOrDefault`, `SaveChanges` and `Remove` in `EFBoilerplate/Controllers/ProductController.cs`. Only `Index` is async. | Threads wait on the database under load. This matters only when the app is used by many users. | Use the async variants, as `Index` does. |
| R-05 | Price is a `double`, which can round money values. | `EFBoilerplate/Models/Product.cs`. The SQL column type is in the external scripts. | Prices can be stored or shown with rounding errors. | Use `decimal` and set the column type in the SQL scripts. |
| R-07 | The schema is kept outside this repo, so the model and the database can drift apart. | [ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md) and the comment in `EFBoilerplate/EF/AppDbContext.cs`. | A column change in the scripts can break a model at runtime. | Keep the SQL scripts with the template, or use EF Core migrations. |
| R-06 | The product list has no paging. | `Index` loads all rows with `ToListAsync`. | Page load time grows with the table size. | Add paging when tables grow. |
| R-10 | `AllowedHosts` is `*`. | `EFBoilerplate/appsettings.json`. | Any host name is accepted by the host filter. | List the host names for any non-local environment. |
| R-11 | The README describes parts that the code does not have: ASP.NET Identity, a service layer, PostgreSQL, and student and employee pages. | `README.md` diagram and table. | Readers expect features that are not in the code. | Update the README, or mark these as planned. |
| R-12 | Student and Employee have models and `DbSet`s but no controllers or views. | `EFBoilerplate/Models/Student.cs`, `EFBoilerplate/Models/Employee.cs`, `EFBoilerplate/EF/AppDbContext.cs`. | Two tables cannot be used from the UI yet. | Add them with the steps in the README, or document them as examples only. |
| R-13 | The git history still holds files that commit `729b1c5` (2026-11-01) removed. Those files came from an injected change: an auto-run VS Code task (`.vscode/`) and a font directory under `wwwroot/lib/bootstrap/public/fonts/` with a payload. Commit `4b434a7` (2026-10-18) adds them. | Commit `4b434a7` and commit `729b1c5` (message and file list). Not present in the current tree. | Anyone who clones the repo gets the files in the history. Removing them from the current tree does not remove them from the history. | The owner decides whether to rewrite the history. Rewriting it is destructive and needs the owner's explicit decision. Check any machine that ran the injected task. |

## Top three to act on

1. R-01: the `id` over-post is the only input-handling issue that changes data.
2. R-08: a real password can leave the machine through the template.
3. R-13: the injected files are still in the history of a public repo.

R-02 (no tests) is the blocker for checking the others. Once R-02 is in place, the fixes for R-01 and R-08 can be verified.

**Evidence:** `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/appsettings.json`, `.template.config/template.json`, `EFBoilerplate/EF/AppDbContext.cs`, `README.md`, `git log` (commits `4b434a7` and `729b1c5`)
