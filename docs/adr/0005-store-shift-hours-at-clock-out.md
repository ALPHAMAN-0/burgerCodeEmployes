# ADR-0005: Store shift hours at clock-out

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Weekly reports and tip splits need the hours of many shifts. Computing hours from two timestamps each time is repeated work. The README says hours are auto-computed at clock-out.

## Decision

We compute the hours of a shift once, at clock-out, and store them in the `hours` column of `Shift` (`burgerCodeEmployes/models.py`). Reports and tip splits read the stored value.

## Alternatives Considered

### Alternative 1: Compute hours on read
- **Pros**: Nothing to store. Always consistent with the timestamps.
- **Cons**: Each report repeats the arithmetic for every shift.
- **Why not**: (inferred) Reports read many shifts. A stored value is simpler to query and filter.

### Alternative 2: Store only the timestamps and compute in SQL
- **Pros**: One source of truth.
- **Cons**: Harder to filter closed shifts in the query. Differs by database.
- **Why not**: (inferred) Not stated in the repo.

## Consequences

### Positive
- Reports and tip splits filter on a simple value (`hours` not null).

### Negative
- If timestamps were edited, hours would be stale. No route edits timestamps today.
- Open shifts have no hours. They are left out of reports and tip splits.

### Risks
- Open shifts that are never closed are silently excluded.
