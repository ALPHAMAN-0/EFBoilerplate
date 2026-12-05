# ADR-0005: Keep the database password out of git

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

`EFBoilerplate/appsettings.json` holds a placeholder password. The `.gitignore` file lists appsettings.Development.json with the comment "Holds your real database password". The README tells the reader to put the real SA password in that file. The README also says the template copies that file into every new project. `.template.config/template.json` does not exclude it, so a local copy would be copied.

## Decision

The real database password lives only in a local appsettings.Development.json file that git ignores. The committed `EFBoilerplate/appsettings.json` keeps a placeholder value.

## Alternatives Considered

### Alternative 1: .NET user secrets
- **Pros**: Kept outside the project folder.
- **Cons**: One more setup step that the README does not describe.
- **Why not**: (inferred) Not used in the repo.

### Alternative 2: Environment variables
- **Pros**: Standard for hosted apps. Read from the environment, so no file is needed.
- **Cons**: More setup for each student or reader.
- **Why not**: (inferred) The README prefers a single file.

### Alternative 3: A cloud secret store
- **Pros**: Central management and rotation.
- **Cons**: Needs a cloud account. Too much for local lab use.
- **Why not**: (inferred) The repo is for local development.

## Consequences

### Positive
- The password stays out of commits, as long as the ignore rule is in place.

### Negative
- Readers must edit a file by hand.
- The README asks readers to connect as the SA login.

### Risks
- The template copies a local appsettings.Development.json into generated projects, so a real password can spread. Excluding that file in `.template.config/template.json` would reduce this risk. This is a proposed mitigation, not something the repo does today.
