# 4. Solution strategy

| Choice | Why (source) | Decision |
|--------|--------------|----------|
| FastAPI for the HTTP API | Typed request models and automatic OpenAPI docs (inferred) | [ADR-0002](../adr/0002-use-fastapi-for-the-http-api.md) |
| SQLModel for models and tables | One class serves as Pydantic schema and SQLAlchemy table (`burgerCodeEmployes/models.py`) | [ADR-0003](../adr/0003-use-sqlmodel-for-models-and-persistence.md) |
| SQLite file by default | Self-contained, no database server (README.md) | [ADR-0004](../adr/0004-use-sqlite-as-default-database.md) |
| Hours stored at clock-out | Reports and tip splits read a stored number (`burgerCodeEmployes/app.py`) | [ADR-0005](../adr/0005-store-shift-hours-at-clock-out.md) |
| Flat package layout | Three small modules, one app file (`burgerCodeEmployes/`) | Not recorded as ADR: trivial at this size. |

Quality goals are met as follows:

- Simplicity: one process, one file, few dependencies.
- Local data: no outbound calls.
- Arithmetic: hours and pay are computed in one place each (`burgerCodeEmployes/app.py`).
