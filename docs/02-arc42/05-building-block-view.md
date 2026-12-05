# 5. Building block view

This section shows how the code is split into building blocks. The diagrams are in the C4 model, and this section links to them.

## Level 1: whole system

The Web Application is the whole runtime system. It is split into the blocks below. The project template packages the repo, and the project definition lists the packages. See [C4 Level 2: Container](../03-c4-model/02-container.md) for how the containers connect, and [C4 Level 3: Component](../03-c4-model/03-component.md#web-application) for the components.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Host and configuration | Builds the web host, registers the DbContext and the MVC services, sets the request pipeline, reads the connection string | `EFBoilerplate/Program.cs`, `EFBoilerplate/appsettings.json`, `EFBoilerplate/Properties/launchSettings.json` |
| Product Controller | Handles the product actions and returns views or redirects | `EFBoilerplate/Controllers/ProductController.cs` |
| Home Controller | Home, Privacy and Error pages | `EFBoilerplate/Controllers/HomeController.cs` |
| Razor Views | Render the HTML for each page, with the shared layout and the validation partial | `EFBoilerplate/Views/` |
| Data Context (AppDbContext) | `DbContext` with one `DbSet` per table | `EFBoilerplate/EF/AppDbContext.cs` |
| Models | One class per table, with validation attributes | `EFBoilerplate/Models/` |
| Static Assets | Bootstrap, jQuery, jQuery validation, the site stylesheet and script | `EFBoilerplate/wwwroot/` |
| Project template | Packages the repo as a `dotnet new` template, renames the project and excludes build output | `.template.config/template.json` |
| Project definition | Target framework, nullable and implicit-usings settings, NuGet packages | `EFBoilerplate/EFBoilerplate.csproj` |

## Level 2: Product area

The product area is the only complete CRUD slice. It is the pattern to copy. Its C4 component view is in [C4 Level 3](../03-c4-model/03-component.md#web-application).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| `ProductController` | Index, Details, Create (GET and POST), Edit (GET), Update (POST), Delete (GET), and DeleteConfirmed (POST, mapped to the name `Delete`) | `EFBoilerplate/Controllers/ProductController.cs` |
| Product views | Index, Details, Create, Edit and Delete pages | `EFBoilerplate/Views/Product/` |
| `Product` model | Fields `id`, `name`, `description`, `price`, `stock` and `category`, with validation | `EFBoilerplate/Models/Product.cs` |
| `AppDbContext` product set | Queries and saves `products` rows | `EFBoilerplate/EF/AppDbContext.cs` |

## Other entities

| Building block | Status | Source path |
|----------------|--------|-------------|
| `Student` model and `student` DbSet | The model and DbSet exist. No controller or views. | `EFBoilerplate/Models/Student.cs` |
| `Employee` model and `employee` DbSet | The model and DbSet exist. No controller or views. | `EFBoilerplate/Models/Employee.cs` |
| Shared layout | Navigation bar and footer. The links are Home, Products and Privacy. | `EFBoilerplate/Views/Shared/_Layout.cshtml` |

## Interfaces

HTTP routes of the Product Controller. The default route is `{controller=Home}/{action=Index}/{id?}`, so these paths are the ones the README lists.

| URL | Action |
|-----|--------|
| `GET /product` | List all products |
| `GET /product/details/5` | Show one product |
| `GET /product/create`, then `POST /product/create` | Show the form, then add a product |
| `GET /product/edit/5`, then `POST /product/update/5` | Show the form, then change a product |
| `GET /product/delete/5`, then `POST /product/delete/5` | Ask "are you sure?", then delete |

**Evidence:** `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Controllers/HomeController.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/Models/`, `EFBoilerplate/Views/`, `EFBoilerplate/wwwroot/`, `.template.config/template.json`, `EFBoilerplate/EFBoilerplate.csproj`
