# Requirements traceability matrix

Last updated: 2026-12-05.

## Sources

Requirements come from three places:

- `README.md`: the features list, endpoint table and data model.
- Inferred from code: behaviour that the code shows but the README does not state. Marked as such.
- No issues, user stories or separate requirement documents exist in the repo.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. |
| Partial | The code does some of it. |
| Not implemented | Described in the README or code comments, but missing in the code. |
| Unverified | Cannot tell from static reading. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Create an employee with name, role and hourly rate | README.md | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-use-fastapi-for-the-http-api.md) | `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py` | `tests/test_app.py` | Implemented |
| FR-02 | List employees, with optional active-only filter | README.md | [§5](../architecture/05-building-block-view.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (list only, filter not tested) | Implemented |
| FR-03 | Fetch one employee by id | README.md | [§5](../architecture/05-building-block-view.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-04 | Update an employee's role, hourly rate and active flag | README.md | [§5](../architecture/05-building-block-view.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (role and rate only) | Implemented |
| FR-05 | Assign one of four roles: cashier, grill, fry, manager | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§5](../architecture/05-building-block-view.md) | `burgerCodeEmployes/models.py` | `tests/test_app.py` | Implemented |
| FR-06 | Clock in an active employee, and reject unknown, inactive or already clocked-in employees | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-store-shift-hours-at-clock-out.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (double clock-in only) | Implemented |
| FR-07 | Clock out and compute shift hours | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-store-shift-hours-at-clock-out.md) | `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py` | `tests/test_app.py` | Implemented |
| FR-08 | List shifts by employee and by date | README.md | [§5](../architecture/05-building-block-view.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-09 | Split a day's tip pool in proportion to hours worked | README.md | [§6](../architecture/06-runtime-view.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-10 | Store the per-employee tip lines of each allocation | README.md (data model section) | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `burgerCodeEmployes/models.py` (stores date, total and notes only) | None (no automated test) | Not implemented |
| FR-11 | Report hours and estimated pay for the last 7 days per employee | README.md | [§6](../architecture/06-runtime-view.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (empty case only) | Implemented |
| FR-12 | Serve interactive API docs at /docs | README.md | [§3](../architecture/03-context-and-scope.md), [ADR-0002](../adr/0002-use-fastapi-for-the-http-api.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-13 | Switch the database to Postgres by changing one environment variable | README.md | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-use-sqlite-as-default-database.md) | `burgerCodeEmployes/app.py` (URL is hardcoded) | None (no automated test) | Not implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Small footprint: one process and one database file by default, with no database server | README.md | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-use-sqlite-as-default-database.md) | `burgerCodeEmployes/app.py`, `requirements.txt` | None (no automated test) | Implemented |
| NFR-02 | Employee data stays on the local host, with no calls to external services | README.md; inferred from code | [§3](../architecture/03-context-and-scope.md), [§8](../architecture/08-crosscutting-concepts.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| NFR-03 | Runtime dependencies are pinned for repeatable installs | Inferred from code | [§7](../architecture/07-deployment-view.md) | `requirements.txt` | None (no automated test) | Implemented |
| NFR-04 | Tests use a temporary database, not the working directory | Inferred from code (comment in test file) | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) | `tests/test_app.py` | None (the test does not check isolation) | Not implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 13 |
| Non-functional requirements (NFR) | 4 |
| Requirements with automated tests | 7 of 17 (all FR: FR-01, FR-02, FR-04, FR-05, FR-06, FR-07, FR-11) |
| Implemented | 14 |
| Partial | 0 |
| Not implemented | 3 (FR-10, FR-13, NFR-04) |
| Unverified | 0 |

## Gaps

Requirements without automated tests:

- FR-03, FR-08, FR-09, FR-10, FR-12, FR-13
- NFR-01, NFR-02, NFR-03, NFR-04

Partly tested:

- FR-02: the active-only filter is not tested.
- FR-04: the active flag is not tested.
- FR-06: the inactive-employee rejection is not tested.
- FR-11: only the zero-hours case is tested.

Documented features missing from the code:

- FR-10: per-employee tip lines are not stored. The README data model lists them.
- FR-13: the Postgres switch by environment variable. The README says it works.
- NFR-04: the test database is not isolated. The test sets `DATABASE_URL`, but the app ignores it.
