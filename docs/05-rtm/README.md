# Requirements Traceability Matrix

The requirements come from the README (features, endpoint table and data model) and from behaviour that the code implements, marked `Inferred from code`. They were traced against commit `44030cc` on 2026-12-06. The code was read, not run, so the Verification column names test files without claiming that they pass.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Create an employee with name, role and hourly rate | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L3 Employee Routes](../03-c4-model/03-component.md) | `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py` | `tests/test_app.py` | Implemented |
| FR-02 | List employees, with an optional active-only filter | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (list only; filter not tested) | Implemented |
| FR-03 | Fetch one employee by id | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-04 | Update an employee's role and hourly rate, and set the active flag | `README.md` (role and rate); active flag inferred from code | [§5](../02-arc42/05-building-block-view.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (role and rate only) | Implemented |
| FR-05 | Assign one of four roles: cashier, grill, fry, manager | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [C4 L4](../03-c4-model/04-code.md) | `burgerCodeEmployes/models.py` | `tests/test_app.py` | Implemented |
| FR-06 | Clock in an active employee, and reject unknown, inactive or already clocked-in employees | `README.md` (clock-in); rejection rules inferred from code | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-clock-in-and-clock-out), [ADR-0005](../04-adr/0005-store-shift-hours-at-clock-out.md) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (double clock-in only) | Implemented |
| FR-07 | Clock out and compute shift hours, rounded to 2 decimals | `README.md` | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-clock-in-and-clock-out), [ADR-0005](../04-adr/0005-store-shift-hours-at-clock-out.md) | `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py` | `tests/test_app.py` | Implemented |
| FR-08 | List shifts by employee and by date | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-09 | Split a day's tip pool in proportion to hours worked | `README.md` | [§6 Scenario 2](../02-arc42/06-runtime-view.md#scenario-2-allocate-a-days-tips) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-10 | Store the per-employee tip lines of each allocation | `README.md` (data model section) | [§5](../02-arc42/05-building-block-view.md), [§11 R-05](../02-arc42/11-risks-and-technical-debt.md) | `burgerCodeEmployes/models.py` (stores date, total and notes only) | None (no automated test) | Not implemented |
| FR-11 | Report hours and estimated pay for the last 7 days per employee | `README.md` | [§6 Scenario 3](../02-arc42/06-runtime-view.md#scenario-3-weekly-report) | `burgerCodeEmployes/app.py` | `tests/test_app.py` (empty case only) | Implemented |
| FR-12 | Serve interactive API docs at `/docs` | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [ADR-0002](../04-adr/0002-use-fastapi-for-the-http-api.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| FR-13 | Switch the database to Postgres by changing one environment variable | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-use-sqlite-as-default-database.md) | `burgerCodeEmployes/app.py` (URL is hardcoded) | None (no automated test) | Not implemented |
| FR-14 | Delete an employee (the README lists "CRUD for staff") | `README.md` (features) | [§5](../02-arc42/05-building-block-view.md) | No code found: `burgerCodeEmployes/app.py` has no delete route | None (no automated test) | Not implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Small footprint: one process and one database file by default, with no database server | `README.md` | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-use-sqlite-as-default-database.md) | `burgerCodeEmployes/app.py`, `requirements.txt` | None (no automated test) | Implemented |
| NFR-02 | Employee data stays on the local host, with no calls to external services | `README.md`; inferred from code | [§3](../02-arc42/03-context-and-scope.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `burgerCodeEmployes/app.py` | None (no automated test) | Implemented |
| NFR-03 | Runtime dependencies are pinned for repeatable installs | Inferred from code | [§7](../02-arc42/07-deployment-view.md) | `requirements.txt` | None (no automated test) | Implemented |
| NFR-04 | Tests use a temporary database, not the working directory | Inferred from code (comment in test file) | [§10](../02-arc42/10-quality-requirements.md), [§11 R-03](../02-arc42/11-risks-and-technical-debt.md) | `tests/test_app.py` | None (the test does not check isolation) | Not implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 18 (14 FR, 4 NFR) |
| With an automated test | 7 (all FR: FR-01, FR-02, FR-04, FR-05, FR-06, FR-07, FR-11) |
| Implemented / Partial / Not implemented / Unverified / Removed | 14 / 0 / 4 / 0 / 0 |

## Gaps

- **No automated test:** FR-03, FR-08, FR-09, FR-10, FR-12, FR-13, FR-14, NFR-01, NFR-02, NFR-03, NFR-04.
- **Partly tested:** FR-02 (the active-only filter is not tested), FR-04 (the active flag is not tested), FR-06 (the inactive-employee rejection is not tested), FR-11 (only the zero-hours case is tested).
- **Stated but not implemented:** FR-10 (the README data model lists per-employee tip lines; only a summary is stored), FR-13 (the README says Postgres can be switched by an environment variable; the URL is fixed), FR-14 (the README says CRUD; there is no delete route).
- **Not met:** NFR-04 (the test database is not isolated; the test sets `DATABASE_URL`, but the app ignores it).
- **Behaviour to decide:** FR-11 uses a rolling 7-day window, not a calendar week (R-06 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
