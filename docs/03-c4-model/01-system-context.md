# C4 Level 1: System Context, burgerCodeEmployes API

This diagram shows the API as one box, the restaurant manager who uses it, and the client applications that call it. It is for everyone.

```mermaid
flowchart TB
    manager(["<b>Restaurant Manager</b><br/>[Person]<br/>Records staff, shifts and tips and reads weekly pay reports"])
    system["<b>burgerCodeEmployes API</b><br/>[Software System]<br/>Keeps employee, shift and tip records and computes weekly hours and pay"]
    client["<b>API Client</b><br/>[External System]<br/>Kiosk, script or browser that calls the HTTP API"]

    manager -->|"Browses the docs page and calls endpoints using<br/>[HTTP, browser]"| system
    client -->|"Sends staff, shift, tip and report requests using<br/>[HTTP/JSON]"| system

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class manager c4person
    class system c4system
    class client c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Restaurant Manager | Person | Not applicable | Keeps staff records, records shifts and tips, and reads weekly reports. The README calls this role the owner or manager. |
| burgerCodeEmployes API | Software system | Python, FastAPI, SQLite | Stores employees, shifts and tip splits. Computes hours and pay for the last 7 days. |
| API Client | External system | HTTP client (kiosk, script or browser) | Sends requests to the API. Not part of this repository. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Restaurant Manager | burgerCodeEmployes API | Browses the docs page and calls endpoints | HTTP, browser at `/docs` (`burgerCodeEmployes/app.py`) |
| API Client | burgerCodeEmployes API | Sends staff, shift, tip and report requests | HTTP/JSON (`burgerCodeEmployes/app.py`) |

The system makes no outbound calls to other services (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `README.md`, `burgerCodeEmployes/app.py`
