---
applyTo: "**"
---

# Copilot Workspace Instructions

## ✅ MANDATORY Developer Checklist

**Before committing, run in order:**
1. `uv run ruff check .` — Lint must pass with no errors
2. `uv run pytest` — All 25 tests must pass
3. `uv run uvicorn app.main:app --reload` — Dev server must start

---

## 🎯 Quick Reference

| Task | Command |
|------|---------|
| Setup | `uv sync` |
| Dev Server | `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000` |
| Tests | `uv run pytest` |
| Lint | `uv run ruff check .` |

## 📚 Project Overview

**Soc Ops** — Social Bingo game (FastAPI + Jinja2 + HTMX) with:
- Cookie-based sessions, auto-save, bingo detection
- **Stack**: Python 3.13+, FastAPI, Jinja2, HTMX, custom CSS utilities
- **Architecture**: `app/main.py` (routes), `game_logic.py` (bingo), `game_service.py` (sessions)

## 📁 File-Level Instructions

- [css-utilities.instructions.md](instructions/css-utilities.instructions.md) — CSS patterns
- [frontend-design.instructions.md](instructions/frontend-design.instructions.md) — Component design
- [general.instructions.md](instructions/general.instructions.md) — General rules

## 🔄 Core Patterns

**Session Management**: Cookie-based, `GameSession` in `game_service.py`, auto-saved via POST `/toggle/{square_id}`

**HTMX Workflow**: Client POST → server returns partial HTML fragments (never full pages)

**Bingo Detection**: `game_logic.py:check_bingo()` checks rows, columns, diagonals

**Tests**: `test_game_logic.py` (board/detection), `test_api.py` (endpoints) — run `uv run pytest`

## ⚠️ Common Pitfalls

1. **HTMX responses**: Always return partial HTML, never full `<!DOCTYPE>` pages
2. **Session secret**: Hardcoded in main.py — dev only
3. **Board uniqueness**: Ensure questions unique per player
4. **Diagonals**: Test anti-diagonals in bingo detection

## 🛠️ When to Use Copilot

✅ **Good**: Test cases, Jinja2 components, CSS utilities, quiz themes in `data.py`

❌ **Risky**: HTTP logic without HTMX knowledge, session middleware changes, file renames without testing

## 🔗 Resources

- [FastAPI](https://fastapi.tiangolo.com/) | [HTMX](https://htmx.org/) | [Jinja2](https://jinja.palletsprojects.com/)
- [Lab Guide](../../workshop/00-overview.md)
