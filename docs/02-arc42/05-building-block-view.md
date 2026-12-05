# 5. Building block view

This section shows the parts of the repository and how they fit together. The C4 diagrams in [03-c4-model](../03-c4-model/README.md) show the same parts with their names.

## Level 1: whole system

The system is one container, the API server, with its data file. Its code sits in two modules. The [C4 Level 2 diagram](../03-c4-model/02-container.md) shows the container view.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| API Server | Route handlers for employees, shifts, tips and reports. Request schemas. Database engine and session helper. | `burgerCodeEmployes/app.py` |
| Data Models | `Role` enum and the three table models: Employee, Shift, TipAllocation. | `burgerCodeEmployes/models.py` |
| Package marker | Marks `burgerCodeEmployes/` as a package and defines `__version__ = "0.1.0"`. `app.py` does not import it; it repeats the version as a literal. | `burgerCodeEmployes/__init__.py` |
| Test suite | Smoke tests for create, clock-in and clock-out, update and an empty weekly report. | `tests/test_app.py` |
| SQLite Database | Data file created at startup. Not in the repository. | `burgerCodeEmployes.db` (generated, in the working directory) |

## Level 2: API Server components

The [C4 Level 3 diagram](../03-c4-model/03-component.md) shows these components. `burgerCodeEmployes/app.py` holds all of them.

| Component | Routes or role | Source path |
|-----------|----------------|-------------|
| Employee Routes | `POST /employees`, `GET /employees`, `GET /employees/{employee_id}`, `PATCH /employees/{employee_id}`. Update changes role, rate or active flag. | `burgerCodeEmployes/app.py` |
| Shift Routes | `POST /shifts/clock-in`, `POST /shifts/clock-out`, `GET /shifts`. Clock-in rejects a second open shift. | `burgerCodeEmployes/app.py` |
| Tip Routes | `POST /tips/allocate`. Splits the pool by hours. Stores only a summary row. | `burgerCodeEmployes/app.py` |
| Report Routes | `GET /reports/weekly`. Hours and pay for the last 7 days. | `burgerCodeEmployes/app.py` |
| Request Schemas | `EmployeeIn`, `EmployeePatch`, `ClockIn`, `ClockOut`, `TipAllocationIn` | `burgerCodeEmployes/app.py` |
| Session Helper | `engine`, `get_session()`, `create_db_and_tables()` | `burgerCodeEmployes/app.py` |

## Important interfaces

- **HTTP API:** the endpoints above. Response bodies are the table models or small dictionaries.
- **Models to routes:** the route handlers query and return the table classes directly, so a change to a field changes the API response.

**Evidence:** `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`, `burgerCodeEmployes/__init__.py`, `tests/test_app.py`
