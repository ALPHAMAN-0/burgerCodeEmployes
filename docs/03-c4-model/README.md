# C4 model: architecture diagrams

The C4 model shows the architecture as a set of maps at different zoom levels, from the whole system down to the code. This folder holds the diagrams. arc42 and the RTM link here instead of copying them.

| Level | Diagram | Page | Shows | Audience |
|-------|---------|------|-------|----------|
| 1 | System Context | [01-system-context.md](01-system-context.md) | The API as one box, the people who use it and the clients that call it | Everyone |
| 2 | Container | [02-container.md](02-container.md) | The API server process and the SQLite database file | Technical people |
| 3 | Component | [03-component.md](03-component.md) | The route groups, request schemas and data models inside the API server | Developers |
| 4 | Code | [04-code.md](04-code.md) | The domain model: entities, enum and relations | Developers |
| + | Deployment | [05-deployment.md](05-deployment.md) | Where the API server and the database run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Split by area if it grows.
5. Names are the same in all levels, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or config. Platform behaviour that the code relies on is marked `(inferred)`.

**Evidence:** `README.md`, `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`, `requirements.txt`
