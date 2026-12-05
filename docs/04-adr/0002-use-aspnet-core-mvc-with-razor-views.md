---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# ADR-0002: Use ASP.NET Core MVC with Razor views

## Context and Problem Statement

The template has to show a complete create, read, update and delete (CRUD) flow for one table, and it has to run as one project with one command. Which web UI model should it use? The project uses the Web SDK (`Microsoft.NET.Sdk.Web`) and targets net10.0. `EFBoilerplate/Program.cs` calls `AddControllersWithViews`, and the controllers return Razor views.

## Decision Drivers

* The template should be one project that runs with one command (inferred)
* The UI should need little client-side code (inferred)
* Forms should get anti-forgery checks and validation messages from the framework

## Considered Options

* ASP.NET Core MVC with Razor views
* ASP.NET Core Web API with a separate single-page front end
* Razor Pages
* Blazor

## Decision Outcome

Chosen option: "ASP.NET Core MVC with Razor views", because it gives a complete CRUD flow in one project with server-rendered pages, and the README and the code already use controllers and views.

### Consequences

* Good, because one project and one run command cover the UI and the data access.
* Good, because forms get anti-forgery checks and validation messages from the framework.
* Bad, because the repo has no JSON or API endpoints, so non-browser clients cannot use the data.
* Bad, because if an API is needed later, controllers that mix UI and data access will need to be split (inferred).

### Confirmation

Controllers live in `EFBoilerplate/Controllers/` and return views from `EFBoilerplate/Views/`. `EFBoilerplate/Program.cs` registers `AddControllersWithViews`. The controllers return no JSON. This was checked by reading the controller files.

## Pros and Cons of the Options

### ASP.NET Core Web API with a separate single-page front end

* Good, because client and server can be built and deployed apart.
* Good, because the API can serve other clients.
* Bad, because it needs two projects or two toolchains, which is more setup for a first CRUD example.
* Why not: (inferred) The template is meant to be one project that runs with one command.

### Razor Pages

* Good, because it is page-focused, with less ceremony than controllers.
* Bad, because it is a different convention from the controller and view pattern that the README describes (inferred).

### Blazor

* Good, because the UI is written in C#.
* Bad, because it adds more concepts for a first project (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `EFBoilerplate/EFBoilerplate.csproj`, `EFBoilerplate/Program.cs`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Views/Product/Index.cshtml`. The date was corrected from unknown to 2026-10-15, the first git commit of the template (`8ea7ed8`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
