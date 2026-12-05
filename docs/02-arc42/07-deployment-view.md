# 7. Deployment view

This section describes how the API is started and where it runs. No hosting or deployment files exist in the repository, so the view covers a local run.

## How it is run

Setup and run, as in the README quick start:

1. Create and activate a virtual environment.
2. Install the pinned dependencies with `pip install -r requirements.txt`.
3. Start the server with `uvicorn burgerCodeEmployes.app:app --reload`. The module is `burgerCodeEmployes.app` and the app object is `app`.
4. Open `http://localhost:8000/docs` on the same host.

The `--reload` flag is for development. Start without it for a long-running kiosk. The [C4 deployment diagram](../03-c4-model/05-deployment.md) shows this run.

## Infrastructure

| Item | Detail |
|------|--------|
| Runtime | One Python process with uvicorn (`requirements.txt`) |
| Database | SQLite file `burgerCodeEmployes.db` in the working directory, created at startup if missing (`burgerCodeEmployes/app.py`) |
| Container image | Not applicable: no Dockerfile in the repository. |
| Hosting | Not applicable: no hosting configuration in the repository. The README describes a local run. Production hosting is unknown. |
| CI and CD | Not applicable: no workflow files in the repository. |

## Environments

Only a local environment is visible. The README describes running it on a developer machine or a kiosk. No staging or production configuration exists.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `DATABASE_URL` | Set by `tests/test_app.py` to a temporary file. `burgerCodeEmployes/app.py` does not read it, so the app always uses its fixed SQLite file. | No. The app ignores it (R-03). |

No other environment variables are read.

## Dependencies

Runtime pins are in `requirements.txt`. The lower bounds in `pyproject.toml` match them. The `dev` extra in `pyproject.toml` adds pytest and httpx for the tests.

**Evidence:** `README.md`, `requirements.txt`, `pyproject.toml`, `burgerCodeEmployes/app.py`, `tests/test_app.py`
