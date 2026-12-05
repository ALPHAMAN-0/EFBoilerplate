# ADR-0002: Use ASP.NET Core MVC with Razor views

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The project uses the Web SDK (`Microsoft.NET.Sdk.Web`) and targets net10.0. `EFBoilerplate/Program.cs` calls `AddControllersWithViews`. Controllers such as `EFBoilerplate/Controllers/ProductController.cs` return Razor views, and forms use the `asp-action` tag helper. The README describes the template as a CRUD starting point for lab exercises. Forces (inferred): the template should show a complete CRUD flow with few moving parts, and it should need little client-side code.

## Decision

We use ASP.NET Core MVC with server-rendered Razor views for the user interface. Controllers live in `EFBoilerplate/Controllers/` and views in `EFBoilerplate/Views/`.

## Alternatives Considered

### Alternative 1: ASP.NET Core Web API with a separate single-page front end
- **Pros**: Client and server can be built and deployed apart. The API can serve other clients.
- **Cons**: Two projects or two toolchains. More setup for a first CRUD example.
- **Why not**: (inferred) The template is meant to be one project that runs with a single command.

### Alternative 2: Razor Pages
- **Pros**: Page-focused, with less ceremony than controllers.
- **Cons**: A different convention from the controller and view pattern that the README describes.
- **Why not**: (inferred) The README and the existing code use controllers and views.

### Alternative 3: Blazor
- **Pros**: UI written in C#.
- **Cons**: More concepts for a first project.
- **Why not**: (inferred) Not needed for a server-rendered CRUD example.

## Consequences

### Positive
- One project, one run command.
- Forms get anti-forgery checks and validation messages from the framework.

### Negative
- The repo has no JSON or API endpoints. Non-browser clients cannot use the data.

### Risks
- If an API is needed later, controllers that mix UI and data access will need to be split.
