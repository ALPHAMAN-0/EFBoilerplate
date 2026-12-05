# ADR-0006: Pin System.Security.Cryptography.Pkcs to a patched version

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

`EFBoilerplate/EFBoilerplate.csproj` has a comment that says `Microsoft.EntityFrameworkCore.SqlServer` pulls in `System.Security.Cryptography.Pkcs` version 9.0.11, which has known vulnerabilities. The project references version 10.0.13 directly. The comment does not name the vulnerabilities, and this document does not either.

## Decision

We reference `System.Security.Cryptography.Pkcs` version 10.0.13 directly, so that version is used in place of the older version that comes in through the SQL Server package.

## Alternatives Considered

### Alternative 1: Wait for the SQL Server package to update
- **Pros**: No manual pin.
- **Cons**: The vulnerable version stays in use until then.
- **Why not**: (inferred) The repo chose to pin it now.

### Alternative 2: Drop the SQL Server package
- **Pros**: Removes the dependency that brings in the old version.
- **Cons**: The project cannot reach SQL Server.
- **Why not**: SQL Server is required by ADR-0003.

## Consequences

### Positive
- The fix is visible in the project file and explained in a comment.

### Negative
- The pin must be changed by hand when the EF Core version changes.

### Risks
- The pinned version can fall behind future security fixes if nobody reviews it.
