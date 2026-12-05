# 1. Introduction and Goals

**Last updated:** 2026-12-05

## Purpose

EFBoilerplate is a `dotnet new` template for an ASP.NET Core MVC application with Entity Framework Core. It has a complete CRUD flow for products, and it connects to SQL Server running in Docker. People create a new project from the template and extend it. The README uses a project named `Lab5` as its example, so the template is probably used for course lab work (inferred).

## Key features

- Product list, details, create, edit and delete pages, with validation and anti-forgery tokens. See [§5](05-building-block-view.md).
- Data model and `DbSet` for the `students` and `employees` tables. The models exist, but they have no controller or views yet.
- Template packaging: `dotnet new efmvc` creates a renamed copy of the project.
- Connection to a local SQL Server database called `section_b`.

## Requirements overview

The full list of requirements is in the [traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

| Priority | Quality goal | Why it matters |
|----------|--------------|----------------|
| 1 | Easy to copy and extend | The README shows how to add CRUD for another table. |
| 2 | Secrets stay out of git | The README says the real password is never committed. |
| 3 | Safe form posts | Forms use anti-forgery tokens and model validation. |
| 4 | Runs locally with few steps | Needs .NET 10 SDK and a Docker SQL Server. |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository maintainers | Keep the template correct and documented. |
| Template users (students or developers, inferred) | Create a working CRUD project quickly. |
| Database administrators (inferred) | Own the SQL scripts in the separate docker-sqlserver repository. |
