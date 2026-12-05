# 8. Crosscutting concepts

This section lists the concepts that apply across the code: persistence, sessions, validation, errors, time, rounding and the API docs.

| Concept | How it is done | Source |
|---------|----------------|--------|
| Persistence | SQLModel tables. `SQLModel.metadata.create_all` runs at startup. No migrations. | `burgerCodeEmployes/models.py`, `burgerCodeEmployes/app.py` |
| Sessions | One short session per request, opened by `get_session()`. Each write commits, then refreshes the object. | `burgerCodeEmployes/app.py` |
| Validation | Pydantic request models. `role` is an enum, so other values are rejected. `hourly_rate` has `ge=0` on the table model only (see R-11). | `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py` |
| Error handling | `HTTPException` with 400, 404 or 409 and a short English message. Invalid bodies get FastAPI's default 422. | `burgerCodeEmployes/app.py` |
| Time | Naive UTC timestamps from `datetime.utcnow()`. Responses use ISO text. The tip split uses the UTC day. | `burgerCodeEmployes/app.py` |
| Rounding | Hours, shares and pay are rounded to 2 decimals. The tip rounding remainder goes to the first employee in the split. | `burgerCodeEmployes/app.py` |
| API docs | FastAPI generates the OpenAPI description and serves it at `/docs`. | `burgerCodeEmployes/app.py` |
| Logging | Not applicable: no logging is configured. SQL echo is off (`echo=False`). | `burgerCodeEmployes/app.py` |
| Authentication and authorisation | Not applicable: no route checks a caller. See R-01 in [§11](11-risks-and-technical-debt.md). | `burgerCodeEmployes/app.py` |
| Configuration | Constants in code. No settings file and no environment variable read. | `burgerCodeEmployes/app.py` |
| Internationalisation | Not applicable: messages and field names are English only. | `burgerCodeEmployes/app.py` |

The domain model behind persistence is in [C4 Level 4](../03-c4-model/04-code.md).

**Evidence:** `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`
