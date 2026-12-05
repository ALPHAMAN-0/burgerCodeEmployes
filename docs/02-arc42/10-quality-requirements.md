# 10. Quality requirements

This section turns the quality goals from §1 into a tree and scenarios. Each scenario names its test status, so readers can see what is verified.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> S["Simplicity"]
    Q --> C["Functional correctness"]
    Q --> P["Security and privacy"]
    Q --> M["Changeability"]
    S --> S1["Small footprint: one process, one file<br/>(QS-03, NFR-01)"]
    S --> S2["Easy setup from the README<br/>(QS-03, NFR-03)"]
    C --> C1["Double clock-in is rejected<br/>(QS-01, FR-06)"]
    C --> C2["Tip split arithmetic<br/>(QS-02, FR-09)"]
    C --> C3["Clear errors for invalid state<br/>(QS-01, FR-06)"]
    P --> P1["Data stays on the local host<br/>(QS-04, NFR-02)"]
    M --> M1["Database can be swapped<br/>(QS-05, FR-13)"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is a real one only where the repository states it.

| ID | Quality | Scenario | Measure | Related requirement | Tested |
|----|---------|----------|---------|---------------------|--------|
| QS-01 | Functional correctness | An employee clocks in twice in a row. | The second request returns 409. | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) | Yes, `tests/test_app.py` |
| QS-02 | Functional correctness | A 100.00 tip pool is split between two employees with 4 and 6 closed hours on the same day. | Lines are 40.00 and 60.00. | FR-09 ([RTM](../05-rtm/README.md#functional-requirements)) | No |
| QS-03 | Simplicity | The app starts on a new host with no database file. | Tables are created at startup, with no manual step. Target not defined beyond this. | NFR-01, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | No |
| QS-04 | Security and privacy | The owner runs the service on the local network. | No request leaves the host. | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | No (static reading only) |
| QS-05 | Changeability | An operator switches to Postgres by changing one environment variable. | Works without a code change. Not implemented. | FR-13 ([RTM](../05-rtm/README.md#functional-requirements)) | No, not implemented (R-02) |

**Evidence:** `tests/test_app.py`, `burgerCodeEmployes/app.py`, `README.md`
