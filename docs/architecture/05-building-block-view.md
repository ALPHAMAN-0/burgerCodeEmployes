# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TB
    subgraph Repo["burgerCodeEmployes repository"]
        App["burgerCodeEmployes/app.py"]
        Models["burgerCodeEmployes/models.py"]
        Init["burgerCodeEmployes/__init__.py"]
        Tests["tests/test_app.py"]
    end
    Client["Client"] --> App
    App --> Models
    App --> DB[("SQLite file")]
    Tests --> App
    Init -.->|"version string"| App
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| API and routes | Routes for employees, shifts, tips and reports. Request schemas. Database engine and session helper. | `burgerCodeEmployes/app.py` |
| Models | Role enum and the three table models: Employee, Shift, TipAllocation. | `burgerCodeEmployes/models.py` |
| Package | Package marker and version string `0.1.0`. | `burgerCodeEmployes/__init__.py` |
| Tests | Smoke tests for create, clock-in and clock-out, update and an empty weekly report. | `tests/test_app.py` |

## Level 2: `burgerCodeEmployes/app.py`

Not applicable: the app file is one module of about 230 lines. Its route groups are listed here instead.

| Route group | Routes | Notes |
|-------------|--------|-------|
| Employees | POST /employees, GET /employees, GET /employees/{employee_id}, PATCH /employees/{employee_id} | Update changes role, rate or active flag. |
| Shifts | POST /shifts/clock-in, POST /shifts/clock-out, GET /shifts | Clock-in rejects a second open shift. |
| Tips | POST /tips/allocate | Splits the pool by hours. Stores only a summary row. |
| Reports | GET /reports/weekly | Hours and pay for the last 7 days. |
