# 8. Crosscutting concepts

| Concept | How it is done | Source |
|---------|----------------|--------|
| Persistence | SQLModel tables. `create_all` runs at startup. No migrations. | `burgerCodeEmployes/models.py`, `burgerCodeEmployes/app.py` |
| Sessions | One short session per request, opened by `get_session`. Commit then refresh. | `burgerCodeEmployes/app.py` |
| Validation | Pydantic request models. Role is an enum. Rates must be zero or more in the table model. | `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py` |
| Error handling | `HTTPException` with 400, 404 or 409 and a short English message. | `burgerCodeEmployes/app.py` |
| Time | Naive UTC timestamps from `datetime.utcnow()`. Responses use ISO text. | `burgerCodeEmployes/app.py` |
| Rounding | Hours and money are rounded to 2 decimals. Tip rounding remainder goes to the first employee in the split. | `burgerCodeEmployes/app.py` |
| API docs | FastAPI generates OpenAPI at `/docs`. | `burgerCodeEmployes/app.py` |
| Logging | Not applicable: no logging is configured. SQL echo is off. | `burgerCodeEmployes/app.py` |
| Authentication and authorisation | Not applicable: no auth on any route. See [risks](11-risks-and-technical-debt.md). | `burgerCodeEmployes/app.py` |
| Internationalisation | Not applicable: messages and names are English only. | `burgerCodeEmployes/app.py` |
