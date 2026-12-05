# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated record of this decision exists in the repo.

## Context

The repo has a small API with several choices that are not obvious from the code alone. These include the framework, the ORM, the database default and the way hours are stored. Future changes need a record of why these choices were made. Without one, a change may undo a choice without anyone noticing.

## Decision

We record architecture decisions as short Markdown files in `docs/adr/`, using the Nygard format from adr.github.io. Each file is numbered and never rewritten once accepted. A later decision supersedes an earlier one.

## Alternatives Considered

### Alternative 1: Keep decisions in the README only
- **Pros**: Nothing extra to maintain.
- **Cons**: The README describes what the system does, not why. Decisions get lost in edits.
- **Why not**: (inferred) The README has no decision history today.

### Alternative 2: Use a wiki or issue tracker
- **Pros**: Easy to edit and discuss.
- **Cons**: Not in the repo, so it is not reviewed with code changes. It can drift from the code.
- **Why not**: (inferred) The docs-as-code rule keeps docs in the same pull request as the code.

## Consequences

### Positive
- New maintainers can see why the main choices were made.
- Each decision is reviewed with the code that implements it.

### Negative
- Each significant change needs one more file.

### Risks
- Backfilled ADRs record reasons inferred from code. Some reasons may be wrong.
