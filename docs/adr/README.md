# Architecture Decision Records

Format: Nygard style, see [template.md](template.md). Decisions are backfilled from the code on 2026-12-05 where marked. Dates are unknown because the repo does not record them.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | unknown |
| [0002](0002-use-fastapi-for-the-http-api.md) | Use FastAPI for the HTTP API | accepted | unknown |
| [0003](0003-use-sqlmodel-for-models-and-persistence.md) | Use SQLModel for models and persistence | accepted | unknown |
| [0004](0004-use-sqlite-as-default-database.md) | Use SQLite as the default database | accepted | unknown |
| [0005](0005-store-shift-hours-at-clock-out.md) | Store shift hours at clock-out | accepted | unknown |

To add a decision, copy [template.md](template.md) to the next number. Never rewrite an accepted ADR. Supersede it with a new one and update its status.
