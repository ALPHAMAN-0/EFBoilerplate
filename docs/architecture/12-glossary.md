# 12. Glossary

**Last updated:** 2026-12-05

| Term | Meaning in this repo |
|------|----------------------|
| ADR | Architecture Decision Record. A short file that records one decision. See [ADR index](../adr/README.md). |
| Anti-forgery token | A value in each form that proves the form came from this site. Checked by `[ValidateAntiForgeryToken]`. |
| arc42 | The architecture documentation template that this set follows. See [§1](01-introduction-and-goals.md). |
| CRUD | Create, read, update and delete. The product pages are a CRUD example. |
| Data annotation | An attribute such as `[Required]` or `[EmailAddress]` on a model property, used for validation. |
| `DbContext` | The EF Core class that connects models to the database. Here it is `AppDbContext`. |
| `DbSet` | A property on the `DbContext` that stands for one table, for example `product`. |
| Entity Framework Core (EF Core) | The .NET object-relational mapper used for data access. |
| Migration | An EF Core change script that is generated from model changes. Not used here. See [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md). |
| Model binding | The framework copies form values into a model object for an action. |
| `ModelState` | The validation state of the bound model. Checked with the IsValid property. |
| Razor view | A cshtml file that mixes HTML and C# to render a page. |
| RTM | Requirements traceability matrix. See [requirements](../requirements/traceability-matrix.md). |
| SA login | The built-in SQL Server administrator account. The README uses it for the local connection. |
| `dotnet new` template | A project template packaged from this repo with `.template.config/template.json`. |
| Mermaid | A text syntax for diagrams. GitHub renders it in Markdown. |
| Tag helper | A Razor element such as `asp-action` that generates links or form attributes. |
