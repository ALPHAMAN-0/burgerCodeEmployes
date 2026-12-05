# 1. Introduction and goals

This section says what the system does for its users, which features matter most, and which quality goals shape the design.

## Requirements overview

The API lets a restaurant manager keep staff data in one place. It stores employees with a role and an hourly rate, records clock-in and clock-out shifts, splits a day's tip pool by hours worked, and reports hours and an estimated pay for the last 7 days. The README calls it a tiny, self-contained API that can run on a kiosk or on the local network.

Key features:

- Employees: create, list, fetch and update the role, hourly rate and active flag. (FR-01 to FR-04)
- Roles: cashier, grill, fry or manager. (FR-05)
- Shifts: clock in, clock out, hours computed at clock-out, list by employee and date. (FR-06 to FR-08)
- Tips: split a day's tip pool in proportion to hours worked. (FR-09)
- Reports: hours and estimated pay for the last 7 days per employee. (FR-11)

Full list with status: [requirements traceability matrix](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Simplicity: small footprint, easy to run | README says "tiny, self-contained" and "no SaaS lock-in" | NFR-01, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Security and privacy: employee data stays on the local host | README goal of no SaaS lock-in. The code makes no outbound calls. (inferred) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Functional correctness: hours and pay arithmetic | Shift and tip code in `burgerCodeEmployes/app.py`. The tests cover clock-in and clock-out. (inferred) | FR-06, FR-07, FR-09, FR-11 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 4 | Changeability: the database can be swapped | README claims a Postgres switch by one environment variable. Not implemented. | FR-13 ([RTM](../05-rtm/README.md#functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Restaurant Manager (owner or manager) | Keeps staff, shifts, tips and pay estimates in one place. (README.md) |
| Kiosk or LAN operator | Runs the service on a local machine and keeps the data on the network. (README.md) |
| Maintainer | Extends and tests the code. (inferred) |

**Evidence:** `README.md`, `burgerCodeEmployes/app.py`, `tests/test_app.py`
