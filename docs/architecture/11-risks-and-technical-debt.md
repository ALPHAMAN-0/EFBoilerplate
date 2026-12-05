# 11. Risks and Technical Debt

**Last updated:** 2026-12-05

Each item comes from reading the code. The mitigations are suggestions. None of them is in the repo yet.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | `Create` binds the whole `Product` model, so a client can send an `id` value. | `EFBoilerplate/Controllers/ProductController.cs`, `Create(Product product)`. `Update` copies only the form fields. | Bind only the form fields on `Create`, for example with a `[Bind]` attribute or a separate input model. |
| R-02 | No automated tests. | No test project in the repo. | Add a test project for the controllers, using a test database. |
| R-03 | Most database calls are synchronous. | `FirstOrDefault`, `SaveChanges` and `Remove` in `EFBoilerplate/Controllers/ProductController.cs`. Only `Index` is async. | Use the async variants, as `Index` does. |
| R-04 | Database save errors are not handled. | No try and catch around `SaveChanges`. | Catch `DbUpdateException` and show a message. |
| R-05 | Price is a `double`, which can round money values. | `EFBoilerplate/Models/Product.cs`. The SQL column type is in the external scripts. | Use `decimal` and set the column type in the SQL scripts. |
| R-06 | The product list has no paging. | `Index` loads all rows with `ToListAsync`. | Add paging when tables grow. |
| R-07 | The schema is kept outside this repo, so the model and the database can drift apart. | [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md) and the comment in `EFBoilerplate/EF/AppDbContext.cs`. | Keep the SQL scripts with the template, or use EF Core migrations. |
| R-08 | The template copies a local appsettings.Development.json, so a real password can end up in a generated project. | `.template.config/template.json` does not exclude that file. See [ADR-0005](../adr/0005-keep-database-password-out-of-git.md). | Exclude that file in the `sources` exclude list of `.template.config/template.json`. |
| R-09 | The README tells readers to connect as the SA login, and the connection string sets `TrustServerCertificate=True`. | `EFBoilerplate/appsettings.json` placeholder and the README. | Use a least-privilege login. Do not turn off certificate checks outside local use. |
| R-10 | `AllowedHosts` is `*`. | `EFBoilerplate/appsettings.json`. | List the host names for any non-local environment. |
| R-11 | The README describes parts that the code does not have: ASP.NET Identity, a service layer, PostgreSQL, and student and employee pages. | `README.md` diagram and table. | Update the README, or mark these as planned. |
| R-12 | Student and Employee have models and `DbSet`s but no controllers or views. | `EFBoilerplate/Models/Student.cs`, `EFBoilerplate/Models/Employee.cs`, `EFBoilerplate/EF/AppDbContext.cs`. | Add them with the steps in the README, or document them as examples only. |

## Top three to act on

1. R-01: the `id` over-post is the only input-handling issue that changes data.
2. R-08: a secret can leave the machine through the template.
3. R-02: without tests, the other items cannot be checked.
