# 8. Crosscutting Concepts

**Last updated:** 2026-12-05

## Persistence

- Entity Framework Core with the SQL Server provider. `AppDbContext` is registered in `EFBoilerplate/Program.cs` with `UseSqlServer`.
- Models map to tables with `[Table("...")]`. The names are `products`, `students` and `employees`.
- Schema changes are not tracked in this repo. See [ADR-0004](../adr/0004-create-schema-with-sql-scripts-not-migrations.md).
- Writes use the synchronous `SaveChanges` call. Only the Index action uses an async query.

## Validation

- Data annotations on the models: `[Required]` with a message on the product fields `name`, `price`, `stock` and `category` (not `description`), and on the employee and student fields. `[EmailAddress]` is on the email property of Employee. Source: `EFBoilerplate/Models/Product.cs`, `EFBoilerplate/Models/Employee.cs`.
- Server side: the IsValid check on ModelState in the Create and Update actions.
- Client side: `EFBoilerplate/Views/Shared/_ValidationScriptsPartial.cshtml` loads jQuery validation. The Create and Edit pages include it.

## Error handling

- Outside Development, the exception handler (`UseExceptionHandler` with the Home Error route) shows the error page. `UseHsts` is also on. Source: `EFBoilerplate/Program.cs`.
- The Error action of `EFBoilerplate/Controllers/HomeController.cs` sets no-store caching and passes a request ID to `EFBoilerplate/Models/ErrorViewModel.cs`.
- Missing rows return `NotFound()`.
- Database errors are not caught in the controller. They reach the exception handler.

## Security

- Anti-forgery: `[ValidateAntiForgeryToken]` on every POST action.
- HTTPS: `UseHttpsRedirection` is on in all environments.
- Secrets: the real password is kept in a git-ignored local file ([ADR-0005](../adr/0005-keep-database-password-out-of-git.md)).
- Dependency: `System.Security.Cryptography.Pkcs` 10.0.13 is pinned ([ADR-0006](../adr/0006-pin-pkcs-package-version.md)).
- Authentication and authorisation: Not applicable: none are implemented. The README diagram mentions ASP.NET Identity, but the code does not use it.

## Logging

- ASP.NET Core default logging, configured in `EFBoilerplate/appsettings.json`.
- No custom logging calls exist in the repo.

## Routing

- Conventional routing from one route in `EFBoilerplate/Program.cs`: controller, action, then optional id, with Home and Index as defaults.
- Static assets are served with `MapStaticAssets`.

## Localisation

- Not applicable: the UI text is in English, inside the Razor views and attributes. No resource files exist.

## UI conventions

- Bootstrap layout in `EFBoilerplate/Views/Shared/_Layout.cshtml`.
- Each page sets its title with `ViewData["Title"]`.
