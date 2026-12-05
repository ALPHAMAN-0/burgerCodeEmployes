# ADR-0004: Use SQLite as the default database

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The README says the API should run without a SaaS service and fit on a kiosk or a local machine. It should need no database server to start. The data volume is small, one restaurant's staff.

## Decision

We use a SQLite file as the default database. `burgerCodeEmployes/app.py` sets the URL to a file in the working directory and uses `check_same_thread` off so FastAPI threads can share the engine.

## Alternatives Considered

### Alternative 1: PostgreSQL by default
- **Pros**: Stronger concurrency and better tooling.
- **Cons**: Needs a server to install and run.
- **Why not**: The README asks for no server. (README.md)

### Alternative 2: Hosted database service
- **Pros**: No local maintenance.
- **Cons**: Staff data leaves the restaurant. Conflicts with the README goal of no SaaS lock-in.
- **Why not**: README.md.

## Consequences

### Positive
- Setup is one command with no server.
- Data is one file that is easy to back up.

### Negative
- Concurrent writes are limited. The clock-in check is not atomic (see risks in arc42 section 11).
- The database URL is hardcoded. The README says Postgres can be swapped by env var, which is not implemented.

### Risks
- The README mentions Postgres, but the code does not support it yet. Readers may expect a switch that does not exist.
