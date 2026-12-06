---
reviewed_head_sha: 785a6c4e4b10511b20ec44a35b46da83246e130d
---

# PR #1 review: tech_lead + project_manager, round 3

- PR: johnyuencm/LLMBoardOfDirectors #1. The PR changes only `AGENTS.md`.
- Pinned head: `785a6c4e4b10511b20ec44a35b46da83246e130d`.
- Diff read: `git diff dae36f7f..785a6c4e -- AGENTS.md`.
- Inputs: round 1 (FAIL), round 2 (PASS), `2026-12-06-pr1-user_advocate.md` (FAIL).
- Method: read the new `AGENTS.md`. Check each claim against code, `pyproject.toml`,
  `frontend/package-lock.json`, `docker-compose.yml` and `.env.example`.
  Run `pytest -q tests/test_knowledge/test_pipeline.py` with the existing `.venv`.

## Verdict

**PASS.** All user_advocate findings are closed or justified. No high or medium
finding is open. One low finding is open (low-1).

## User advocate findings

```
finding     status     evidence
high-1   -> closed  -> AGENTS.md:9-24 ordered steps, clone to running app
medium-1 -> closed  -> AGENTS.md:52-64 names Tavily; refresh claim corrected (below)
low-1    -> closed  -> AGENTS.md:95,101-102 `docker compose down`, restart policy
low-2    -> closed  -> AGENTS.md:99-100 warns about `.env.example` port
low-3    -> closed  -> AGENTS.md:88-91 Docker optional, 104 keys in container
low-4    -> closed  -> one venv form, `--prefix frontend` everywhere, top-level
                       "Tests, lint and types", STE drift removed
```

### Tavily path (medium-1) checked in code

- `src/boardroom/tools/web_search.py:71-72` calls Tavily only when
  `provider == "tavily"`. Default is `ddgs` (`src/boardroom/models.py:217`).
- Meetings use this tool: `api/services/meeting_service.py:178`, `cli/meet.py:110`.
  So `AGENTS.md:61-64` is correct.
- `POST /api/knowledge/refresh` (`api/routes/knowledge.py:45-65`) uses
  `knowledge/connectors/web_search.py:21-29`. That connector imports
  `duckduckgo_search.DDGS` directly. It never reads `web_search.provider`.
  So the refresh does not call Tavily. The implementer is correct. The
  user_advocate claim was wrong. The doc does not need a refresh rule for money.

## Install order

| Doc claim | Source | Result |
| --- | --- | --- |
| Python 3.10 or later (`AGENTS.md:11`) | `pyproject.toml:10` `requires-python = ">=3.10"` | Match |
| `dev` extra adds pytest, black, mypy (`:15`) | `pyproject.toml:33-38` (also `pytest-cov`) | Match |
| `npm --prefix frontend ci` (`:17`) | `frontend/package-lock.json` exists | Match. `ci` needs the lockfile. |
| Node.js 18 or later (`:11`) | Highest lockfile engine: `^18.0.0 \|\| >=20.0.0` (vite 5.4.21) | Match |
| Build before serve (`:18-20`) | Backend serves `frontend/dist` | Match |

The orchestrator ran steps 1-3 and 6 in this worktree: exit 0, `pytest` ran.

## Test claims

- `AGENTS.md:78-79`: "They need no API key and no network." True for the two
  failing tests. They use `_FakeConnector` (`tests/test_knowledge/test_pipeline.py:10-19`).
  `knowledge/pipeline.py:35-47` has no HTTP call. The run took 0.09 s.
- Likely cause (not verified): `knowledge/recency.py:15-22` scores age against
  `datetime.now()`. The fixed test timestamp `2026-01-01` (`test_pipeline.py:28`)
  gets older each day. So the failure is date-based, not network-based.
- `AGENTS.md:78` says "about 289 tests". It does not say "all pass". So the doc
  makes no false claim.

## Findings

### low-1: Step 6 gives no expected result. Two known failures are not named.

- Evidence: `AGENTS.md:19` "Run the tests: `pytest`". `AGENTS.md:78` gives the count only.
- Fact: a clean install gives `2 failed, 287 passed`. Both failures are in
  `tests/test_knowledge/test_pipeline.py`. Issue #3 tracks them (open).
- Impact: a cold agent sees red after setup. It can think that the setup failed,
  or it can spend time on a pre-existing bug.
- Recommendation: yes, the doc should name issue #3 and the two test names, next
  to the black and mypy notes (`AGENTS.md:80-84`), which already list known drift.
  Remove the note when issue #3 closes. This is low because the doc makes no
  false claim, and it does not block merge.

## Safety checks

- Non-local bind: none. `AGENTS.md:20,31` use the `127.0.0.1` default.
  `AGENTS.md:42-46` keeps the localhost rule. Docker keeps the `127.0.0.1:` prefix (`:93,97-100`).
- Paid calls: every OpenRouter trigger has the approval rule (`:57-60`), including
  `agents key set --validate` (`cli/agents.py:236-276`). Tavily has the rule (`:61-64`).
  No setup step makes a paid call.
- ASD-STE100: short sentences, active voice, imperative steps, one term for "venv".
  No issue.

## Not checked

- Did not run npm, the frontend build, the server or Docker (brief forbids it).
- Did not confirm the date-based cause of issue #3 by a frozen clock.
