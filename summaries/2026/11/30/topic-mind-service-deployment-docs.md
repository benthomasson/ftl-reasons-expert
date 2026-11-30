---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Observed docs have no env var mentions; check README or deployment manifests for production guidance.

## What the statement is telling you

The statement is a triage note: *someone previously looked for environment-variable documentation in this repo and found none in the README.* The suggested next step is to check the README more carefully **or** look at deployment manifests — but the evidence here shows both of those paths are cold. The real answer is that env vars exist in the source code and are **undocumented**, not absent.

## Evidence for "no env var mentions"

The grep over `README.md` for `env|environment|API_KEY|DATABASE_URL|PORT|HOST|SECRET|TOKEN|PRODUCTION` returned **zero matches** across the 199-line file (`grep_readme_env_mentions.total_count = 0`). The README is otherwise very thorough — it documents:

- Install paths (`pip`, `uv tool install`, `uvx`) 
- ~40 CLI commands with worked examples
- A commands reference table
- Test invocation and test coverage claims
- A Doyle (1979) citation

…but **not a single environment variable**. This is not a case of the grep being too narrow — the pattern is broad and README has heavy prose, so an env-var section would have matched.

## Evidence that env vars absolutely *do* exist

`grep_python_env_usage` found **47 references** in `reasons/` and `tests/`. Grouping by module:

| File | Lines | Env vars |
|---|---|---|
| `reasons/hf.py` | 18, 45 | `HF_TOKEN`, `REASONS_HF_ORG` (with `DEFAULT_HF_ORG` fallback) |
| `reasons/llm.py` | 164, 219, 225, 300 | `LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_REGION` (default `"us-east5"`), and `CLAUDECODE` filtered *out* of a subprocess env |
| `reasons/mcp_server.py` | 32–33 | `REASONS_DB` (overrides default DB path) |
| `reasons/mind_service.py` | 15–17 | `MIND_SERVICE_URL`, `MIND_AGENT_ID`, `MIND_API_KEY` |
| `reasons/cli.py` | 156, 178, 200, 231, 286, 323, 1306, 1320 | `REASONS_PG_CONNINFO` (checked at every Postgres-backed CLI operation) |
| `reasons/cli.py` | 1309–1310 | `REASONS_DOMAIN_ID`, `REASONS_PROJECT_ID` |
| `tests/conftest.py` | 13, 25 | `DATABASE_URL` (gate for PG-backed tests) |

So the doc gap is real and consequential: **`REASONS_PG_CONNINFO` is what turns on Postgres-backed storage**, but neither the README nor any manifest explains when to set it.

## Evidence for "deployment manifests"

`.github/workflows/` contains exactly **one** file: `tests.yml`. The broad grep for `deploy|production|docker|kubernetes|helm|compose|environment variable|env var` across the repo returned **zero matches**. Combined with `pyproject.toml` declaring `dependencies = []` (base install has no runtime deps) and only optional extras (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`), you can see the design intent: **env vars are gated behind optional extras**, and the extras are listed in `pyproject.toml` (lines ~14–22), not in any deploy doc.

That maps cleanly:
- `pg` extra → `REASONS_PG_CONNINFO`
- `vertex` / `llm` / `langfuse` extras → `GOOGLE_CLOUD_PROJECT`, `LANGFUSE_PUBLIC_KEY`
- HF integration → `HF_TOKEN`, `REASONS_HF_ORG`
- `mcp` extra → `REASONS_DB`

## Where the guidance actually lives

Not in docs, not in manifests — in the **source code itself**, specifically in the handful of files listed above. If you're deploying, read those five files rather than looking for docs that don't exist.

## What is missing / not observable here

- **Workflow content**: we know `tests.yml` exists by name only; it may or may not set env vars, but the grep for `environment`/`production` across the repo returned zero, so even if it sets test envs it's not production guidance.
- **README truncation**: 198 of 199 lines returned; one line unread. Since the grep over the whole README returned zero env matches, this doesn't change the conclusion.
- **`mind_service.py`, `hf.py`, `llm.py` full contents**: only grep snippets are visible — the *meaning* of each env var (required vs optional, default behavior) would need those files read.
- **No `.env.example`, `Dockerfile`, `docker-compose.yml`, or Helm chart** — the observations don't show them, and no grep matched deployment keywords, so they're almost certainly absent.
- **`CLAUDECODE` semantics**: `llm.py:300` *removes* it from a spawned env, which suggests it's used as a recursion guard when invoking Claude CLI — undocumented behavior that matters if you run this inside Claude Code.

## Topics to Explore

- [file] `reasons/cli.py` — Lines 156/178/200/231/286/323/1306/1320 gate every Postgres-backed CLI path on `REASONS_PG_CONNINFO`; worth reading to know exactly which commands need a DB conninfo.
- [file] `reasons/mcp_server.py` — Lines 32–33 are the only place `REASONS_DB` is read; explains how the MCP server points at a non-default DB.
- [file] `reasons/hf.py` — Lines 18 and 45 define `HF_TOKEN` and `REASONS_HF_ORG`; confirms the optional HF push feature and its fallback org.
- [file] `reasons/llm.py` — Lines 164, 219, 225, 300 define Langfuse/Vertex wiring and the `CLAUDECODE` recursion guard for subprocess invocations.
- [file] `reasons/mind_service.py` — Lines 15–17 define the `MIND_SERVICE_URL` / `MIND_AGENT_ID` / `MIND_API_KEY` trio for the external mind service integration.
- [repo] `.github/workflows/tests.yml` — The sole CI workflow; confirms what test extras are actually exercised (`test` vs `test-pg`) and whether any env vars are used in CI.

## Beliefs

- `readme-lacks-env-var-documentation` — README.md (199 lines) has zero matches for `env|environment|API_KEY|DATABASE_URL|PORT|HOST|SECRET|TOKEN|PRODUCTION`, while the codebase references 47 env-var sites.
- `only-ci-workflow-is-tests-yml` — `.github/workflows/` contains exactly one file, `tests.yml`; no deploy/production/docker/helm manifests exist in the repo.
- `pg-extra-requires-reasons-pg-conninfo` — Every Postgres-backed CLI operation in `reasons/cli.py` (lines 156, 178, 200, 231, 286, 323, 1306, 1320) checks `REASONS_PG_CONNINFO`, which is only meaningful with the optional `pg` extra.
- `base-install-has-no-runtime-dependencies` — `pyproject.toml` sets `dependencies = []`; all env-var-gated integrations (pg, vertex, langfuse, hf, mcp) are opt-in extras.
- `reasons-db-overrides-mcp-database-path` — `reasons/mcp_server.py:32-33` returns `os.environ["REASONS_DB"]` when set, otherwise falls through to the default DB path.
- `claudecode-env-is-stripped-for-subprocess` — `reasons/llm.py:300` removes `CLAUDECODE` from the env dict passed to subprocesses, acting as a recursion guard for nested Claude CLI invocations.
