# 10. Quality requirements

This section lists the quality goals as scenarios. The requirement IDs point to the [traceability matrix](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Sec["Security"]
    Q --> Maint["Maintainability"]
    Q --> Use["Usability"]
    Q --> Rel["Reliability"]
    Q --> Test["Testability"]
    Q --> Perf["Performance efficiency"]
    Sec --> Forgery["QS-01 Forged form posts rejected"]
    Sec --> Secrets["QS-02 Real password not in git"]
    Sec --> Errors["QS-03 Generic error page outside Development"]
    Maint --> Copy["QS-04 New CRUD by copying the Product pattern"]
    Use --> Run["QS-05 Template runs in a few documented steps"]
    Rel --> Valid["QS-06 Invalid form does not save"]
    Test --> Auto["QS-07 Automated regression checks"]
    Perf --> Page["QS-08 Product list with many rows"]
```

## Quality scenarios

The repo states no numeric targets. Where a target is not defined, the measure says so. The "Evidence" in each measure is a static reading of the code. Nothing was run.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security | A POST to the product create URL arrives without a valid anti-forgery token. | The request is rejected by `ValidateAntiForgeryToken` on `Create` (`EFBoilerplate/Controllers/ProductController.cs`). Met by code (static reading). | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Security | The real password file is in a clone. | `git status` does not list it, because `.gitignore` ignores `appsettings.Development.json`. Met by configuration (static reading). | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Security | An unexpected error happens outside Development. | The user sees the Home Error page, not a stack trace (`EFBoilerplate/Program.cs`). Met by code (static reading). | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Maintainability | A developer adds CRUD for another table. | The README lists three steps for the students table. The student and employee pages do not exist yet. Target not defined. | [NFR-08](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Usability | A developer runs the template for the first time. | The README steps: install the .NET 10 SDK, start SQL Server, install the template, `dotnet run`, open the product page. Target not defined. Not verified (needs Docker and the SDK). | [NFR-09](../05-rtm/README.md#non-functional-requirements) |
| QS-06 | Reliability | A product form has a missing required field. | The Create view is shown again with errors, and no row is added (`EFBoilerplate/Controllers/ProductController.cs`). Met by code (static reading). | [FR-06](../05-rtm/README.md#functional-requirements) |
| QS-07 | Testability | A change to a controller is checked automatically. | Target not defined. No test project exists. Not met. | None (no requirement ID for testing) |
| QS-08 | Performance | The product list has many rows. | `Index` loads all rows with no paging. Target not defined. Not met. | None (no requirement ID for performance) |

## Notes

- QS-01 and QS-06 rely on framework defaults. Reading the code shows them, but no test confirms them.
- QS-07 and QS-08 are not met today. They are listed so that the gaps are visible. See [§11](11-risks-and-technical-debt.md).

**Evidence:** `EFBoilerplate/Controllers/ProductController.cs`, `EFBoilerplate/Program.cs`, `.gitignore`, `README.md`, `EFBoilerplate/Models/Product.cs`
