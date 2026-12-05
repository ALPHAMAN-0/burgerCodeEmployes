# 11. Risks and technical debt

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | No authentication. Anyone who can reach the port can read and change staff data and pay. | No auth code in `burgerCodeEmployes/app.py`. README says LAN use. | Add an API key or login before any shared network use. Bind to localhost by default. |
| R-02 | The README says the database can be switched to Postgres with one env var. It cannot. | `DATABASE_URL` is a fixed string in `burgerCodeEmployes/app.py`. No Postgres driver in `requirements.txt`. | Read `DATABASE_URL` from the environment. Add the driver. Or correct the README. |
| R-03 | Tests do not use a temp database. The test sets `DATABASE_URL`, but the app ignores it. Tests write to the SQLite file burgerCodeEmployes.db in the working directory. | `tests/test_app.py` and `burgerCodeEmployes/app.py`. | Make the app read the env var, as in R-02. |
| R-04 | Clock-in checks for an open shift, then inserts. Two requests at once can create two open shifts. | Check-then-insert in `clock_in`. No unique constraint. | Add a database constraint or a transaction lock. |
| R-05 | Tip allocation stores only a summary row. Per-employee lines are returned but not saved. Calling it twice for one day is not blocked. | `allocate_tips` and `TipAllocation` model. | Store lines and reject a second allocation for the same date. |
| R-06 | Weekly report uses a rolling 7-day window from now. The README says weekly. | `weekly_report` in `burgerCodeEmployes/app.py`. | Decide on a calendar week and document it. |
| R-07 | Open shifts are never closed. Their hours are left out of reports and tip splits. | Only `clock_out` sets `hours`. | Add a review step or a maximum shift length. |
| R-08 | Deprecated calls: `datetime.utcnow()` and `@app.on_event("startup")`. | `burgerCodeEmployes/app.py`. | Use timezone-aware UTC and a lifespan handler when upgrading. |
| R-09 | No CI, no lint and no coverage of several routes. | No workflow files. Tests cover 4 smoke cases. | Add a CI workflow and tests for tips, shift list and inactive employees. |
| R-10 | No schema migrations. | `create_all` at startup only. | Add a migration tool before the schema changes. |
