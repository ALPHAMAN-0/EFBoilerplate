# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. 2026-12-05 is the date this record was written, because no earlier file in the repo shows when decisions were first recorded.

## Context

The repo is a `dotnet new` template. Its design choices are visible in the code, but the reasons for them are not written down. The README explains how to use the template, not why it is built this way. Some reasons are only hinted at, in comments such as the one in the project file about a vulnerable package. People who copy the template need to know these reasons before they change the design. Decisions made in code review are easy to lose.

## Decision

We record architecture decisions as numbered Markdown files in `docs/adr/`, in the format of Michael Nygard's ADRs (see adr.github.io). Each file covers one decision. Accepted ADRs are not rewritten. A new ADR supersedes an old one.

## Alternatives Considered

### Alternative 1: No written decision records
- **Pros**: No upkeep.
- **Cons**: Reasons stay in people's heads. The next change may undo a decision without knowing why.
- **Why not**: (inferred) The repo has no decision records, and the docs-as-code brief asks for them.

### Alternative 2: Decisions kept in an external wiki or issue tracker
- **Pros**: Easy to edit in a browser.
- **Cons**: Not versioned with the code. Not reviewed in the same pull request as the change.
- **Why not**: (inferred) The docs-as-code rules require docs to change in the same pull request as the code.

## Consequences

### Positive
- Decisions are versioned with the code and reviewed with it.
- New readers can find the reason for a design choice in one place.

### Negative
- Each new decision needs a new file, which takes effort.

### Risks
- An ADR can go stale if nobody marks it superseded when the design changes.
