# 6. Runtime view

This section shows the three scenarios that matter most at run time: clock in and out, the day's tip split, and the weekly report. The participant names match the [C4 Level 2 and Level 3 diagrams](../03-c4-model/README.md).

## Scenario 1: clock in and clock out

A staff member starts and ends a shift. Clock-in rejects an unknown or inactive employee, and a second open shift. Clock-out sets the end time and the hours.

```mermaid
sequenceDiagram
    participant C as API Client
    participant A as API Server
    participant D as SQLite Database
    C->>A: POST /shifts/clock-in with employee_id
    A->>D: Load employee
    alt employee missing or inactive
        A-->>C: 400 employee not found or inactive
    else open shift exists
        A->>D: Find shift with no clock_out
        A-->>C: 409 employee already clocked in
    else no open shift
        A->>D: Insert shift with clock_in set to now (UTC)
        A-->>C: 200 shift
    end
    C->>A: POST /shifts/clock-out with employee_id
    A->>D: Find open shift
    alt no open shift
        A-->>C: 409 no open shift for this employee
    else open shift found
        A->>D: Set clock_out and hours (rounded to 2 decimals)
        A-->>C: 200 shift with hours
    end
```

Notable points:

- The double clock-in check and the insert are two steps, not one transaction. Two requests at the same time can both pass the check (R-04 in §11). `burgerCodeEmployes/app.py`, `clock_in`.
- Hours are computed once, at clock-out (see [ADR-0005](../04-adr/0005-store-shift-hours-at-clock-out.md)).
- Covered by `tests/test_app.py` for the double clock-in and for a clock-out with hours. The inactive-employee case is not tested.

## Scenario 2: allocate a day's tips

A manager splits one day's tip pool between the staff who worked that day, in proportion to their closed hours.

```mermaid
sequenceDiagram
    participant C as API Client
    participant A as API Server
    participant D as SQLite Database
    C->>A: POST /tips/allocate with date and total_pool
    A->>D: Load closed shifts for the date
    alt no closed shifts or zero hours
        A-->>C: 400 error
    else hours found
        A->>A: Share equals pool times employee hours over total hours
        A->>A: Put rounding remainder on the first employee
        A->>D: Insert TipAllocation summary row
        A-->>C: 200 date, total_pool and lines
    end
```

Notable points:

- The date filter uses the UTC day of `clock_in` (`burgerCodeEmployes/app.py`, `allocate_tips`).
- Only the summary row (date, total, notes) is stored. The per-employee lines are returned but not saved (R-05).
- A second call for the same date is accepted and stored again (R-05).
- Not covered by automated tests.

## Scenario 3: weekly report

A manager asks for one employee's hours and estimated pay for the last 7 days.

```mermaid
sequenceDiagram
    participant C as API Client
    participant A as API Server
    participant D as SQLite Database
    C->>A: GET /reports/weekly with employee_id
    A->>D: Load employee
    alt employee missing
        A-->>C: 404 employee not found
    else employee found
        A->>D: Load closed shifts from the last 7 days
        A->>A: Total hours times hourly rate, rounded to 2 decimals
        A-->>C: 200 hours, pay and shift count
    end
```

Notable points:

- The window is the 7 days before the current time, not a calendar week (R-06).
- Open shifts are left out (R-07).
- Covered by `tests/test_app.py` for the empty case only.

**Evidence:** `burgerCodeEmployes/app.py` (`clock_in`, `clock_out`, `allocate_tips`, `weekly_report`), `tests/test_app.py`
