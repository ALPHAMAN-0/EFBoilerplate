# 5. Building Block View

**Last updated:** 2026-12-05

## Level 1: whole system

```mermaid
flowchart TD
    Host["Host and configuration"] --> Ctrl["Controllers"]
    Ctrl --> Views["Razor views"]
    Ctrl --> Models["Models"]
    Ctrl --> EF["AppDbContext"]
    Views --> Static["Static assets"]
    EF --> Models
    EF --> DB[("SQL Server")]
    Template["dotnet new template"] -.->|"packages the repo"| Host
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Host and configuration | Builds the web host, registers services and middleware, reads the connection string | `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/Properties/launchSettings.json` |
| Controllers | Handle HTTP requests and return views or redirects | `EFBoilerplate/Controllers/` |
| Razor views | Render HTML for each page | `EFBoilerplate/Views/` |
| Models | One class per table, with validation attributes | `EFBoilerplate/Models/` |
| Data access | `DbContext` with one `DbSet` per table | `EFBoilerplate/EF/AppDbContext.cs` |
| Static assets | Bootstrap, jQuery, jQuery validation, and the site stylesheet and script | `EFBoilerplate/wwwroot/` |
| Template packaging | Renames the project and excludes build output | `.template.config/template.json` |
| Project definition | Target framework and NuGet packages | `EFBoilerplate/EFBoilerplate.csproj` |

## Level 2: Product area

The product area is the only complete CRUD slice. It is the pattern to copy.

```mermaid
flowchart LR
    Index["ProductController Index"] --> IndexView["Views Product Index"]
    Details["ProductController Details"] --> DetailsView["Views Product Details"]
    Create["ProductController Create"] --> CreateView["Views Product Create"]
    Edit["ProductController Edit"] --> EditView["Views Product Edit"]
    Update["ProductController Update"] --> EditView
    Delete["ProductController Delete"] --> DeleteView["Views Product Delete"]
    DeleteConfirmed["ProductController DeleteConfirmed"] --> Index
    Index --> Ctx["AppDbContext product DbSet"]
    Create --> Ctx
    Update --> Ctx
    DeleteConfirmed --> Ctx
    Ctx --> Model["Product model"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| `ProductController` | Actions: Index, Details, Create (GET and POST), Edit, Update, Delete (GET and POST) | `EFBoilerplate/Controllers/ProductController.cs` |
| Product views | Index, Details, Create, Edit, Delete pages | `EFBoilerplate/Views/Product/` |
| `Product` model | Fields `id`, `name`, `description`, `price`, `stock`, `category`, with validation | `EFBoilerplate/Models/Product.cs` |
| `AppDbContext` product set | Query and save `products` rows | `EFBoilerplate/EF/AppDbContext.cs` |

## Other entities

| Block | Status | Source path |
|-------|--------|-------------|
| `Student` model and `student` DbSet | Model and DbSet exist. No controller or views. | `EFBoilerplate/Models/Student.cs` |
| `Employee` model and `employee` DbSet | Model and DbSet exist. No controller or views. | `EFBoilerplate/Models/Employee.cs` |
| `HomeController` | Home, Privacy and Error pages | `EFBoilerplate/Controllers/HomeController.cs` |
| Shared layout | Navigation bar and footer (links to Products, Home and Privacy only) | `EFBoilerplate/Views/Shared/_Layout.cshtml` |
