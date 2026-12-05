---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# ADR-0005: Keep the database password out of git

## Context and Problem Statement

The app needs the SQL Server password to connect, and the repo is public and used as a template. Where does the real password live, so that it never reaches git? `EFBoilerplate/appsettings.json` holds a placeholder password. `.gitignore` lists `appsettings.Development.json` with the comment "Holds your real database password". The README tells the reader to put the real password in that file, and to use the SA login for the local database.

## Decision Drivers

* Readers need a simple, local setup (inferred)
* A real password must never be committed
* The same setup must work for every project made from the template

## Considered Options

* A local `appsettings.Development.json` that git ignores
* .NET user secrets
* Environment variables
* A cloud secret store

## Decision Outcome

Chosen option: "A local `appsettings.Development.json` that git ignores", because the README uses a single file, and it works without a cloud account. The real database password lives only in that file. The committed `EFBoilerplate/appsettings.json` keeps a placeholder value.

### Consequences

* Good, because the password stays out of commits, as long as the ignore rule is in place.
* Bad, because readers must edit a file by hand.
* Bad, because the README asks readers to connect as the SA login.

### Confirmation

`.gitignore` contains the line `appsettings.Development.json`. `EFBoilerplate/appsettings.json` holds only a placeholder value. The file list in the repo has no `appsettings.Development.json`.

## Pros and Cons of the Options

### .NET user secrets

* Good, because the secret is kept outside the project folder.
* Bad, because it is one more setup step that the README does not describe.
* Why not: (inferred) It is not used in the repo.

### Environment variables

* Good, because they are standard for hosted apps, and no file is needed.
* Bad, because they need more setup for each student or reader.
* Why not: (inferred) The README prefers a single file.

### A cloud secret store

* Good, because it gives central management and rotation.
* Bad, because it needs a cloud account, which is too much for local lab use.
* Why not: (inferred) The repo is for local development.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.gitignore`, `EFBoilerplate/appsettings.json`, `README.md`, `.template.config/template.json`. The date was corrected from unknown to 2026-10-15, the first git commit of the template (`8ea7ed8`), which already had the ignore rule. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: the template copies a local `appsettings.Development.json` into generated projects, so a real password can spread. `.template.config/template.json` does not exclude that file. Excluding it would reduce the risk. This is a proposed mitigation, not something the repo does today. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).
