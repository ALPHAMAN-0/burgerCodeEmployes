# 6. Runtime view

## Scenario 1: clock in and clock out

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI app
    participant D as SQLite
    C->>A: POST /shifts/clock-in with employee_id
    A->>D: Load employee
    alt employee missing or inactive
        A-->>C: 400 employee not found or inactive
    else open shift exists
        A->>D: Find shift with no clock_out
        A-->>C: 409 employee already clocked in
    else no open shift
        A->>D: Insert shift with clock_in now UTC
        A-->>C: 200 shift
    end
    C->>A: POST /shifts/clock-out with employee_id
    A->>D: Find open shift
    alt no open shift
        A-->>C: 409 no open shift for this employee
    else open shift found
        A->>D: Set clock_out and hours
        A-->>C: 200 shift with hours
    end
```

Covered by `tests/test_app.py` (double clock-in and clock-out).

## Scenario 2: allocate a day's tips

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI app
    participant D as SQLite
    C->>A: POST /tips/allocate with date and total_pool
    A->>D: Load closed shifts for the date
    alt no closed shifts or zero hours
        A-->>C: 400 error
    else hours found
        A->>A: Share equals pool times employee hours over total hours
        A->>A: Put rounding remainder on first employee
        A->>D: Insert TipAllocation summary row
        A-->>C: 200 date, total_pool and lines
    end
```

Not covered by automated tests.

## Scenario 3: weekly report

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI app
    participant D as SQLite
    C->>A: GET /reports/weekly with employee_id
    A->>D: Load employee
    alt employee missing
        A-->>C: 404 employee not found
    else employee found
        A->>D: Load closed shifts from the last 7 days
        A->>A: Total hours times hourly rate
        A-->>C: 200 hours, pay and shift count
    end
```

Covered by `tests/test_app.py` for the empty case only.
