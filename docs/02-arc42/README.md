# 2. arc42 architecture documentation

This folder follows the [arc42](https://arc42.org) template. Each section is one file.

burgerCodeEmployes is a small REST API for a burger restaurant. It keeps employees with their roles and hourly rates, clock-in and clock-out shifts, daily tip pool splits, and a weekly hours and pay report. It runs as one FastAPI process with a SQLite file by default. Diagrams are in [03-c4-model](../03-c4-model/README.md), decisions in [04-adr](../04-adr/README.md), and requirements in [05-rtm](../05-rtm/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the API is for, its features, quality goals and stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python, FastAPI, SQLModel and SQLite choices; conventions in the code |
| 3 | [Context and scope](03-context-and-scope.md) | Who calls the API, over which channel, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | Main technology choices and how each quality goal is approached |
| 5 | [Building block view](05-building-block-view.md) | The two modules, the route groups and the test suite |
| 6 | [Runtime view](06-runtime-view.md) | Clock in and out, tip allocation and the weekly report, step by step |
| 7 | [Deployment view](07-deployment-view.md) | Running locally with uvicorn; configuration and dependencies |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, sessions, validation, errors, time and rounding |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The ADR list with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios, with the tests that cover them |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known gaps: no authentication, a README claim that is not true, and more |
| 12 | [Glossary](12-glossary.md) | Domain terms and the acronyms used in these docs |

## Quick tour

For a 10-minute overview, read §1, §3, §4 and §5.

**Evidence:** `README.md`, `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`, `tests/test_app.py`
