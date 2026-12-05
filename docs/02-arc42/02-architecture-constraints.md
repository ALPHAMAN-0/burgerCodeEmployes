# 2. Architecture constraints

This section lists the limits the team works within: technical choices that are fixed, organisational rules, and the code conventions that every change follows.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3.11 or newer | `pyproject.toml` (`requires-python`) |
| FastAPI 0.115.0 web framework | `requirements.txt` (pinned); `pyproject.toml` (lower bound 0.115.0) |
| uvicorn 0.32.0 as the server | `requirements.txt` (pinned) |
| Pydantic 2.9.0 for request schemas | `requirements.txt` (pinned) |
| SQLModel 0.0.22 for models and persistence | `requirements.txt` (pinned); `burgerCodeEmployes/models.py` |
| SQLite file database, fixed URL | `burgerCodeEmployes/app.py` (`DATABASE_URL` is a constant) |
| Single Python package `burgerCodeEmployes/` | Repository layout |

## Organisational constraints

Not applicable: the repository holds no team, process or schedule rules. The licence is MIT (`LICENSE`).

## Conventions

- Source files start with `from __future__ import annotations`.
- Each route handler opens a short database session with `with get_session() as s`.
- Errors use `HTTPException` with status codes 400, 404 and 409, and short English messages.
- Tests use FastAPI `TestClient` with pytest (`tests/test_app.py`). Test settings are in `pyproject.toml`.
- Route handlers and models live in two modules, `app.py` and `models.py`. There is no separate service or repository layer.

**Evidence:** `pyproject.toml`, `requirements.txt`, `burgerCodeEmployes/app.py`, `burgerCodeEmployes/models.py`, `tests/test_app.py`, `LICENSE`
