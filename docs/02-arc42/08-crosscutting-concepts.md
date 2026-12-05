# 8. Crosscutting concepts

This section describes the concepts that cut across the blocks: persistence, validation, errors, security, logging and routing. Only concepts the code has are covered.

## Persistence

- Entity Framework Core with the SQL Server provider. `AppDbContext` is registered in `EFBoilerplate/Program.cs` with `UseSqlServer`.
- Models map to tables with `[Table("...")]`: `products`, `students` and `employees`.
- The schema is not tracked in this repo. The tables come from the external SQL scripts ([ADR-0004](../04-adr/0004-create-schema-with-sql-scripts-not-migrations.md)).
- Only the Index action uses an async query. Details, Edit, Update, Delete and the write paths use synchronous calls (`FirstOrDefault`, `SaveChanges`, `Remove`).
- Each write is one `SaveChanges` call. The code opens no explicit transaction.

Evidence: `EFBoilerplate/Program.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/Controllers/ProductController.cs`.

## Validation

- Data annotations on the models. `Product`: `name`, `price`, `stock` and `category` are `[Required]` with messages. `description` is optional. `Student`: `name` and `dept` are required. `Employee`: `email`, `name`, `designation` and `salary` are required, and `email` has `[EmailAddress]`.
- Server side: `ModelState.IsValid` is checked in Create and Update. An invalid Update shows the Edit view again.
- Client side: `EFBoilerplate/Views/Shared/_ValidationScriptsPartial.cshtml` loads jQuery validation. The Create and Edit pages include it.

Evidence: `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/Models/Student.cs`, `EFBoilerplate/Models/Employee.cs`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Shared/_ValidationScriptsPartial.cshtml`.

## Error handling

- Outside Development, `UseExceptionHandler("/Home/Error")` shows the error page. `UseHsts` is also on. Source: `EFBoilerplate/Program.cs`.
- The `Error` action in `EFBoilerplate/Controllers/HomeController.cs` sets no-store caching and passes a request ID to `EFBoilerplate/Models/ErrorViewModel.cs`.
- A missing row returns `NotFound()` in Details, Edit, Update, Delete and DeleteConfirmed.
- Database errors are not caught in the controllers. They reach the exception handler.

Evidence: `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/HomeController.cs`, `EFBoilerplate/Models/ErrorViewModel.cs`, `EFBoilerplate/Controllers/ProductController.cs`.

## Security

- Anti-forgery: `[ValidateAntiForgeryToken]` is on all three POST actions: Create, Update and DeleteConfirmed.
- HTTPS: `UseHttpsRedirection` is on in all environments.
- Secrets: the real password is kept in a git-ignored local file ([ADR-0005](../04-adr/0005-keep-database-password-out-of-git.md)). The committed `appsettings.json` has a placeholder value.
- Dependencies: `System.Security.Cryptography.Pkcs` 10.0.13 is pinned ([ADR-0006](../04-adr/0006-pin-pkcs-package-version.md)).
- Transport: the placeholder connection string sets `TrustServerCertificate=True`. This turns off certificate checks and is only appropriate for local use ([R-09](11-risks-and-technical-debt.md)).
- Authentication and authorisation: Not applicable: none are implemented. The README diagram mentions ASP.NET Identity, but the code does not use it.

Evidence: `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/appsettings.json`, `.gitignore`.

## Logging

- ASP.NET Core default logging, configured in `EFBoilerplate/appsettings.json`.
- No custom logging calls exist in the repo.

Evidence: `EFBoilerplate/appsettings.json`.

## Routing

- Conventional routing from one route in `EFBoilerplate/Program.cs`: `{controller=Home}/{action=Index}/{id?}`.
- Static assets are served with `MapStaticAssets`.

Evidence: `EFBoilerplate/Program.cs`.

## UI conventions

- The Bootstrap layout is in `EFBoilerplate/Views/Shared/_Layout.cshtml`.
- Each page sets its title with `ViewData["Title"]`.
- Forms use tag helpers (`asp-for`, `asp-action`, `asp-validation-for`).

## Testing approach

Not applicable: the repo has no test project, and no test runs in CI (see [§11](11-risks-and-technical-debt.md)).

**Evidence:** `EFBoilerplate/Program.cs`, `EFBoilerplate/Views/Shared/_Layout.cshtml`, `EFBoilerplate/Views/Product/Create.cshtml`
