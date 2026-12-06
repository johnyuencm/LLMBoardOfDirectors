# AGENTS.md

## Dev environment

Boardroom is a Python (FastAPI + Typer CLI) backend under `src/boardroom` plus a
React/Vite frontend under `frontend/`. The app lives on the **`master`** branch
(the default `main` branch contains only a `LICENSE`); do development on `master`.

### Services

| Service | Dir | Dev command | Notes |
| --- | --- | --- | --- |
| Backend API + WebSocket | repo root | `source .venv/bin/activate && boardroom serve` | Serves `/api/*`, `/ws/meeting` and the built frontend at `/`. Defaults: `--host 127.0.0.1`, `--port 8000`. Localhost only (see caveats). |
| Backend with hot reload | repo root | `uvicorn boardroom.api.main:app --reload --host 127.0.0.1 --port 8000` (venv active) | Use it only for live backend reloads. `boardroom serve` does not reload. Keep `--host 127.0.0.1`. |
| Frontend (build) | `frontend/` | `npm --prefix frontend run build` | Outputs `frontend/dist`, which the backend serves. Rebuild after frontend edits. |
| CLI | repo root | `boardroom --help` (venv active) | Three-step flow: `briefing submit` → `agents select` → `meet` (see `README.md`). |

### Non-obvious caveats

- **Run the app with `boardroom serve`, not the Vite dev server.** `frontend/vite.config.ts`
  has **no `/api` or `/ws` proxy**, and the frontend uses same-origin
  `fetch("/api/...")` / `new WebSocket(window.location.host + "/ws/meeting")`.
  So `npm run dev` (port 5173) cannot reach the backend. The full-stack dev loop
  is: `npm --prefix frontend run build` once (rebuild on frontend changes), then
  `boardroom serve`. For live backend reloads, use the hot-reload command in the table.
- **Bind the server to localhost only.** The API has no auth. It stores API keys
  (`/api/config/keys`) and can rewrite `config.yaml`. `boardroom serve` accepts
  only `127.0.0.1` or `localhost` as `--host`. A cloud preview is not an exception:
  a non-local bind, such as `0.0.0.0`, is not allowed without auth. The
  `--allow-insecure-host` override also needs the owner's approval.
- **The dev environment uses a virtualenv at `.venv`** (gitignored). The package
  is installed editable, so backend hot-reload picks up `src/boardroom` edits.
- **`OPENROUTER_API_KEY` is required to run an actual debate/meeting** (LLM calls
  go to OpenRouter). Without the key, these parts still work: the server, the UI,
  the `/api/*` reads, and the CLI steps `briefing submit` and `agents select`
  (without `--validate`). A meeting start (CLI `boardroom meet` or the UI chat
  "start") fails on the LLM call. To set the key, put it in `.env` at the repo root
  (see `.env.example`) or export it. `boardroom` commands load `.env`. The raw
  `uvicorn` command does not.
- **Get the owner's approval before any real OpenRouter call.** These calls can use
  paid credits. The rule covers a meeting and each API key check: `--validate`,
  `boardroom agents key check`, and the key check or key save in the UI. Do dev
  work without a key. Tests use a fake LLM and need no key.
- **`PUT /api/config` and settings changes rewrite `config.yaml` in place.** If
  you exercise config edits while testing, `git checkout config.yaml` afterward to
  avoid committing churn. `frontend/tsconfig.app.tsbuildinfo` is tracked and gets
  rewritten by `npm run build`; restore it too if you don't intend to commit it.

### Lint / test / build

- Backend tests: `pytest` (venv active) — ~289 tests, no network needed (LLM is mocked).
- Formatting: `black src tests` (repo currently has pre-existing formatting drift;
  `black --check` is not clean on a fresh checkout).
- Types: `mypy` per `pyproject.toml` is not clean out of the box (missing
  third-party stubs, e.g. `feedparser`/`duckduckgo_search`); treat as advisory.
- Frontend build/typecheck: `npm --prefix frontend run build` (runs `tsc -b` then `vite build`).
- Docker (full prod-style UI): `BOARDROOM_HOST_PORT=127.0.0.1:18000 docker compose up --build`,
  then open `http://127.0.0.1:18000`. Keep the `127.0.0.1:` prefix. Without it,
  Compose publishes the API on all host interfaces, with no auth.
