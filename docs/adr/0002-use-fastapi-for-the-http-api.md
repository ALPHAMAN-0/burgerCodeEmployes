# ADR-0002: Use FastAPI for the HTTP API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The system is a JSON API for a few routes. It needs request validation, clear error codes and a browsable description of its endpoints. The README asks for a lightweight tool that runs on a local machine. Dependencies are pinned in `requirements.txt`.

## Decision

We use FastAPI for the HTTP API. Routes are plain functions in `burgerCodeEmployes/app.py` with Pydantic request models. FastAPI serves the interactive docs.

## Alternatives Considered

### Alternative 1: Flask
- **Pros**: Small and widely known.
- **Cons**: Validation and OpenAPI need extra packages.
- **Why not**: (inferred) Validation and OpenAPI come built in with FastAPI.

### Alternative 2: Django REST Framework
- **Pros**: Full framework with admin and migrations.
- **Cons**: Much larger than this API needs.
- **Why not**: (inferred) The README asks for a tiny API.

## Consequences

### Positive
- Request bodies are validated by type. Bad input returns 422 without custom code.
- The /docs page is free.

### Negative
- The app uses `@app.on_event("startup")`. FastAPI now prefers lifespan handlers. Upgrading may need a change.

### Risks
- The pinned FastAPI version (0.115.0) may be out of date. Check before upgrading.
