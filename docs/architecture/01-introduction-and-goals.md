# 1. Introduction and goals

## Purpose

The API lets a restaurant owner or manager keep staff data in one place. It stores employees, shifts, tip splits and a weekly pay estimate. The README describes it as a tiny, self-contained API that can run on a kiosk or on the local network.

## Key features

- Employees: create, list, fetch, update role, hourly rate and active flag.
- Roles: cashier, grill, fry, manager.
- Shifts: clock in, clock out, hours computed at clock-out, list by employee and date.
- Tips: split a day's tip pool in proportion to hours worked.
- Reports: hours and estimated pay for the last 7 days per employee.

Full list with status: [requirements traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

| Priority | Goal | Basis |
|----------|------|-------|
| 1 | Simple to run and small to deploy | README "tiny, self-contained" (README.md) |
| 2 | Employee data stays on the local host | README "no SaaS lock-in" (README.md) (inferred from code) |
| 3 | Correct hours and pay arithmetic | Shift and tip code in `burgerCodeEmployes/app.py` (inferred) |
| 4 | Easy to change the database later | README claims a Postgres switch (README.md). Not implemented yet. |

## Stakeholders

| Role | Interest |
|------|----------|
| Restaurant owner or manager | Uses the API to track shifts, tips and pay. (README.md) |
| Kiosk or LAN operator | Runs the service on a local machine. (README.md) |
| Developers and maintainers | Extend and test the code. (inferred) |
