# 7. Deployment view

## How it is run

Setup and run, as in the README quick start:

1. Create and activate a virtual environment.
2. Install pinned dependencies with `pip install -r requirements.txt`.
3. Start the server with uvicorn, module path burgerCodeEmployes.app, app object app, and the --reload flag.
4. Open the docs page at /docs on the same host.

The `--reload` flag is for development. Start without it for a long-running kiosk.

## Infrastructure

| Item | Detail |
|------|--------|
| Runtime | One Python process with uvicorn (`requirements.txt`) |
| Database | SQLite file burgerCodeEmployes.db in the working directory, created at startup (`burgerCodeEmployes/app.py`) |
| Container | Not applicable: no Dockerfile in the repo. |
| Hosting | Not applicable: no hosting config in the repo. Runs on a local machine (README.md). |
| CI and CD | Not applicable: no workflow files in the repo. |

## Environment variables

| Name | Used by | Notes |
|------|---------|-------|
| `DATABASE_URL` | `tests/test_app.py` sets it | `burgerCodeEmployes/app.py` does not read it. The database URL is hardcoded there. |

No other environment variables are read.

## Dependencies

Runtime pins are in `requirements.txt`. The version ranges in `pyproject.toml` are lower bounds. Dev extras are pytest and httpx.
