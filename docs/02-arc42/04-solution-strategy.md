# 4. Solution strategy

This section explains the main technology choices and how each quality goal from §1 is approached.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Typed HTTP API with automatic docs | FastAPI with Pydantic request models and the `/docs` page (`burgerCodeEmployes/app.py`) | [ADR-0002](../04-adr/0002-use-fastapi-for-the-http-api.md) |
| One definition for table and API schema | SQLModel classes are both Pydantic models and SQLAlchemy tables (`burgerCodeEmployes/models.py`) | [ADR-0003](../04-adr/0003-use-sqlmodel-for-models-and-persistence.md) |
| No database server to install | SQLite file by default, created at startup (`burgerCodeEmployes/app.py`) | [ADR-0004](../04-adr/0004-use-sqlite-as-default-database.md) |
| Fast reports and tip splits | Hours are computed once at clock-out and stored in `Shift.hours` | [ADR-0005](../04-adr/0005-store-shift-hours-at-clock-out.md) |
| Small code base | Flat package with one app module, one models module and one test module. Not recorded as an ADR: trivial at this size. | Not recorded as ADR |

## Decomposition

The system is one process with one module of routes and one module of models. Section 5 lists the blocks.

## How quality goals are met

- **Simplicity (goal 1):** one process, one database file, few pinned dependencies (`requirements.txt`).
- **Local data (goal 2):** no outbound calls in the code. Data stays in the SQLite file on the host.
- **Arithmetic (goal 3):** hours are computed in one place (`clock_out` in `burgerCodeEmployes/app.py`). Pay and tip shares are computed in one function each.
- **Changeability (goal 4):** not met yet. The README promises a database switch that the code does not have (R-02 in §11).

## Deployment approach

Run one uvicorn process on the local machine, as in the README quick start. See [§7](07-deployment-view.md) and the [C4 deployment diagram](../03-c4-model/05-deployment.md).

**Evidence:** `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`, `requirements.txt`, `README.md`
