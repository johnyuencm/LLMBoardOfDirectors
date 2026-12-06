---
reviewed_head_sha: dae36f7f8dd252671069d6f43a61700be40817f4
---

# PR #1 review: user advocate (phase 2)

- PR: johnyuencm/LLMBoardOfDirectors #1, adds `AGENTS.md` (dev-environment guide).
- Pinned head: `dae36f7f8dd252671069d6f43a61700be40817f4`. Later commits add only review files.
- Phase 1: `2026-12-06-pr1-tech_lead-project_manager.md` (FAIL), `-r2.md` (PASS).
- Method: read `AGENTS.md` at the pinned head. Read the code that each step names.
- Live run: not done. The brief forbids dependency install and server start. All claims below come from code reading.

## Verdict

**FAIL.** One high finding. A cold agent cannot go from clone to a running app and green tests with `AGENTS.md` alone. The doc has no install steps. The safety content (localhost bind, OpenRouter approval rule, Docker host prefix) is good and agrees with the code.

## Users

1. A new agent session that opens the repo cold. It must run the app and the tests safely.
2. The owner. The owner pays for OpenRouter and Tavily calls.

## Cold-start walk (by the doc only)

```
clone
  |
  v
checkout master ........ AGENTS.md:6-7 says "do development on master". No command. OK-ish.
  |
  v
create .venv ........... MISSING. AGENTS.md:31 says the venv exists. No `python -m venv .venv`.
  |
  v
pip install -e .[dev] .. MISSING. Only README.md "Quick start" has it. AGENTS.md does not link it.
  |
  v
npm install (frontend) . MISSING. `npm --prefix frontend run build` (:15, :24, :56) fails without node_modules.
  |
  v
build frontend ......... AGENTS.md:24 (in a caveat, not in the table order).
  |
  v
boardroom serve ........ AGENTS.md:13. Safe default 127.0.0.1:8000. Matches cli/app.py:61-85.
  |
  v
pytest ................. AGENTS.md:51. Needs the [dev] extra, which the doc never installs.
```

## Findings

### high-1: No install steps. The order from clone to run is not in the doc.

- Evidence: `AGENTS.md:31-32` says "The dev environment uses a virtualenv at `.venv`" and "The package is installed editable". It gives no command to make the venv or to install.
- `AGENTS.md:13-16,51,56` all assume `.venv`, `boardroom`, `pytest` and `frontend/node_modules` exist.
- `pytest`, `black` and `mypy` come only from the `dev` extra (`pyproject.toml` `[project.optional-dependencies]`). The doc does not say this.
- `npm --prefix frontend run build` needs `npm --prefix frontend ci` (or `install`) first. The doc does not say this. The build fails with `tsc: not found`.
- `README.md` "Quick start" has `python -m pip install -e .[dev]`, but no venv command. `AGENTS.md` does not point to it.
- The run order (install, build frontend, then serve) is split between the Services table (:11-16) and a caveat (:20-25). The table lists the backend before the frontend build.
- Impact: the cold agent must find the setup from other files. The stated job, "follow `AGENTS.md` alone, in order", fails.

### medium-1: Tavily is a paid path. The doc does not name it.

- Evidence: `AGENTS.md:40-43` names only OpenRouter calls.
- `tools/web_search.py:71-72` calls Tavily when `web_search.provider: tavily`. `models.py:217` default is `ddgs` (free).
- Two triggers reach web search: the `web_search` agent tool during a meeting, and the UI knowledge refresh `POST /api/knowledge/refresh` (`api/routes/knowledge.py:45,65`).
- `docker-compose.yml` passes `TAVILY_API_KEY` into the container. `.env.example` lists `TAVILY_API_KEY`.
- Also: `PUT /api/config` can rewrite `config.yaml` (`AGENTS.md:44`). So a settings test can turn Tavily on.
- Impact: low chance (needs opt-in config and a key), but the owner pays. Phase 1 low-5 is still open. For the owner, this is the second paid path, so I rank it medium.

### low-1: The Docker step does not say how to stop or remove the container.

- Evidence: `AGENTS.md:57-59`. `docker-compose.yml` sets `restart: unless-stopped`.
- The container restarts by itself until the agent runs `docker compose down`. The doc does not give that command. Easy reversal is weak.
- The bind guidance itself is correct. `127.0.0.1:18000` gives the Compose port `127.0.0.1:18000:8000`. The image binds `0.0.0.0` inside the container (`Dockerfile` CMD), so the host prefix is the only guard. The doc says this clearly.

### low-2: `.env.example` conflicts with the Docker safety rule.

- Evidence: `.env.example` shows `# BOARDROOM_HOST_PORT=18000` with no `127.0.0.1:` prefix. Compose reads `.env`.
- An agent that uncomments this line, and then runs `docker compose up` without the shell variable, publishes on all host interfaces.
- `AGENTS.md:57-59` does not warn about the `.env` value. The file is outside this PR, but the doc can name the risk.

### low-3: Docker is not marked optional, and the key need is not stated for Docker.

- Evidence: `AGENTS.md:57` lists Docker under "Lint / test / build" with no "optional" mark.
- A cold agent in a cloud box can try to install Docker. The doc does not say that `boardroom serve` is the normal path and Docker is only for a prod-style check.

### low-4: Small consistency gaps.

- "venv active" (:14, :16, :51) and `source .venv/bin/activate &&` (:13) mix two forms for one action.
- `npm run dev` (:23) and `npm run build` (:47) have no `--prefix frontend`. Other lines have it.
- "Lint / test / build" is a sub-heading of "Dev environment". A cold reader looks for it at top level.
- STE drift in old lines (:51-56: em dash, "out of the box", "treat as advisory"). Phase 1 low-6 says the same.

## What works well

- Localhost rule (:26-30) is strong and matches `cli/app.py:82-86`. The CLI error text tells the user how to recover.
- The OpenRouter approval rule (:40-43) names every key check that I found: `--validate` (`cli/agents.py:184`), `agents key check` (`cli/agents.py:271-273`), UI key check and UI key save with validate (`api/routes/config.py:63,89`).
- The doc says what works with no key (:33-37). This lets the agent do safe work first.
- The doc warns that raw `uvicorn` does not load `.env` (:38-39). This prevents a silent failure.
- Restore steps for `config.yaml` and `tsconfig.app.tsbuildinfo` (:44-47) give easy reversal.

## Shneiderman rules (doc surface)

| Rule | Note |
| --- | --- |
| Consistency | Partly. Mixed venv phrasing and mixed `--prefix` use (low-4). |
| Shortcuts for frequent users | Good. The Services table gives one-line commands. |
| Informative feedback | Good. Test count (~289) and known `black`/`mypy` drift tell the agent what "green" means. |
| Closure | Weak. No ordered checklist ends at "app runs, tests pass" (high-1). |
| Error prevention / simple handling | Good for bind and money (OpenRouter). Gap for Tavily (medium-1) and `.env` port (low-2). |
| Easy reversal | Good for `config.yaml`. Weak for Docker stop (low-1). |
| Internal locus of control | Good. The doc says when to ask the owner. |
| Short-term memory load | Weak. Setup facts are split across the table, caveats and `README.md`. |
| Clarity / hierarchy | Headings are clear. "Lint / test / build" level is odd (low-4). |
| Accessibility | Plain Markdown. No color-only data. No issue. |

## App UI mechanics

Not applicable. The PR changes only `AGENTS.md`. No app screen changes, so no `stress-walk.mjs` table is due.

## Not checked

- Did not install dependencies, run `pytest`, build the frontend, start the server or run Docker (brief forbids it).
- Did not confirm that `pytest` needs no network (for example, a Chroma embedding model download).
