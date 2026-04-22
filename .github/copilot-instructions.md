# Copilot Workspace Instructions

## ✅ Before Committing

**Mandatory checklist—every commit:**

```bash
uv run ruff check .     # Lint (Python 3.13, line length 88)
uv run pytest           # Test (25 tests, httpx client)
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000  # Verify runs
```

- [ ] Lint passes (no errors)
- [ ] All tests pass
- [ ] No unused imports or variables

## Project

**Soc Ops**: FastAPI + HTMX + Jinja2 social bingo game. Players find people matching prompts to mark squares and get 5 in a row.

**Key files:**
- `app/main.py` – FastAPI routes & HTMX endpoints
- `app/game_service.py` – GameSession state (signed cookies via itsdangerous)
- `app/game_logic.py` – Board generation & bingo detection
- `app/templates/` – Jinja2 components
- `tests/` – pytest with httpx TestClient

**Conventions:**
- snake_case functions/variables, PascalCase classes
- Type hints required on all functions
- CSS utilities: [css-utilities.instructions.md](instructions/css-utilities.instructions.md)
- Frontend design: [frontend-design.instructions.md](instructions/frontend-design.instructions.md)

## Critical Gotchas

1. **HTMX needs full browser** – Never use VS Code Simple Browser. Use `"$BROWSER" http://localhost:8000`
2. **Session state is server-side** – GameSession manages state; client state not auto-synced
3. **Use `uv` not `pip`** – `pyproject.toml` is source of truth; deps pre-compiled in `uv.lock`
4. **Hot reload limits** – `app/` changes auto-reload; CSS & templates need browser refresh
