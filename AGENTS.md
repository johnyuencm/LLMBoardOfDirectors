# AGENTS.md

## Dev environment

Boardroom has a Python backend (FastAPI and a Typer CLI) in `src/boardroom` and a
React/Vite frontend in `frontend/`. The code is on the **`master`** branch. The
default branch, `main`, has only a `LICENSE` file. Base all work on `master`.

### From clone to running app

You need Python 3.10 or later and Node.js 18 or later.

1. Create the venv: `python3 -m venv .venv`
2. Activate the venv: `source .venv/bin/activate`
3. Install the package and the `dev` extra (it adds pytest, black and mypy):
   `pip install -e ".[dev]"`
4. Install the frontend packages: `npm --prefix frontend ci`
5. Build the frontend into `frontend/dist`: `npm --prefix frontend run build`
6. Run the tests: `pytest -q`. Success is `2 failed, 287 passed`. The 2 failures
   are a known bug (issue #3, see "Tests, lint and types").
7. Read "Bind the server to localhost only" and "Paid calls" below. In the UI, a
   meeting start and a key check can cost money.
8. Start the app: `boardroom serve`. Then open `http://127.0.0.1:8000`.

Run every command from the repo root. In each new shell, activate the venv again
(step 2). The editable install (`-e`) uses the code in `src/boardroom` directly,
so edits need no new install.

### Services

| Service | Command | Notes |
| --- | --- | --- |
| Backend API + WebSocket | `boardroom serve` | Serves `/api/*`, `/ws/meeting` and the built frontend at `/`. Defaults: `--host 127.0.0.1`, `--port 8000`. Localhost only (see caveats). |
| Backend with hot reload | `uvicorn boardroom.api.main:app --reload --host 127.0.0.1 --port 8000` | Use it only for live backend reloads. `boardroom serve` does not reload. Keep `--host 127.0.0.1`. |
| Frontend (build) | `npm --prefix frontend run build` | Writes `frontend/dist`, which the backend serves. Build again after each frontend change. |
| CLI | `boardroom --help` | Three steps: `briefing submit`, then `agents select`, then `meet` (see `README.md`). |

### Non-obvious caveats

- **Run the app with `boardroom serve`, not the Vite dev server.**
  `frontend/vite.config.ts` has no proxy for `/api` or `/ws`. The frontend sends
  `fetch("/api/...")` and `new WebSocket(window.location.host + "/ws/meeting")` to
  its own origin. So `npm --prefix frontend run dev` (port 5173) cannot reach the
  backend. For live backend reloads, use the hot-reload command in the table.
- **Bind the server to localhost only.** The API has no auth. It stores API keys
  (`/api/config/keys`) and can rewrite `config.yaml`. `boardroom serve` accepts
  only `127.0.0.1` or `localhost` as `--host`. A cloud preview is not an exception:
  a non-local bind, such as `0.0.0.0`, is not allowed without auth. The
  `--allow-insecure-host` override also needs the owner's approval.
- **`PUT /api/config` and the UI settings rewrite `config.yaml` in place.** After a
  config test, run `git checkout config.yaml` to discard the change. The frontend
  build rewrites the tracked file `frontend/tsconfig.app.tsbuildinfo`. If you do not
  want to commit that change, run `git checkout frontend/tsconfig.app.tsbuildinfo`.

### Paid calls: get the owner's approval first

Calls to OpenRouter (LLM) and Tavily (web search) can cost money. Get the owner's
approval before any call to them.

- **OpenRouter.** A meeting calls OpenRouter: CLI `boardroom meet` or the UI chat
  "start". Each API key check also calls it: `boardroom agents select --validate`,
  `boardroom agents key set --validate`, `boardroom agents key check`, and the key
  check or key save in the UI.
- **Tavily.** A meeting can call Tavily when `config.yaml` sets
  `web_search.provider: tavily` and `TAVILY_API_KEY` is set. The default provider
  is `ddgs`, which is free. `PUT /api/config` can change the provider. Get the
  owner's approval before you change the provider to `tavily`.
- **Work without keys.** With no OpenRouter key, these parts still work: the
  server, the UI, the `/api/*` reads except the model list, and the CLI steps
  `briefing submit` and `agents select` (without `--validate`). A meeting start
  fails on the LLM call.
- **Keys for an approved run.** Put `OPENROUTER_API_KEY` in `.env` at the repo
  root (see `.env.example`), or export it. `boardroom` commands load `.env`. The
  raw `uvicorn` command does not. A key saved with `boardroom agents key set` also
  works when the variable is not set.

## Tests, lint and types

Activate the venv first.

- Tests: `pytest -q`. A clean install gives `2 failed, 287 passed`. The 2 known
  failures are `test_pipeline_runs_full_chain` and
  `test_pipeline_handles_connector_errors_gracefully` in
  `tests/test_knowledge/test_pipeline.py` (issue #3). Any other failure means the
  setup is broken. The tests use fakes for the LLM, web search and HTTP calls.
  They need no API key and no network.
- Format: `black src tests`. Some files do not match the black format, so
  `black --check` fails on a clean checkout.
- Types: `mypy` (settings in `pyproject.toml`). It reports errors on a clean
  checkout, for example missing stubs for `feedparser` and `duckduckgo_search`.
  Use its output as advice only.
- Frontend types and build: `npm --prefix frontend run build`. It runs `tsc -b`,
  then `vite build`.

## Docker (optional)

Use Docker only for a prod-style check, and only when Docker is already installed.
`boardroom serve` is the normal way to run the app.

1. Start: `BOARDROOM_HOST_PORT=127.0.0.1:18000 docker compose up --build`
2. Open `http://127.0.0.1:18000`.
3. Stop and remove the container: `docker compose down`

- Keep the `127.0.0.1:` prefix. Without it, Compose publishes the API on all host
  interfaces, with no auth.
- `.env.example` shows `# BOARDROOM_HOST_PORT=18000`, with no prefix. If you set
  this variable in `.env`, keep the prefix: `BOARDROOM_HOST_PORT=127.0.0.1:18000`.
- The Compose file sets `restart: unless-stopped`. Docker restarts the container
  after a crash or a Docker restart. Run `docker compose down` when you are done.
- The container gets `OPENROUTER_API_KEY` and `TAVILY_API_KEY` from `.env` or the
  shell. The paid-call rules apply.
