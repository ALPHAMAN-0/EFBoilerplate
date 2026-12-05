# 10. Quality Requirements

**Last updated:** 2026-12-05

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Sec["Security"]
    Q --> Maint["Maintainability"]
    Q --> Use["Usability and onboarding"]
    Q --> Rel["Reliability"]
    Q --> Test["Testability"]
    Q --> Perf["Performance"]
    Sec --> Forgery["Forged form posts rejected"]
    Sec --> Secrets["Real password not in git"]
    Sec --> Errors["Generic error page outside Development"]
    Maint --> Copy["New CRUD by copying the Product pattern"]
    Use --> Run["Run template in a few documented steps"]
    Rel --> Valid["Invalid form does not save"]
    Test --> Auto["Automated regression checks"]
    Perf --> Page["Product list loads"]
```

## Quality scenarios

The repo states no numeric targets. The measures below are taken from the README or the code. Where the repo states no target, the scenario says so.

| ID | Quality | Scenario | Measure | Status today |
|----|---------|----------|---------|--------------|
| QS-01 | Security | A POST to the product create URL arrives without a valid anti-forgery token. | Request is rejected by `ValidateAntiForgeryToken` (`EFBoilerplate/Controllers/ProductController.cs`). | Met by code (static reading) |
| QS-02 | Security | The real password file is in a clone. | `git status` does not list it, because of the ignore rule in `.gitignore`. | Met by config (static reading) |
| QS-03 | Security | An unexpected error happens outside Development. | The user sees the Home Error page, not a stack trace (`EFBoilerplate/Program.cs`). | Met by code (static reading) |
| QS-04 | Maintainability | A developer adds CRUD for students. | README lists 3 steps for the students table. | Documented for an existing model. The student and employee pages do not exist yet. |
| QS-05 | Usability | A developer runs the template. | README steps: install the .NET 10 SDK, start SQL Server, install the template, `dotnet run`, open the product page. | Documented |
| QS-06 | Reliability | A product form has a missing required field. | The Create view is shown again with errors, and no row is added (`EFBoilerplate/Controllers/ProductController.cs`). | Met by code (static reading) |
| QS-07 | Testability | A change to a controller is checked automatically. | Not stated in the repo. No test project exists. | Not met |
| QS-08 | Performance | The product list has many rows. | Not stated in the repo. The Index action loads all rows with no paging. | Not met (no paging, no target stated) |

## Notes

- Scenarios QS-01 and QS-06 depend on framework defaults. Static reading shows them, but no test confirms them.
- The status column is a static reading. Nothing was run.
