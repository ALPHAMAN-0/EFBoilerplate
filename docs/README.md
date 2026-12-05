# EFBoilerplate documentation

This folder holds the project documentation. It follows the docs-as-code approach: the docs are Markdown files in the repo, next to the code they describe.

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | The architecture docs, in 12 arc42 sections. Start with the [arc42 index](architecture/README.md). |
| [adr/](adr/README.md) | Architecture decision records. [Index](adr/README.md) and [template](adr/template.md). |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement, its design, code, tests and status. |

The top-level [README](../README.md) explains how to install and use the template.

## Docs as code

These rules apply to every change in this repo.

1. **Docs live in the repo.** They sit next to the code. Write them as Markdown, with Mermaid diagrams for structure and flow.
2. **Docs change in the same pull request as the code.** A change to a controller, model, configuration or package that changes what the docs say must update the docs in that pull request.
3. **New architectural decisions get a new ADR.** Use [template.md](adr/template.md) and the next free number. Do not rewrite an accepted ADR. To change a decision, write a new ADR that supersedes the old one, and mark the old one as superseded.
4. **The traceability matrix gets a row for every new requirement.** Add the requirement, its source, its design link, its code paths and its tests. Use the `FR-` prefix for functional requirements and `NFR-` for non-functional ones.
5. **Only real paths in backticks.** Every backticked path in the docs must exist in the repo.
6. **No secrets in docs.** Name environment variables and settings, but never give their values.

## Current state

The docs were reconstructed from the code on 2026-12-05. The repo has no test project, no CI workflow and no Dockerfile. Nothing was run to produce these docs. Where the README and the code disagree, the docs follow the code, and the difference is listed in [arc42 §11](architecture/11-risks-and-technical-debt.md).
