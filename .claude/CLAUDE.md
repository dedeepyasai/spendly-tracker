# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Spendly tracker is a lightweight personal expense tracker built with Flask and SQLite.

The app is at an early stage. The landing page, auth pages (register and login templates), and legal pages are built. Expense logic, the database, and sessions are not built yet. Routes that are not built are listed under [Implemented vs stub routes](#implemented-vs-stub-routes).

## Architecture

```
expense-tracker/
├── app.py                  # Flask app: every route, the only entrypoint
├── requirements.txt        # Pinned Python dependencies
├── .gitignore              # Ignored: venv/, *.db, __pycache__/, .env, .claude/plans/
├── database/
│   ├── __init__.py         # Empty package marker
│   └── db.py               # Stub: get_db(), init_db(), seed_db() to be written
├── static/
│   ├── css/
│   │   ├── style.css       # Site-wide design system and shared components
│   │   └── landing.css     # Landing-page-only styles (hero, video modal)
│   └── js/
│       └── main.js         # Global JS, loaded on every page (currently empty)
├── templates/
│   ├── base.html           # Shared layout: navbar, footer, blocks
│   ├── landing.html        # "/" page: hero, features, CTA, video modal
│   ├── login.html          # "/login" page: sign-in form
│   ├── register.html       # "/register" page: sign-up form
│   ├── terms.html          # "/terms" page: terms and conditions
│   └── privacy.html        # "/privacy" page: privacy policy
├── file.txt                # Scratch file of pasted prompts, not app code (see Warnings)
├── venv/                   # Local virtualenv (git-ignored, do not edit)
└── __pycache__/           # Python bytecode cache (git-ignored)
```

### Where things belong

- **New route or view logic:** `app.py`. Add it under the "Routes" banner. Placeholder routes go under the "Placeholder routes" banner.
- **Database code:** `database/db.py`. Put connection, schema, and seed functions there. Do not create the database inside `app.py`.
- **New page:** a template in `templates/` that extends `base.html`, plus a route in `app.py`.
- **Shared CSS** (variables, buttons, form inputs, cards, nav, footer): `static/css/style.css`.
- **Styles used by one page only:** a new `static/css/<page>.css`, linked from that page's `{% block head %}`. This is how `landing.css` is handled.
- **Shared JS:** `static/js/main.js`. Only put code here that every page needs.
- **Page-specific JS:** inline in that page's `{% block scripts %}`, as the landing page's video modal does.
- **Footer or navbar links:** `templates/base.html`. These show on every page, including the landing page.

### What each file contains and why

- **`app.py`** creates the `Flask` app and defines the routes. `render_template` renders the pages. The `if __name__ == "__main__":` block starts the dev server on port 5001 with `debug=True`.
- **`requirements.txt`** pins `flask==3.1.3`, `werkzeug==3.1.6`, `pytest==8.3.5`, and `pytest-flask==1.3.0`. Install with `venv/bin/pip install -r requirements.txt`.
- **`database/__init__.py`** is empty. It makes `database` an importable package.
- **`database/db.py`** is a stub. The comment inside lists `get_db()` (SQLite connection with `row_factory` and foreign keys on), `init_db()` (`CREATE TABLE IF NOT EXISTS`), and `seed_db()` (sample data). Nothing imports it yet.
- **`static/css/style.css`** has these sections, in order: variables (colours, fonts, radii, widths), reset, navbar, main, hero (unused, see Warnings), buttons (`.btn-primary`, `.btn-ghost`), features, CTA, auth pages (`.auth-*`, `.form-*`, `.btn-submit`), legal pages (`.legal-*`), footer, and responsive breakpoints at 900px and 600px.
- **`static/css/landing.css`** has the hero (`.hs-*` classes) and the video modal (`.video-modal*`). It is linked only from `landing.html`.
- **`static/js/main.js`** is currently a comment only. It is included on every page.
- **`templates/base.html`** is the layout. It loads Google Fonts (DM Serif Display, DM Sans) and `style.css`, renders the navbar and footer, and defines the `title`, `head`, `content`, and `scripts` blocks.
- **`templates/landing.html`** extends `base.html`. It has the hero, the video modal (a hidden overlay with a YouTube iframe), the features section, the CTA section, and an inline script for the modal.
- **`templates/login.html`** and **`templates/register.html`** extend `base.html` and use the `.auth-*` classes. Their forms POST to `/login` and `/register` (see Warnings).
- **`templates/terms.html`** and **`templates/privacy.html`** extend `base.html`. They use the `.auth-card` and `.legal-*` classes for long-form text.
- **`.gitignore`** excludes `venv/`, `expense_tracker.db`, `spendly.db`, `__pycache__/`, `*.pyc`, `*.pyo`, `.env`, `.DS_Store`, and `.claude/plans/`.
- **`file.txt`** is not app code. It holds pasted prompts from earlier work. It is tracked in git and should not be used as a source of truth.

## Commands

The project uses a virtualenv at `venv/` (Python 3.14.6, per `venv/pyvenv.cfg`). The system `python3` does not have Flask, so always use `venv/bin/python` and `venv/bin/pip`.

```bash
# Setup (first time)
python3 -m venv venv
venv/bin/pip install -r requirements.txt

# Run the dev server at http://127.0.0.1:5001 (debug mode)
venv/bin/python app.py

# Tests: pytest and pytest-flask are installed, but no test files exist yet
venv/bin/pytest
venv/bin/pytest tests/test_x.py::test_name   # single test, once tests exist

# Smoke-check a route without starting the server
venv/bin/python -c "from app import app; print(app.test_client().get('/').status_code)"
```

No linter or formatter is configured.

## Code style

These conventions come from the existing code. Follow them when you add to it.

- **Indentation:** 4 spaces in Python, HTML, and CSS.
- **Python:** double quotes. Route functions are short and return `render_template(...)` or a plain string for placeholders. Section headers use a `# ---- #` banner, with the text centred between the rules.
- **CSS:** section headers use a `/* ---- */` banner with a title, one section per concern. Class names are lowercase and hyphenated. Each feature gets a short prefix: `auth-*`, `form-*`, `btn-*`, `legal-*`, `hs-*` (landing hero), `video-modal*`, `feature-*`, `cta-*`, `footer-*`, `nav-*`.
- **CSS colours:** use the variables in `style.css :root` (`--ink`, `--accent`, `--border`, etc.) instead of new hex values. The exception is `landing.css`, which hardcodes its hero colours.
- **HTML:** Jinja `{% block %}` tags are on their own lines. Links use `url_for('endpoint')`. Footer and navbar links use absolute paths such as `/terms`.
- **JS:** vanilla JS in an IIFE, with `var` and `function` declarations as in the landing modal. Do not add libraries.
- **Commits:** the history uses a `landing: <what changed>` prefix, for example `landing: add privacy policy page and route`.

## Tech constraints

- **Python 3.14** in `venv/`. Use the venv interpreter.
- **Flask 3.1.3** and **Werkzeug 3.1.6** are pinned. Do not upgrade them without a reason.
- **SQLite** is the planned database. It is not wired up. The only database file expected is `spendly.db`, which is git-ignored.
- **No JavaScript framework and no JS dependencies.** Vanilla JS only.
- **No build step.** Templates and static files are served directly.
- **Fonts** come from Google Fonts in `base.html`. The site needs network access to render them correctly.
- **Dev server only:** the app runs with `debug=True` on a hardcoded port 5001.

## Implemented vs stub routes

| Route | Method | Status | Notes |
|---|---|---|---|
| `/` | GET | Implemented | Renders `landing.html` |
| `/register` | GET | Implemented (template only) | Renders the form. POST returns 405. |
| `/login` | GET | Implemented (template only) | Renders the form. POST returns 405. |
| `/terms` | GET | Implemented | Renders `terms.html` |
| `/privacy` | GET | Implemented | Renders `privacy.html` |
| `/logout` | GET | Stub | Returns "Logout — coming in Step 3" |
| `/profile` | GET | Stub | Returns "Profile page — coming in Step 4" |
| `/expenses/add` | GET | Stub | Returns "Add expense — coming in Step 7" |
| `/expenses/<int:id>/edit` | GET | Stub | Returns "Edit expense — coming in Step 8" |
| `/expenses/<int:id>/delete` | GET | Stub | Returns "Delete expense — coming in Step 9" |

No route reads or writes a database. Every route is GET-only.

## Warnings and things to avoid

- **Auth forms do not work yet.** `login.html` and `register.html` POST to `/login` and `/register`, but those routes accept GET only. Submitting either form returns 405. Adding POST handling is a real change to the route, not a template fix.
- **Do not commit `file.txt`.** It is a scratch file of pasted prompts, tracked in git, and not part of the app. Removing it from the repo is undecided, so ask before deleting it.
- **Do not edit `venv/` or `__pycache__/`.** Both are generated.
- **Do not use the system `python3`** to run the app or tests. It lacks Flask.
- **Do not add JS libraries or a framework.** The project is vanilla JS only.
- **Do not put secrets in the repo.** `.env` is git-ignored, but nothing reads it yet. Do not add keys to `app.py` or templates.
- **Do not hardcode the database path or create tables in `app.py`.** Database code belongs in `database/db.py`.
- **Do not deploy with `debug=True`.** The `app.run` call in `app.py` enables the debugger.
- **Legal and landing content is placeholder:**
  - The modal's YouTube ID `aqz-KE-bpKQ` is a placeholder. The owner plans to replace it.
  - "Last updated: December 2026" in `terms.html` and `privacy.html` is a placeholder date.
  - `privacy.html` has no real contact address for "Contact Us".
  - `privacy.html` says data is stored in the Spendly database. That database does not exist yet.
- **Footer links:** `/terms` and `/privacy` are live. The footer is in `base.html`, so changes there affect every page.
- **Unused CSS:** `style.css` still has hero rules (`.hero`, `.hero-*`, `.mock-*`) that no template uses. Do not reuse them. Prefer the `hs-*` classes in `landing.css`, or delete the dead rules if you are cleaning up.
- **Scope of changes:** when a task names specific parts of a page, change only those parts. The owner has asked for this on earlier tasks.
- **Placeholder routes return plain text.** Replacing one means changing its function in `app.py`. Do not add a template for a route that is still a stub unless the task asks for it.
- **Do not hardcode colours in `landing.css`** for new work. The hero hardcodes its values to match a design mockup, so other parts of the site should use variables.
