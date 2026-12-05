---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Store shift hours at clock-out

## Context and Problem Statement

Weekly reports and tip splits need the hours of many shifts. Computing hours from two timestamps each time is repeated work. The README says hours are computed automatically at clock-out. Should the hours be computed and stored once, or computed each time they are read?

## Decision Drivers

* Reports and tip splits read many shifts
* Filtering closed shifts should be simple
* Hours must match the clock-in and clock-out times

## Considered Options

* Store the hours at clock-out
* Compute the hours on read
* Store only the timestamps and compute in SQL

## Decision Outcome

Chosen option: "Store the hours at clock-out", because reports and tip splits can then filter on one stored value (`hours` is not null) without repeating the arithmetic for every shift.

### Consequences

* Good, because reports and tip splits filter on a simple value (`hours` not null).
* Bad, because if the timestamps were edited, the hours would be stale. No route edits timestamps today.
* Bad, because open shifts have no hours, so they are silently left out of reports and tip splits (R-07 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`clock_out` in `burgerCodeEmployes/app.py` sets `sh.hours`, and the `hours` column is declared in `burgerCodeEmployes/models.py`. The weekly report and the tip split filter on `Shift.hours`. A route that edits timestamps would need to recompute the hours.

## Pros and Cons of the Options

### Compute the hours on read

* Good, because nothing is stored, so the value always matches the timestamps.
* Bad, because each report repeats the arithmetic for every shift.

### Store only the timestamps and compute in SQL

* Good, because there is one source of truth.
* Bad, because closed shifts are harder to filter in the query, and the SQL differs by database (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `burgerCodeEmployes/app.py` (`clock_out`, `allocate_tips`, `weekly_report`), `burgerCodeEmployes/models.py`, first commit `336eecc` (2026-09-20). The original reasoning was not recorded; points marked (inferred) are reconstructed. See the [ADR index](README.md) and [arc42 §9](../02-arc42/09-architecture-decisions.md).
