# ADR-0003: Use SQLModel for models and persistence

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Each entity is needed in two forms. One is a database table. The other is a schema for the API. Keeping two classes in step is error-prone at this size. The project already uses Pydantic for API schemas.

## Decision

We use SQLModel. The classes `Employee`, `Shift` and `TipAllocation` in `burgerCodeEmployes/models.py` are both Pydantic models and SQLAlchemy tables.

## Alternatives Considered

### Alternative 1: SQLAlchemy with separate Pydantic schemas
- **Pros**: Full SQLAlchemy feature set. Common pattern.
- **Cons**: Two sets of classes to keep in step.
- **Why not**: (inferred) The API is small, so one set of classes is simpler.

### Alternative 2: Raw SQL with sqlite3
- **Pros**: No ORM.
- **Cons**: Manual mapping of rows and validation.
- **Why not**: (inferred) The code would need more lines for the same routes.

## Consequences

### Positive
- One class per table, reused for responses.
- Schema creation is one call at startup.

### Negative
- SQLModel is a thin layer over SQLAlchemy. Advanced queries may need SQLAlchemy directly.
- The schema is created with `create_all`. There are no migrations.

### Risks
- SQLModel is at version 0.0.22 (pinned). It is a young project, so a breaking change is possible on upgrade.
