# C4 Level 2: Container, inside burgerCodeEmployes API

This diagram zooms into the system box. It shows the two containers that make up the system, the API server process and the SQLite database file, and the people and clients outside them. It is for technical readers.

```mermaid
flowchart TB
    manager(["<b>Restaurant Manager</b><br/>[Person]<br/>Records staff, shifts and tips"])
    client["<b>API Client</b><br/>[External System]<br/>Kiosk, script or browser"]
    subgraph boundary ["burgerCodeEmployes API [Software System]"]
        api["<b>API Server</b><br/>[Container: Python 3.11+, FastAPI on uvicorn]<br/>Validates requests and applies shift, tip and report rules"]
        db[("<b>SQLite Database</b><br/>[Container: SQLite file]<br/>Employees, shifts and tip allocation summaries")]
    end

    manager -->|"Browses the docs page and calls endpoints using<br/>[HTTP]"| api
    client -->|"Calls REST endpoints using<br/>[HTTP/JSON]"| api
    api -->|"Reads and writes records using<br/>[SQL via SQLModel and SQLAlchemy]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class manager c4person
    class client c4external
    class api,db c4container
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Restaurant Manager | Person | Not applicable | Keeps staff records, records shifts and tips, and reads weekly reports |
| API Client | External system | HTTP client | Calls the REST endpoints. Not part of this repository. |
| API Server | Container | Python 3.11 or newer, FastAPI 0.115.0, uvicorn 0.32.0 | Serves the REST API and the `/docs` page. Holds the route handlers and business rules. |
| SQLite Database | Container (data store) | SQLite file `burgerCodeEmployes.db` in the working directory | Stores employees, shifts and tip allocation summaries |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Restaurant Manager | API Server | Browses the docs page and calls endpoints | HTTP (`/docs`) |
| API Client | API Server | Calls the REST endpoints | HTTP/JSON |
| API Server | SQLite Database | Reads and writes records | SQL via SQLModel and SQLAlchemy (`burgerCodeEmployes/app.py`) |

The database URL is a fixed string in code. `DATABASE_URL` is not read from the environment (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-02).

**Evidence:** `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`, `requirements.txt`, `pyproject.toml`
