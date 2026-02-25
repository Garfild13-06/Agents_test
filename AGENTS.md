# AGENTS.md

## Cursor Cloud specific instructions

This is a Python FastAPI demo server — a single-service application with all data mocked in-memory (no databases, no external services, no Docker).

### Key commands

| Action | Command |
|--------|---------|
| Install deps | `pip install -r requirements.txt` (also install `email-validator` for Pydantic `EmailStr`) |
| Run tests | `python3 -m pytest tests/ -v` |
| Run server (dev) | `python3 main.py` (starts on `0.0.0.0:8000` with reload when `DEBUG=true`) |
| API docs | `http://localhost:8000/docs` (Swagger UI) |

### Non-obvious notes

- `~/.local/bin` must be on `PATH` for user-installed pip scripts (`uvicorn`, `pytest`, etc.). The update script handles this.
- `email-validator` is not listed in `requirements.txt` but is required at runtime by `models.py` (`EmailStr`). The update script installs it separately.
- Tests use `FastAPI.TestClient` and do **not** require a running server.
- The default API key for the `/api/protected` endpoint is `demo-key-12345` (set in `config.py`).
- `pytest-asyncio` mode is `STRICT`; async tests require the `@pytest.mark.asyncio` decorator.
