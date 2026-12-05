# 12. Glossary

Domain terms used in the code and in these docs, plus the acronyms used here. Sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record: a short, dated note on one decision. See [04-adr](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder (12 sections). |
| C4 model | A set of diagrams at four zoom levels (context, container, component, code). See [03-c4-model](../03-c4-model/README.md). |
| Clock-in and clock-out | The start and end of a shift. |
| Employee | A staff member with a name, a role, an hourly rate and an active flag. |
| Hourly rate | Pay per hour, used for the weekly pay estimate. |
| Hours | The length of a closed shift in hours, rounded to 2 decimals. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4). |
| Open shift | A shift with no clock-out time. It has no hours yet. |
| OpenAPI | The machine-readable API description that FastAPI serves, shown at `/docs`. |
| Pydantic | The Python library that validates the request bodies. |
| Role | One of `cashier`, `grill`, `fry` or `manager`. |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| Shift | One work period, from clock-in to clock-out. |
| SQLite | The file-based database used by default. |
| SQLModel | The Python library that combines Pydantic models and SQLAlchemy tables. |
| Tip allocation | The split of one day's tip pool between employees by hours worked. Only the summary is stored. |
| Tip pool | The total tips for one day, to be split. |
| Uvicorn | The ASGI server that runs the FastAPI app. |
| Weekly report | Hours, estimated pay and shift count for one employee over the last 7 days (a rolling window). |
