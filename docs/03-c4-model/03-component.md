# C4 Level 3: Component, inside API Server

This diagram zooms into the API server. It shows the route groups, the request schemas, the session helper and the data models, and how they call each other. It is for developers. All of these components live in two modules, `burgerCodeEmployes/app.py` and `burgerCodeEmployes/models.py`.

```mermaid
flowchart TB
    client["<b>API Client</b><br/>[External System]"]
    db[("<b>SQLite Database</b><br/>[Container: SQLite file]")]
    subgraph apiBoundary ["API Server [Container: FastAPI on uvicorn]"]
        empR["<b>Employee Routes</b><br/>[Component: FastAPI routes]<br/>Create, list, fetch and update employees"]
        shiftR["<b>Shift Routes</b><br/>[Component: FastAPI routes]<br/>Clock in, clock out and list shifts"]
        tipR["<b>Tip Routes</b><br/>[Component: FastAPI route]<br/>Splits a day's tip pool by hours worked"]
        reportR["<b>Report Routes</b><br/>[Component: FastAPI route]<br/>Hours and estimated pay for the last 7 days"]
        schemas["<b>Request Schemas</b><br/>[Component: Pydantic models]<br/>Shapes and checks the request bodies"]
        session["<b>Session Helper</b><br/>[Component: SQLModel engine and Session]<br/>Creates the engine and one short session per call"]
        models["<b>Data Models</b><br/>[Component: SQLModel tables]<br/>Role enum, Employee, Shift and TipAllocation"]
    end

    client -->|"Calls employee endpoints using<br/>[HTTP/JSON]"| empR
    client -->|"Calls shift endpoints using<br/>[HTTP/JSON]"| shiftR
    client -->|"Calls the tip endpoint using<br/>[HTTP/JSON]"| tipR
    client -->|"Calls the report endpoint using<br/>[HTTP/JSON]"| reportR
    empR -->|"Validates bodies with"| schemas
    shiftR -->|"Validates bodies with"| schemas
    tipR -->|"Validates bodies with"| schemas
    empR -->|"Opens a session with"| session
    shiftR -->|"Opens a session with"| session
    tipR -->|"Opens a session with"| session
    reportR -->|"Opens a session with"| session
    empR -->|"Reads and writes rows as"| models
    shiftR -->|"Reads and writes rows as"| models
    tipR -->|"Reads and writes rows as"| models
    reportR -->|"Reads rows as"| models
    session -->|"Runs SQL using<br/>[SQLite file]"| db

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class client c4external
    class db c4container
    class empR,shiftR,tipR,reportR,schemas,session,models c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Employee Routes | Component | FastAPI route functions | Create, list, fetch and update employees (`POST`, `GET`, `PATCH /employees`) |
| Shift Routes | Component | FastAPI route functions | Clock in and clock out, reject a second open shift, list shifts by employee and date |
| Tip Routes | Component | FastAPI route function | Split a day's tip pool in proportion to the closed hours of that day |
| Report Routes | Component | FastAPI route function | Total hours and estimated pay for one employee over the last 7 days |
| Request Schemas | Component | Pydantic models | `EmployeeIn`, `EmployeePatch`, `ClockIn`, `ClockOut`, `TipAllocationIn` |
| Session Helper | Component | SQLModel `Session`, SQLAlchemy engine | Holds the engine and `get_session()`. Creates the tables at startup with `create_all`. |
| Data Models | Component | SQLModel table classes | `Role` enum and the tables `Employee`, `Shift` and `TipAllocation` (`burgerCodeEmployes/models.py`) |

No component diagram for SQLite Database: it is one file with no code of its own.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| API Client | Employee Routes, Shift Routes, Tip Routes, Report Routes | Call the endpoints | HTTP/JSON |
| Employee Routes, Shift Routes, Tip Routes | Request Schemas | Validate request bodies | Pydantic |
| Employee Routes, Shift Routes, Tip Routes, Report Routes | Session Helper | Open a short session per request | SQLModel `Session` |
| Employee Routes, Shift Routes, Tip Routes, Report Routes | Data Models | Read and write rows | SQLModel |
| Session Helper | SQLite Database | Run SQL | SQLite file |

**Evidence:** `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`
