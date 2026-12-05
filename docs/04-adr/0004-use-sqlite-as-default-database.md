---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Use SQLite as the default database

## Context and Problem Statement

The README says the API should run without a SaaS service and fit on a kiosk or a local machine. It should need no database server to start. The data volume is small: one restaurant's staff. Which database should it use by default?

## Decision Drivers

* No database server to install or run
* Staff data stays on the local host
* Small data volume

## Considered Options

* SQLite file
* PostgreSQL by default
* A hosted database service

## Decision Outcome

Chosen option: "SQLite file", because it needs no server, keeps the data on the local host, and is enough for one restaurant's staff. `burgerCodeEmployes/app.py` sets the URL to a file in the working directory and turns off the same-thread check so FastAPI threads can share the engine.

### Consequences

* Good, because setup needs no server, and the run is one command.
* Good, because the data is one file that is easy to back up.
* Bad, because concurrent writes are limited. The clock-in check is not atomic (R-04 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because the database URL is hardcoded. The README says Postgres can be swapped in by an environment variable, which is not implemented (R-02).

### Confirmation

`DATABASE_URL` in `burgerCodeEmployes/app.py` is a `sqlite:///` URL, and `requirements.txt` has no database server driver. A change to another database needs a new ADR.

## Pros and Cons of the Options

### PostgreSQL by default

* Good, because it has stronger concurrency and better tooling.
* Bad, because it needs a server to install and run. The README asks for no server.

### A hosted database service

* Good, because there is no local maintenance.
* Bad, because staff data leaves the restaurant. This conflicts with the README goal of no SaaS lock-in.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `burgerCodeEmployes/app.py`, `README.md`, first commit `336eecc` (2026-09-20). The original reasoning was not recorded; points marked (inferred) are reconstructed. The README also mentions Postgres, which the code does not support yet, so readers may expect a switch that does not exist. See the [ADR index](README.md) and [arc42 §4](../02-arc42/04-solution-strategy.md).
