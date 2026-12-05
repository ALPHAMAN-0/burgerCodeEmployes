# 10. Quality requirements

## Quality tree

- Quality
  - Simplicity
    - Small footprint (one process, one file)
    - Easy setup from the README
  - Correctness
    - Hours from clock-in and clock-out
    - Pay and tip split arithmetic
    - Clear errors for invalid state (409, 400, 404)
  - Privacy
    - Data stays on the local host
  - Changeability
    - Database can be swapped (not yet working)

## Quality scenarios

| ID | Scenario | Measure | Tested |
|----|----------|---------|--------|
| QS-01 | An employee clocks in twice in a row. | The second request returns 409. | Yes, `tests/test_app.py` |
| QS-02 | A 100.00 tip pool is split between two employees with 4 and 6 closed hours on the same day. | Lines are 40.00 and 60.00. | No |
| QS-03 | The app starts on a new host with no database file. | Tables are created at startup, no manual step. | No |
| QS-04 | The owner runs the service on the local network. | No request leaves the host. | No (static reading only) |
| QS-05 | An operator switches to Postgres by changing one environment variable. | Works without code change. | No, not implemented (see [risks](11-risks-and-technical-debt.md)) |
