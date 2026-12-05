# C4 Level 3: Component, Web Application

This diagram zooms into the Web Application container. It shows the main components of the ASP.NET Core MVC app and how requests flow through them. It is for developers.

No component diagram for the Project template: it is one package definition file, `.template.config/template.json`. No component diagram for the SQL Server database: it is a data store with no code of its own in this repo.

## Web Application

```mermaid
flowchart TB
    visitor(["<b>Browser user</b><br/>[Person]"])
    db[("<b>SQL Server database</b><br/>[Container: SQL Server in Docker]")]
    subgraph appBoundary ["Web Application [Container: ASP.NET Core 10 MVC]"]
        host["<b>Host and configuration</b><br/>[Component: Program.cs]<br/>Registers services and the request pipeline, reads the connection string"]
        prod["<b>Product Controller</b><br/>[Component: MVC controller]<br/>Product CRUD actions, with anti-forgery checks on POST"]
        home["<b>Home Controller</b><br/>[Component: MVC controller]<br/>Home, Privacy and Error pages"]
        views["<b>Razor Views</b><br/>[Component: Razor .cshtml]<br/>Product pages, shared layout and validation partial"]
        ctx["<b>Data Context (AppDbContext)</b><br/>[Component: EF Core DbContext]<br/>One DbSet per table"]
        models["<b>Models</b><br/>[Component: C# classes]<br/>Product, Student and Employee, with data annotations"]
        static["<b>Static Assets</b><br/>[Component: wwwroot]<br/>Bootstrap, jQuery, validation scripts, site.css and site.js"]
    end

    visitor -->|"Requests product and home pages using<br/>[HTTPS]"| prod
    visitor -->|"Requests home pages using<br/>[HTTPS]"| home
    visitor -->|"Loads stylesheets and scripts using<br/>[HTTPS]"| static
    host -->|"Routes requests to"| prod
    host -->|"Routes requests to"| home
    prod -->|"Renders pages with"| views
    home -->|"Renders pages with"| views
    prod -->|"Binds and validates"| models
    prod -->|"Queries and saves through"| ctx
    ctx -->|"Maps table rows to"| models
    ctx -->|"Reads and writes rows using<br/>[SQL over TCP 1433]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class db c4container
    class host,prod,home,views,ctx,models,static c4component
    class visitor c4person
    style appBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Host and configuration | Component | ASP.NET Core host | `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json` | Registers the controllers, the DbContext and the request pipeline. Reads the connection string. |
| Product Controller | Component | MVC controller | `EFBoilerplate/Controllers/ProductController.cs` | Index, Details, Create, Edit, Update, Delete and DeleteConfirmed actions |
| Home Controller | Component | MVC controller | `EFBoilerplate/Controllers/HomeController.cs` | Home, Privacy and Error pages |
| Razor Views | Component | Razor (.cshtml) | `EFBoilerplate/Views/` | Product pages, the shared layout and the validation partial |
| Data Context (AppDbContext) | Component | EF Core `DbContext` | `EFBoilerplate/EF/AppDbContext.cs` | One `DbSet` each for `product`, `student` and `employee` |
| Models | Component | C# classes with data annotations | `EFBoilerplate/Models/` | One class per table, with `[Table]` and validation attributes |
| Static Assets | Component | Static files in `wwwroot` | `EFBoilerplate/wwwroot/` | Bootstrap, jQuery, jQuery validation, `site.css`, `site.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Browser user | Product Controller | Requests the product pages | HTTPS |
| Browser user | Home Controller | Requests the home and privacy pages | HTTPS |
| Browser user | Static Assets | Loads CSS and JavaScript | HTTPS |
| Host and configuration | Product Controller | Routes requests to | MVC routing (`{controller=Home}/{action=Index}/{id?}`) |
| Host and configuration | Home Controller | Routes requests to | MVC routing |
| Product Controller | Razor Views | Renders pages with | Razor |
| Home Controller | Razor Views | Renders pages with | Razor |
| Product Controller | Models | Binds form values to and validates | Model binding, data annotations |
| Product Controller | Data Context (AppDbContext) | Queries and saves through | EF Core |
| Data Context (AppDbContext) | Models | Maps table rows to | EF Core mapping, `[Table]` |
| Data Context (AppDbContext) | SQL Server database | Reads and writes rows | SQL over TCP 1433 |

## Not applicable as components

- Students and Employees: `Models/Student.cs` and `Models/Employee.cs` and their `DbSet`s exist, but there is no controller or view for them. They are not drawn as controllers.
- Services: the README diagram shows a service layer. No service classes exist in the repo, so none is drawn.

**Evidence:** `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Controllers/HomeController.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/Models/`, `EFBoilerplate/Views/`, `EFBoilerplate/wwwroot/`
