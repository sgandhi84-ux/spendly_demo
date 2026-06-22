# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Run the app (http://localhost:5001)
python app.py

# Run all tests
pytest

# Run a single test file
pytest tests/test_auth.py

# Run a single test by name
pytest -k "test_login"
```

## Architecture

**Spendly** is a Flask personal expense tracker built as a step-by-step tutorial. The app uses SQLite for persistence and Jinja2 for server-rendered HTML.

### Request flow

All routes are defined in [app.py](app.py). Templates extend [templates/base.html](templates/base.html), which provides the `<nav>`, `<main>`, and `<footer>` layout with `{% block content %}` as the page body slot.

### Database layer

`database/db.py` is the single data-access module. It must export three functions:
- `get_db()` — returns a SQLite connection with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`
- `init_db()` — creates tables using `CREATE TABLE IF NOT EXISTS`
- `seed_db()` — inserts sample development data

The SQLite file is `expense_tracker.db` (gitignored). Call `init_db()` before the first request or via a CLI command.

### Template conventions

Auth pages (`login.html`, `register.html`) check `{% if error %}` to render an inline error message passed from the route as a template variable. Forms POST to their own route path.

### Tutorial structure

Routes in `app.py` marked "coming in Step N" are intentional stubs — they are filled in during the tutorial steps. Steps 1–9 cover: database setup, user model, auth (register/login/logout), profile, dashboard, expense CRUD.
