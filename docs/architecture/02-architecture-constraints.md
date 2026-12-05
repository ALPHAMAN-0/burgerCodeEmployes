# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Python 3.11 or newer | `pyproject.toml` (`requires-python`) |
| FastAPI web framework | `requirements.txt`, `pyproject.toml` |
| SQLModel for models and persistence | `requirements.txt`, `burgerCodeEmployes/models.py` |
| SQLite file database by default | `burgerCodeEmployes/app.py` (`DATABASE_URL`) |
| Runtime versions pinned in requirements | `requirements.txt` |
| Single Python package layout | `burgerCodeEmployes/` directory |

## Organisational constraints

Not applicable: the repo holds no team, process or schedule rules. The team size is unknown.

## Conventions

- Source files use `from __future__ import annotations`.
- Route handlers open a short database session with `with get_session() as s`.
- Errors use `HTTPException` with status codes 400, 404 and 409.
- Tests use FastAPI `TestClient` with pytest (`tests/test_app.py`).
- Licence is MIT (`LICENSE`, README.md).
