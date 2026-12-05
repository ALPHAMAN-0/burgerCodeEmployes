# Architecture Decision Records

This folder records the significant technical decisions of burgerCodeEmployes in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-fastapi-for-the-http-api.md) | Use FastAPI for the HTTP API | accepted | 2026-09-20 |
| [0003](0003-use-sqlmodel-for-models-and-persistence.md) | Use SQLModel for models and persistence | accepted | 2026-09-20 |
| [0004](0004-use-sqlite-as-default-database.md) | Use SQLite as the default database | accepted | 2026-09-20 |
| [0005](0005-store-shift-hours-at-clock-out.md) | Store shift hours at clock-out | accepted | 2026-09-20 |

ADR-0002 to ADR-0005 were backfilled from the code. Their dates are the first git evidence, the first commit `336eecc`. ADR-0001 is dated by the commit that added this folder, `44030cc`.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the commit lands on `main` (or the pull request is merged), and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
