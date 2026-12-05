---
status: accepted
date: 2026-10-15
decision-makers: project maintainers
---

# ADR-0007: Distribute the project as a `dotnet new` template

## Context and Problem Statement

The repo is meant to be copied into new projects for students and developers, and each copy needs its own name and namespace. How should the project be shared so that a reader gets a renamed, working copy with one command? `.template.config/template.json` defines the template with the short name `efmvc`, the source name `EFBoilerplate`, and a list of files to exclude.

## Decision Drivers

* A new project should get its own name with one command (README)
* Build output and personal IDE files should not be copied (inferred)

## Considered Options

* A `dotnet new` template installed from the repo
* Clone the repo and rename the project by hand
* A NuGet template package published from a registry

## Decision Outcome

Chosen option: "A `dotnet new` template installed from the repo", because `dotnet new install` and `dotnet new efmvc -n <Name>` do the renaming in one command, and the template needs no registry.

### Consequences

* Good, because every name and namespace in the copy is renamed by one command.
* Good, because the template excludes build output, IDE folders and the README from copies.
* Bad, because the exclude list does not cover the git-ignored `appsettings.Development.json`, so a real password can be copied (see [ADR-0005](0005-keep-database-password-out-of-git.md)).
* Bad, because a template change needs the template to be installed again to take effect (inferred).

### Confirmation

`.template.config/template.json` exists, and its `shortName` is `efmvc`. The README gives the `dotnet new install` and `dotnet new efmvc -n` steps.

## Pros and Cons of the Options

### Clone the repo and rename the project by hand

* Good, because there is no template step.
* Bad, because every name and namespace must be changed by hand, which is error-prone (inferred).
* Why not: (inferred) The README is written for a one-command setup.

### A NuGet template package published from a registry

* Good, because the template can be installed from a feed.
* Bad, because it needs a package feed and a release process that the repo does not have.
* Why not: (inferred) No package feed is set up in the repo.

## More Information

Evidence: `.template.config/template.json`, `README.md`. The earliest git evidence is commit `8ea7ed8` (2026-10-15), the first commit of the template. The original reasoning was not recorded, so the drivers and the rejected options are reconstructed (inferred). This decision was not recorded as an ADR before, and was added on 2026-12-06 as a missing significant decision.
