---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Use FastAPI for the HTTP API

## Context and Problem Statement

The system is a JSON API with a few routes. It needs request validation, clear error codes and a browsable description of its endpoints. The README asks for a lightweight tool that runs on a local machine. Dependencies are pinned in `requirements.txt`.

## Decision Drivers

* Typed request validation without custom code
* An interactive API description
* A small dependency set for a tiny API

## Considered Options

* FastAPI
* Flask
* Django REST Framework

## Decision Outcome

Chosen option: "FastAPI", because it validates typed request models and serves an OpenAPI description out of the box, and it is small enough for this API.

### Consequences

* Good, because request bodies are validated by type, and bad input returns 422 without custom code.
* Good, because the `/docs` page is provided by the framework (`burgerCodeEmployes/app.py`).
* Bad, because the app uses `@app.on_event("startup")`, which FastAPI now discourages in favour of lifespan handlers. An upgrade may need a change.
* Bad, because the pinned version (0.115.0) may be out of date. Check before upgrading.

### Confirmation

`requirements.txt` pins `fastapi==0.115.0`, and `burgerCodeEmployes/app.py` creates `FastAPI(...)` and defines its routes with decorators. A different web framework would need a new ADR.

## Pros and Cons of the Options

### Flask

* Good, because it is small and widely known.
* Bad, because validation and an OpenAPI description need extra packages (inferred).

### Django REST Framework

* Good, because it is a full framework with an admin site and migrations.
* Bad, because it is much larger than this API needs (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `requirements.txt`, `pyproject.toml`, `burgerCodeEmployes/app.py`, first commit `336eecc` (2026-09-20). The original reasoning was not recorded; points marked (inferred) are reconstructed. See the [ADR index](README.md) and [arc42 §4](../02-arc42/04-solution-strategy.md).
