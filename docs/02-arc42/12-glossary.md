# 12. Glossary

This section defines the domain and technical terms used in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision. See the [ADR index](../04-adr/README.md). |
| Anti-forgery token | A value in each form that proves the form came from this site. Checked by `[ValidateAntiForgeryToken]`. |
| arc42 | The architecture documentation template that these docs follow. See [§1](01-introduction-and-goals.md). |
| C4 model | A set of architecture diagrams at four zoom levels: context, container, component and code. See the [C4 model](../03-c4-model/README.md). |
| Container (C4) | A part that runs or stores data separately, such as the Web Application or the database. It is not the same as a Docker container. |
| CRUD | Create, read, update and delete. The product pages are a CRUD example. |
| Data annotation | An attribute such as `[Required]` or `[EmailAddress]` on a model property, used for validation. |
| `DbContext` | The EF Core class that connects models to the database. Here it is `AppDbContext`. |
| `DbSet` | A property on the `DbContext` that stands for one table, for example `product`. |
| `dotnet new` template | A project template packaged from this repo with `.template.config/template.json`. See [ADR-0007](../04-adr/0007-distribute-as-dotnet-new-template.md). |
| EF Core | Entity Framework Core. The .NET object-relational mapper used for data access. |
| MADR | Markdown Architectural Decision Records, the format used for the ADRs here. See [template](../04-adr/template.md). |
| Mermaid | A text syntax for diagrams. GitHub renders it in Markdown. |
| Migration | An EF Core change script that is generated from model changes. Not used here. See [ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md). |
| Model binding | The framework copies form values into a model object for an action. |
| `ModelState` | The validation state of the bound model. Checked with the `IsValid` property. |
| Razor view | A `.cshtml` file that mixes HTML and C# to render a page. |
| RTM | Requirements traceability matrix. See the [traceability matrix](../05-rtm/README.md). |
| SA login | The built-in SQL Server administrator account. The README uses it for the local connection. |
| Tag helper | A Razor element such as `asp-action` that generates links or form attributes. |
| Web Application | The ASP.NET Core MVC app that the template generates and that runs on the developer machine. See [C4 Level 2](../03-c4-model/02-container.md). |

**Evidence:** `README.md`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `.template.config/template.json`
