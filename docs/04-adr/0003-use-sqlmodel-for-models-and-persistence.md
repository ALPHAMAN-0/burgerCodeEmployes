---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Use SQLModel for models and persistence

## Context and Problem Statement

Each entity is needed in two forms: a database table and a schema for the API. Keeping two classes in step is error-prone at this size. The project already uses Pydantic for the API schemas. Which library should define the models and the persistence?

## Decision Drivers

* One definition per entity
* Pydantic validation for the API
* A small amount of code

## Considered Options

* SQLModel
* SQLAlchemy with separate Pydantic schemas
* Raw SQL with `sqlite3`

## Decision Outcome

Chosen option: "SQLModel", because one class serves as both the table and the Pydantic response model, which suits a small API.

### Consequences

* Good, because each table has one class, which is reused for responses.
* Good, because schema creation is one call at startup (`create_all`).
* Bad, because SQLModel is a thin layer over SQLAlchemy. Advanced queries may need SQLAlchemy directly.
* Bad, because there are no migrations. The schema is created with `create_all` only.
* Bad, because SQLModel is at version 0.0.22 (pinned). It is a young project, so a breaking change is possible on upgrade.

### Confirmation

`burgerCodeEmployes/models.py` defines `Employee`, `Shift` and `TipAllocation` as SQLModel classes with `table=True`, and `burgerCodeEmployes/app.py` calls `SQLModel.metadata.create_all`. A new persistence library would need a new ADR.

## Pros and Cons of the Options

### SQLAlchemy with separate Pydantic schemas

* Good, because it has the full SQLAlchemy feature set and is a common pattern.
* Bad, because two sets of classes must be kept in step.

### Raw SQL with sqlite3

* Good, because there is no ORM layer.
* Bad, because rows must be mapped and validated by hand, and the code would need more lines for the same routes (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `burgerCodeEmployes/models.py`, `burgerCodeEmployes/app.py`, `requirements.txt`, first commit `336eecc` (2026-09-20). The original reasoning was not recorded; points marked (inferred) are reconstructed. See the [ADR index](README.md) and [arc42 §8](../02-arc42/08-crosscutting-concepts.md).
