# C4 Deployment diagram: how the API runs

This supplementary diagram shows where the containers run. The repository has no Dockerfile, no hosting configuration and no CI deploy job. The only deployment evidence is the README quick start, so the diagram shows a local run. Production hosting is unknown.

```mermaid
flowchart TB
    client["<b>API Client</b><br/>[External System]<br/>Kiosk, script or browser on the same network"]
    subgraph machine ["Local machine [Deployment node: computer running uvicorn (inferred)]"]
        apiI["<b>API Server</b><br/>[Container: uvicorn process running FastAPI]"]
        dbI[("<b>SQLite Database</b><br/>[Container: burgerCodeEmployes.db in the working directory]")]
    end

    client -->|"Calls REST endpoints using<br/>[HTTP/JSON, port 8000 by default]"| apiI
    apiI -->|"Reads and writes records using<br/>[SQLite file]"| dbI

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class client c4external
    class apiI,dbI c4container
    style machine fill:none,stroke:#444444
```

Legend: grey is an external system, blue is a container. The machine node is inferred from the README quick start, which starts `uvicorn` on the local host.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Local machine | Deployment node | A computer with Python 3.11 or newer (inferred) | Runs the API server and holds the database file |
| API Server | Container instance | uvicorn running FastAPI | Serves the API on the local network |
| SQLite Database | Container instance | SQLite file | Holds the data. Created at startup if missing. |
| API Client | External system | HTTP client | Calls the API |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| API Client | API Server | Calls the REST endpoints | HTTP/JSON, default port 8000 (`README.md` quick start) |
| API Server | SQLite Database | Reads and writes records | SQLite file in the working directory |

**Evidence:** `README.md`, `requirements.txt`, `burgerCodeEmployes/app.py`. No deployment files exist in the repository.
