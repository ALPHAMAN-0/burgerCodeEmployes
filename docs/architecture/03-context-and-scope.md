# 3. Context and scope

## Business context

A restaurant owner or manager uses the API to:

- record staff and their roles and hourly rates,
- record when staff clock in and out,
- split a day's tip pool by hours worked,
- see an estimated weekly hours and pay total.

Out of scope: payroll tax, overtime rules, scheduling of future shifts, and user login. None of these appear in the code.

## Technical context

The API takes JSON over HTTP. It reads and writes one SQLite file. Interactive API docs are served by FastAPI at the path /docs.

```mermaid
flowchart LR
    Client["Client or kiosk"] -->|"HTTP JSON"| API["burgerCodeEmployes API"]
    Browser["Browser"] -->|"OpenAPI docs"| API
    API -->|"SQL via SQLModel"| DB[("SQLite file burgerCodeEmployes.db")]
```

| Channel | Partner | Protocol |
|---------|---------|----------|
| HTTP API | Client, kiosk or script | HTTP and JSON |
| Docs page | Browser | HTTP (FastAPI default `/docs`) |
| Database | SQLite file in the working directory | SQLite via SQLAlchemy engine |

No external web services are called.
