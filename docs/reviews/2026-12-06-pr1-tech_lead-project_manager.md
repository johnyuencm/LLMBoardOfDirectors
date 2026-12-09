---
reviewed_head_sha: 9b8dde04dd283f86936983ce4cc3b21200dc7b72
---

# Review: PR #1 "docs: Cursor Cloud dev environment setup (AGENTS.md)"

Seat: tech_lead + project_manager (2-seat panel, docs-only PR).
Head: `9b8dde04dd283f86936983ce4cc3b21200dc7b72`. Base: `master` at `305dbb2`.

## Verdict

**FAIL (fix, do not close).** The doc is accurate for the current base. It is not stale.
Two medium items need a small edit. One item needs an owner decision.

## Branch state

```
main   675c7e6  (2026-04-03)  LICENSE only. No common history with master.
master 305dbb2  (2026-04-26)  full app. PR base. Not moved since PR creation.
PR     9b8dde0  = master + AGENTS.md (+46)
```

- `git diff origin/main...HEAD` fails: no merge base. The PR does not target `main`.
- The PR targets `master`. `master` has not moved since 2026-04-26. The diff applies clean (`mergeable_state: clean`).
- Neither branch has `AGENTS.md` or `CLAUDE.md`. No conflict.
- AGENTS.md:6-7 states this branch split correctly.

## Claim check (against master 305dbb2)

| AGENTS.md line | Claim | Evidence | Result |
| --- | --- | --- | --- |
| 5-6 | FastAPI + Typer, `src/boardroom`, `frontend/` | `pyproject.toml`, `src/boardroom/api`, `src/boardroom/cli` | true |
| 13 | `uvicorn boardroom.api.main:app` | `src/boardroom/api/main.py` | true |
| 13 | serves `/api/*`, `/ws/meeting`, built UI at `/` | `api/main.py:36-45`, `api/ws/meeting.py:28` | true |
| 14, 44 | build = `tsc -b && vite build` to `frontend/dist` | `frontend/package.json` scripts; `api/main.py:14-18` | true |
| 15 | CLI `briefing` / `agents` / `meet` | `cli/app.py:15-25` | true |
| 19-24 | no Vite proxy; same-origin fetch and WebSocket | `frontend/vite.config.ts` (port 5173 only); `frontend/src/api.ts`; `useMeetingSocket.ts:44` | true |
| 25 | `.venv` gitignored | `.gitignore:2` | true |
| 27-31 | `OPENROUTER_API_KEY` in `.env` | `.env.example:1`, `.gitignore:1` | true |
| 32-35 | `PUT /api/config` rewrites `config.yaml`; tsbuildinfo tracked | `routes/config.py:21,37`; `config_service.py:134`; `git ls-files` | true |
| 39 | ~289 tests | 284 `def test_` (parametrize adds more). Not run: no deps installed. | plausible |
| 42-43 | mypy not clean, stubs for `feedparser` / `duckduckgo_search` | Not run. `web_search.py:21` imports `duckduckgo_search`, but `pyproject.toml` declares `ddgs`. | not verified |
| 45-46 | `docker compose up --build`, port 18000 | `docker-compose.yml` | true |

No secrets. No personal paths. No machine-specific facts in the file.
The Cursor artifact links live only in the PR body, not in AGENTS.md.

## Findings

### medium-1: dev command binds 0.0.0.0, against the project's own guard

- AGENTS.md:13 tells agents to run `uvicorn ... --host 0.0.0.0 --port 8000`.
- `src/boardroom/cli/app.py:61-85` (`boardroom serve`) refuses non-localhost binds without `--allow-insecure-host`. Reason in code: "Non-localhost binding is unauthenticated."
- The API has no auth. `/api/config/keys` stores API keys. `PUT /api/config` writes `config.yaml`.
- A local agent that copies this line exposes the key store on the LAN.
- Fix: use `127.0.0.1`, or mark 0.0.0.0 as cloud-sandbox-only with the risk stated.

### medium-2: doc skips the project's own run command

- `boardroom serve` (`src/boardroom/cli/app.py:61`) exists and is the safe launcher.
- AGENTS.md:13-15 does not name it. The CLI row lists only `briefing` / `agents` / `meet`.
- Fix: name `boardroom serve` as the default run, and keep raw `uvicorn --reload` for hot reload.

### medium-3 (owner decision, do not block on it): "Cursor Cloud" framing

- AGENTS.md:3 heading is "Cursor Cloud specific instructions". The owner's agents now run Claude Code cloud sessions.
- The content is tool-neutral. Only the heading is Cursor-specific.
- Claude Code loads `CLAUDE.md`, not `AGENTS.md`, by default. The repo has no `CLAUDE.md`.
- Owner options: (a) rename heading to tool-neutral "Dev environment"; (b) add `CLAUDE.md` with one line `@AGENTS.md`; (c) keep as is.

### low-1: default branch mismatch (repo issue, outside this PR)

- Default branch `main` holds only LICENSE, with unrelated history. All work is on `master`.
- Agents and reviewers that diff against `origin/main` get no merge base (this review hit it).
- AGENTS.md:6-7 documents it. The real fix is a repo setting. Owner decision.

### low-2: mypy stub claim not verified

- AGENTS.md:43 names `duckduckgo_search`. The declared dependency is `ddgs` (`pyproject.toml`). The code imports `duckduckgo_search` (`web_search.py:21`), which ddgs does not provide.
- The doc claim may be right for the wrong reason. Web search can be silently disabled. Product bug, not a doc bug. Track it apart.

### low-3: paid usage note

- AGENTS.md:27-31: a real meeting calls OpenRouter. That is paid usage.
- Workspace rule 7 needs owner approval before paid usage. Add one line: "Do not run a real meeting without owner approval."

### low-4: wording

- AGENTS.md:13 "Serves both `/api/*`, `/ws/meeting`, and ..." names three items. Drop "both".

## Workspace-rule fit

- Hosting: doc covers only local run and local Docker. No deploy target. No conflict with Cloudflare-only hosting.
- No paid service is enabled by the doc. See low-3 for OpenRouter usage.
- Layout: one file at repo root. Fits.

## Not checked

- `pytest`, `black`, `mypy`, `npm run build`: not run. Dependencies are not installed, and the brief forbids install.
- Runtime behavior of `--reload` with editable install.
