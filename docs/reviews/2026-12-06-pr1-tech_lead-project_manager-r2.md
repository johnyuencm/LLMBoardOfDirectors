---
reviewed_head_sha: dae36f7f8dd252671069d6f43a61700be40817f4
---

# Review round 2: PR #1 "AGENTS.md dev environment doc"

Seat: tech_lead + project_manager (2-seat panel, docs-only PR).
Head: `dae36f7f`. Base: `master`. Fix diff: `git diff 2d3d107..dae36f7f -- AGENTS.md`.
Round 1: `docs/reviews/2026-12-06-pr1-tech_lead-project_manager.md` (FAIL).

## Verdict

**PASS.** All round-1 medium findings are closed. Each new claim agrees with the code.
No command in AGENTS.md binds a non-local host. Each paid path has an approval rule.
Three low findings remain. None blocks the merge.

## Round-1 findings: status

| Round 1 | Fix in AGENTS.md | Evidence | Status |
| --- | --- | --- | --- |
| medium-1: 0.0.0.0 bind | :13 `boardroom serve`; :14 `--host 127.0.0.1`; :26-30 localhost caveat | `cli/app.py:61-85` | closed |
| medium-2: no safe launcher | :13 names `boardroom serve` as the default | `cli/app.py:61` | closed |
| medium-3: Cursor heading (owner option a) | :3 "Dev environment" | n/a | closed |
| low-1: `main` vs `master` | :6-7 (unchanged) | repo setting | open, owner (outside PR) |
| low-2: `duckduckgo_search` stub | :55 (unchanged) | product bug | open, track apart |
| low-3: paid usage | :40-43 approval rule | see below | closed |
| low-4: "both" | :13 | n/a | closed |

## Claim check (against dae36f7)

| AGENTS.md | Claim | Evidence | Result |
| --- | --- | --- | --- |
| :13 | `boardroom serve` defaults host `127.0.0.1`, port `8000` | `cli/app.py:62-69` | true |
| :13, :28 | only `127.0.0.1` / `localhost` without override | `cli/app.py:81-85` | true |
| :14 | `boardroom serve` does not reload | `cli/app.py:87` `reload=False` | true |
| :14 | hot-reload command binds `127.0.0.1` | AGENTS.md:14 | true |
| :27 | API stores keys at `/api/config/keys` | `api/routes/config.py:75` | true |
| :36 | `agents select --validate` calls OpenRouter | `cli/agents.py:76-79,183-185` | true |
| :38-39 | `boardroom` loads `.env`; raw `uvicorn` does not | `cli/app.py:47-51` (callback `load_dotenv()`); no other `load_dotenv` under `src/` | true |
| :41 | key check is a real (paid) call | `llm/backend.py:135-147` (`chat.completions.create`, `max_tokens=1`) | true |
| :41-42 | `--validate`, `agents key check`, UI key check and key save | `cli/agents.py:229-239,286-330`; `frontend/src/api.ts:59-76` (`validate_after_store: true`); `App.tsx:134,141` | true, complete |
| :43 | tests use a fake LLM | `tests/test_cli/test_meet_integration.py` and 4 more files match `fake` | true (not run) |
| :57 | `BOARDROOM_HOST_PORT=127.0.0.1:18000` binds Docker to localhost | `docker compose config` output: `host_ip: 127.0.0.1`, `published: "18000"` | true (verified) |
| :58-59 | without prefix, Compose publishes on all interfaces | `docker-compose.yml:16` `"${BOARDROOM_HOST_PORT:-18000}:8000"` | true |

Bind sweep: AGENTS.md has no `0.0.0.0` in a command. `0.0.0.0` appears only at :29 as a forbidden example.
The `Dockerfile` CMD binds `0.0.0.0` inside the container. That is correct: the host side is `127.0.0.1` per :57.

## Findings

### low-5: Tavily is a second paid path, not named

- `tools/web_search.py:71-116` calls Tavily when `web_search.provider: tavily` and `TAVILY_API_KEY` is set.
- `docker-compose.yml:20` passes `TAVILY_API_KEY`. Default provider is not Tavily (`config.yaml:43-44`).
- AGENTS.md:40-43 names only OpenRouter. Risk is low: Tavily needs an opt-in config change and a key.
- Suggestion: one clause, "or Tavily web search", in AGENTS.md:40.

### low-6: STE wording in untouched lines

- AGENTS.md:44-47, :52-55 keep semicolons, "don't", and long sentences.
- AGENTS.md:7 uses a semicolon. The new text (:26-43, :57-59) fits ASD-STE100.
- Not a blocker. Fix in a later doc pass.

### low-7: `--validate` scope is implicit

- AGENTS.md:41 `--validate` covers two commands: `agents select --validate` and `agents key set --validate` (`cli/agents.py:236-239`).
- The text is correct, because it names the flag, not one command. A reader can miss `key set`.

## Not checked

- `pytest`, `black`, `mypy`, `npm run build`: not run. Dependencies are not installed, and the brief forbids install.
- No server started. No OpenRouter call made.
