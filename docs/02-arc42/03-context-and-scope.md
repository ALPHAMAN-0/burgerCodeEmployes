# 3. Context and scope

This section shows who uses the API and through which channel, and where the system ends.

## Business context

A restaurant manager uses the API to:

- record staff, their roles and hourly rates,
- record when staff clock in and out,
- split a day's tip pool by hours worked,
- see an estimated hours and pay total for the last 7 days.

Out of scope: payroll tax, overtime rules, scheduling of future shifts, and user login. None of these appear in the code.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Restaurant Manager | Browser requests to the `/docs` page and endpoint calls | The interactive API page and JSON responses |
| API Client (kiosk, script or other client) | Staff, shift, tip and report requests as JSON | JSON responses and HTTP error codes |

## Technical context

The API takes JSON over HTTP and reads and writes one SQLite file. FastAPI serves the interactive API description at `/docs`.

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| REST API | HTTP and JSON | Local network, default uvicorn port 8000 (`README.md`) |
| Docs page | HTTP (FastAPI default `/docs`) | Browser on the same host or network |
| Database | SQL over a local SQLite file | `burgerCodeEmployes.db` in the working directory |

No external web services are called. The database URL is a fixed value in code, so no endpoint is read from an environment variable.

**Diagram:** [C4 Level 1: System Context](../03-c4-model/01-system-context.md). Level 2 is in [C4 Level 2: Container](../03-c4-model/02-container.md).

## Scope

- **Inside the system:** the REST API, its request validation, the shift and tip rules, the weekly report and the SQLite file.
- **Outside the system:** the clients that call the API (kiosk, script, browser), payroll and tax processing, and any hosting or backup of the database file. None of these is in the repository.

**Evidence:** `README.md`, `burgerCodeEmployes/app.py`
