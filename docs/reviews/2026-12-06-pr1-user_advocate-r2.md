---
reviewed_head_sha: 785a6c4e4b10511b20ec44a35b46da83246e130d
---

# PR #1 review: user advocate, round 2

- PR: johnyuencm/LLMBoardOfDirectors #1. The PR changes only `AGENTS.md`.
- Pinned head: `785a6c4e4b10511b20ec44a35b46da83246e130d`. Later commits add only review files.
- Inputs: round 1 `2026-12-06-pr1-user_advocate.md` (FAIL), phase 1 round 3
  `2026-12-06-pr1-tech_lead-project_manager-r3.md` (PASS, one low open).
- Method: read `AGENTS.md` at the pinned head (`git show 785a6c4:AGENTS.md`).
  Check claims against `docker-compose.yml`, `.env.example` and the CLI.
- Live checks (read-only, existing `.venv`): `boardroom --help`, `boardroom serve --help`,
  `pytest --collect-only -q` (289 collected).
- Orchestrator evidence used: steps 1-3 exit 0 on Python 3.13.18. `pytest -q` gives
  `2 failed, 287 passed` (pre-existing on `master`, issue #3).
- Not run by me: npm steps, frontend build, `boardroom serve`, Docker, full `pytest`.

## Verdict

**FAIL.** One medium finding stays open: the walk from clone to tests ends red at
step 6, and the doc does not tell the agent that this red is expected. All round 1
findings are closed. The fix is small (one note). No high finding.

## Cold-start walk (by `AGENTS.md` only)

```
clone, checkout master ... :6-7   OK. Doc says base work on master.
  |
  v
1-3 venv + pip -e .[dev] . :13-16 OK. Exit 0 (orchestrator). Doc names dev extra.
  |
  v
4-5 npm ci + build ....... :17-18 OK. Step 5 names the output, frontend/dist.
  |
  v
6 pytest ................. :19    RED: 2 failed, 287 passed. No expected result.  <- medium-1
  |                               :78 gives only "about 289 tests".
  v
7 boardroom serve ........ :20    OK. Safe default 127.0.0.1:8000. URL = success signal.
                                  Paid and localhost rules come later (:42, :52). <- low-1
```

## Round 1 findings: status

| Round 1 finding | Status | Evidence at pinned head |
| --- | --- | --- |
| high-1 no install steps, no order | Closed | `AGENTS.md:9-24` ordered steps 1-7, from venv to running app. |
| medium-1 Tavily paid path not named | Closed | `AGENTS.md:61-64`. My round 1 claim that knowledge refresh calls Tavily was wrong (phase 1 r3 checked `knowledge/connectors/web_search.py`). |
| low-1 no Docker stop command | Closed | `AGENTS.md:95`, `:101-102` give `docker compose down` and the restart policy. |
| low-2 `.env.example` port has no prefix | Closed | `AGENTS.md:99-100`. `.env.example:3` still shows `18000`, but the doc warns. |
| low-3 Docker not marked optional | Closed | `AGENTS.md:88-91` heading "Docker (optional)", "only when Docker is already installed". |
| low-4 consistency gaps | Closed | One venv form (step 2), `--prefix frontend` everywhere, top-level "Tests, lint and types". |

## Findings

### medium-1: Step 6 ends red, and the doc does not say that this is expected.

- Evidence: `AGENTS.md:19` "Run the tests: `pytest`". `AGENTS.md:78` gives only
  "about 289 tests". The doc names known drift for `black` (`:80-81`) and `mypy`
  (`:82-84`), but not for `pytest`.
- Live fact: a clean install gives `2 failed, 287 passed`. Both failures are in
  `tests/test_knowledge/test_pipeline.py`. Issue #3 tracks them.
- Impact on the cold agent: step 6 is the closure point of the main flow. The agent
  sees red after it followed every step. It cannot tell "setup failed" from "known
  bug". It will likely stop or debug a pre-existing bug. The owner pays for that time.
- Why medium, not low (phase 1 r3 low-1): this is the one step where the doc's
  result and the live result disagree. It is the job the doc exists for. The black
  and mypy notes show the doc already uses this pattern, so the gap is an
  inconsistency, not a new need.
- Why not high: the agent can still run the app (step 7). No data loss. No money.

### low-1: Step 7 opens the UI before the doc states the paid-call rule.

- Evidence: `AGENTS.md:20` tells the agent to open the UI. The UI chat "start" and
  the UI key check call OpenRouter (`AGENTS.md:57-60`). That rule is at `:52-72`,
  after the steps. The localhost rule is at `:42-46`, also after the steps.
- Mitigation: the step 7 default bind is `127.0.0.1` (`boardroom serve --help`:
  "localhost-only by default", `--host` default `127.0.0.1`). `AGENTS.md:30` says
  "Localhost only". With no key, a meeting start fails (`:65-68`). So the risk
  needs a key in `.env` plus a click.
- Impact: a cold agent that reads in order reaches a paid button before it reads
  the paid rule. Low, because a key must already exist.

## What works well

- The steps are numbered, short and imperative. Each names one command.
- Step 3 says what the `dev` extra adds. Step 5 says where the build output goes.
  Step 7 gives the URL to open.
- The doc says to rerun step 2 in each new shell (`:22-24`). This prevents a common
  silent failure.
- Docker is optional, safe by default in the doc, and reversible (`:88-104`).
- The paid section names every OpenRouter trigger and the Tavily switch, and says
  what works with no key (`:52-72`).
- The CLI matches the doc: `boardroom serve --help` shows `--host` default
  `127.0.0.1`, port `8000`, and `--allow-insecure-host` (named at `:46`).

## Shneiderman rules (doc surface)

| Rule | Note |
| --- | --- |
| Consistency | Good. One venv form, one `--prefix` form. Known drift noted for black and mypy, not for pytest (medium-1). |
| Shortcuts for frequent users | Good. Services table gives one-line commands. |
| Informative feedback | Partly. Steps 3, 5, 7 state an output. Step 6 does not (medium-1). |
| Closure | Weak at step 6. The flow ends on unexplained red (medium-1). |
| Error prevention / simple handling | Good. Localhost default, Docker prefix, paid rules. Order gap (low-1). |
| Easy reversal | Good. `git checkout config.yaml`, `git checkout frontend/tsconfig.app.tsbuildinfo`, `docker compose down`. |
| Internal locus of control | Good. The doc says when to ask the owner. |
| Short-term memory load | Good. Setup is in one ordered list. No need to open `README.md`. |
| Clarity / hierarchy | Good. Top-level sections: Dev environment, Tests, Docker. |
| Accessibility | Plain Markdown. No color-only data. No issue. |

## App UI mechanics

Not applicable. The PR changes only `AGENTS.md`. No app screen changes, so no
`stress-walk.mjs` table is due.

## Not checked

- Did not run npm, the frontend build, `boardroom serve`, Docker or the full `pytest`
  (brief forbids it). The test result comes from the orchestrator run.
- Did not read issue #3 (GitHub GraphQL is blocked here). Its status comes from
  phase 1 r3.
