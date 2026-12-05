# 1. Introduction and goals

This section says what EFBoilerplate is for, what it does, and which qualities matter most.

## Purpose

EFBoilerplate is a `dotnet new` template for an ASP.NET Core MVC application with Entity Framework Core. It has a complete CRUD flow for products and connects to SQL Server running in Docker. A developer creates a new project from the template and extends it. The README uses a project named `Lab5` as its example, so the template is probably used for course lab work (inferred).

## Requirements overview

Key features:

- Product list, details, create, edit and delete pages. Forms show validation messages and use anti-forgery tokens (FR-01 to FR-06).
- A home page and a privacy page (FR-13).
- A data model and a `DbSet` for the `students` and `employees` tables. There are no pages for them yet (FR-07, FR-08).
- Packaging as a `dotnet new` template, so `dotnet new efmvc -n <Name>` creates a renamed project (FR-09).
- A connection to the local SQL Server database `section_b` (FR-10).

The full list of requirements, with their status, is in the [traceability matrix](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Security | Forms reject forged posts, and the real password stays out of git. The README says so. | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements), [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| 2 | Maintainability | A new table is added by copying the product pattern. The README shows the steps. | [NFR-08](../05-rtm/README.md#non-functional-requirements) |
| 3 | Reliability | An invalid product form does not save a row. | [FR-06](../05-rtm/README.md#functional-requirements) |
| 4 | Usability | A developer runs the template in a few documented steps. | [NFR-09](../05-rtm/README.md#non-functional-requirements) |

The motivations come from the README and the code. None of the four goals has a number. The repo states no numeric targets.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Maintainer | Keeps the template correct, documented and safe to copy |
| Template user (student or developer, inferred) | Creates a working CRUD project quickly |
| Database administrator (inferred) | Owns the SQL scripts in the separate docker-sqlserver repository |
| Browser user | Uses the product pages of a running project |

**Evidence:** `README.md`, `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/EF/AppDbContext.cs`, `EFBoilerplate/EFBoilerplate.csproj`, `.gitignore`
