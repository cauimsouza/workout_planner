# Workout Planner

Workout Planner is a self-hosted, mobile-first workout tracker. It uses FastAPI and SQLModel over SQLite, with a single HTML page, plain JavaScript, Pico CSS, and HTMX. There is no frontend build step. See [the README](readme.md) for setup and deployment and [the architecture guide](docs/architecture.md) for the API, schema, and offline design. Use the current code to verify behavior when documentation differs.

## Where to make changes

| Area | Entry points |
| --- | --- |
| Backend | `app.py` serves the page, HTML fragments, and JSON APIs. `models.py` defines the schema, `database.py` handles startup initialization and migrations, and `auth.py` verifies Cloudflare Access JWTs. |
| App shell and one-off forms | `index.html` contains layout, CSS, hash navigation, shared confirmation banners, and the HTMX forms for standalone logging, the load calculator, and bodyweight. Follow their routes in `app.py` and their offline equivalents in `sw.js`. |
| Workout and History | `static/workout.js` manages the session wizard, cycle/week selection, session editing, load suggestions, history, and trends. It loads `/api/program` and exposes `window.WorkoutApp` and the `program-data` event. |
| Program and movement selection | `static/program.js` edits workout days and movements. Reuse `window.ProgramApp.openPicker` for searchable movement selection. The log form submits the selected movement through its required `exercise_name` select. |
| Movement identity | `movement_names.py` normalizes names. `movements.py` handles renames, merges, deletion constraints, and aliases used by delayed uploads. `rename_movements.py` uses the same logic. |
| Offline | `sw.js` caches the app and handles offline HTMX reads and writes. `static/offline.js` refreshes IndexedDB and replays pending HTMX writes through `/api/sync`. |

## Behavior to preserve

- Keep standalone logs and workout sessions distinct. Standalone logs use `POST /exercises/` and accept blank or omitted RPE. The load calculator still requires a target RPE. Sessions use `POST /api/workout-sessions` and may also contain entries without RPE.
- The Workout page stays in the current cycle. A workout logged in the final week opens that logged session. Only **Start cycle N** selects the next cycle. Session editing reuses the existing `client_id`, and in-progress changes to exercise order or alternatives stay on the session snapshot.
- Session drafts and queued session uploads live in `localStorage`. HTMX offline writes use IndexedDB and a different replay path. When changing form fields, validation, payloads, or result markup, check the server handler, the service worker fallback, and replay of existing queued records. Keep session retries idempotent and resolve renamed movements through the existing aliases.
- Schema upgrades happen at startup in `database.py`. Check changes against existing SQLite data as well as an empty database. Follow the existing migration pattern for backups and repeatable upgrades.
- Keep iPhone Safari and the installed home-screen app in mind. Reuse the date and decimal helpers in `index.html`, retain support for decimal commas, and check that the keyboard leaves picker controls and feedback visible. Use `window.showConfirmation` for confirmations that share the banner above the bottom controls.
- `app.py` fingerprints script URLs in the page. When adding a static asset needed offline, update `STATIC_ASSETS` and the cache version in `sw.js` as described in the architecture guide.

## Run and verify

- Install `requirements.txt` in a virtual environment. Set `CF_ACCESS_TEAM_DOMAIN`, `CF_ACCESS_AUD`, and `DATABASE_PATH` for local runs, then use `uvicorn app:app --reload --port 8000` from the repo root. Use a temporary SQLite database for tests. For isolated HTTP or browser tests, override `get_current_user` in the test harness with a test user and leave production auth in place.
- There is currently no checked-in automated test suite. Run `git diff --check`, use `node --check` on changed JavaScript and `python -m py_compile` on changed Python, and exercise the affected route or UI flow. Check offline replay when changing logging, and use a narrow viewport or WebKit for mobile layout changes when available.
- The Docker image copies the app files at build time. Rebuild the image to deploy source changes. `start_docker.sh` runs `workout-tracker` on `127.0.0.1:8000` with the `workout-data` volume mounted at `/app/data`. Preserve that volume when replacing the container and check that the app responds afterward. Configuration and backup credentials live outside Git.
