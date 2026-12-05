---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# ADR-0006: Pin System.Security.Cryptography.Pkcs to a patched version

## Context and Problem Statement

`Microsoft.EntityFrameworkCore.SqlServer` brings in `System.Security.Cryptography.Pkcs` at version 9.0.11 as a transitive dependency. A comment in `EFBoilerplate/EFBoilerplate.csproj` says that version has known vulnerabilities. Which version of the package should the project use? The comment does not name the vulnerabilities, and this record does not either.

## Decision Drivers

* The vulnerable transitive version must not be used
* The fix should be visible in the project file

## Considered Options

* Reference version 10.0.13 directly, so it replaces the older version
* Wait for the SQL Server package to update
* Drop the SQL Server package

## Decision Outcome

Chosen option: "Reference version 10.0.13 directly", because the vulnerable version stays in use until the SQL Server package updates, and the fix is visible in the project file with a comment.

### Consequences

* Good, because the fix is visible in `EFBoilerplate/EFBoilerplate.csproj`, and a comment explains it.
* Bad, because the pin must be changed by hand when the EF Core version changes.

### Confirmation

`EFBoilerplate/EFBoilerplate.csproj` has `<PackageReference Include="System.Security.Cryptography.Pkcs" Version="10.0.13" />` and a comment above it. Nothing in the repo checks that the pin is still current.

## Pros and Cons of the Options

### Wait for the SQL Server package to update

* Good, because no manual pin is needed.
* Bad, because the vulnerable version stays in use until then.
* Why not: (inferred) The repo chose to pin it now.

### Drop the SQL Server package

* Good, because it removes the dependency that brings in the old version.
* Bad, because the project cannot reach SQL Server.
* Why not: SQL Server is required by [ADR-0003](0003-use-ef-core-with-sql-server.md).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `EFBoilerplate/EFBoilerplate.csproj`. The date was corrected from unknown to 2026-10-15, the first git commit of the template (`8ea7ed8`), which already had the pin. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: the pinned version can fall behind future security fixes if nobody reviews it. See [arc42 §8](../02-arc42/08-crosscutting-concepts.md).
