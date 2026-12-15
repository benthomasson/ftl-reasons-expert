---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Determine whether GitHub tokens or OAuth scopes are configured outside the scanned files, e.g. env vars, config files, or docs.

# Are GitHub Tokens or OAuth Scopes Configured Outside the Scanned Files?

## Verdict

**No GitHub token or OAuth scope configuration was found in any inspected file — but this is "not found", not "proven absent".** Two of the observation sets are internally inconsistent with the file contents they claim to cover, so the empty search results cannot be treated as reliable negative evidence.

## What was actually inspected

| Surface | Observation | Finding |
|---|---|---|
| `pyproject.toml` (lines 1–34 of 35) | `[project]`, `[project.optional-dependencies]`, `[project.scripts]`, `[tool.setuptools]`, `[tool.pytest.ini_options]` | No GitHub auth dependency, no `[tool.*]` auth section, no `GITHUB_TOKEN` / `OAUTH_*` / `scope` keys. Extras are LLM providers (`langchain-anthropic`, `langchain-google-vertexai`, `langfuse`, `openai`, `mcp`) plus `psycopg` — none of these is a GitHub client. |
| `README.md` (lines 1–243 of 244) | "Semantic search" section documents exactly two env vars: `export REASONS_EMBED_URL=...` and `export REASONS_EMBED_MODEL=...` | The only documented environment configuration is the embedding endpoint/model. No `GITHUB_TOKEN`, `GH_TOKEN`, `OAUTH_*`, or scope list. The substring "token" occurs only in **"Token-budgeted summary"** / **`--budget`** prose and the `reasons compact` docs. |
| `CLAUDE.md` (lines 1–98 of 99) | Developer notes: concepts, project structure, `uv run reasons ...` commands, design decisions | No env vars, no auth, no tokens. All command examples are local CLI invocations. |
| `.github/workflows/` | Directory listing only: one entry, `.github/workflows/tests.yml` | **Contents never read.** This is the only file where GitHub-token-adjacent config could plausibly live (a `permissions:` block or `${{ secrets.GITHUB_TOKEN }}`). |
| Repo-wide / Python / docs search (4 patterns) | `total_count: 0` for all four | Unreliable — see below. |

## Why the search evidence is weak

1. **The docs search contradicts `README.md`.** `search_docs_for_github_oauth_env_config` uses `(?i)(github|oauth|token|scope|scopes|env|environment)` and returned `0`, yet the README content included in the same observation payload contains "Token-budgeted" (twice) and "token-budgeted". A case-insensitive substring search for `token` must hit those. Either the search used word-boundary matching, was scoped to a file glob the README didn't satisfy, or silently failed.

2. **The Python search is almost certainly a false negative.** `search_python_for_env_and_token_usage` returned `0` matches for `os\.environ|getenv|load_dotenv|...`, but the README instructs users to `export REASONS_EMBED_URL` and `export REASONS_EMBED_MODEL` before running `reasons embed`. Something in `reasons/cli.py` (or the embedding call path under `reasons/`) must read those variables. A zero-hit result there suggests the scan did not reach the `reasons/` package at all.

3. **The workflow search is unverifiable.** `search_workflows_for_github_token_oauth_scope` returned `0` for `(?i)(github|token|secret|oauth|scope|scopes)`, but the same result block only *lists* `tests.yml` — there is no raw content to cross-check against, and the tool that returned 0 here is the same tool that returned 0 for a phrase that demonstrably exists in the README.

4. **Minor data-quality signal:** `inspect_pyproject_config` reports `total_lines: 35` but `lines_returned: 34` with `start_line: 1`, and the returned content begins at `requires = [...]` — the `[build-system]` header is missing. So the inspection layer itself is dropping lines, reinforcing that "absent from output" ≠ "absent from repo."

## What "configured outside scanned files" would look like here

- **Env vars** — a `GITHUB_TOKEN` / `GH_TOKEN` / `OAUTH_CLIENT_SECRET` read via `os.environ` or `getenv`, or a `.env` / `.env.example` file. None observed; only the embedding vars are documented.
- **Config files** — a `[tool.*]` table in `pyproject.toml`, a `setup.cfg`, `reasons.toml`, `tox.ini`, `docker-compose.yml`, or `Makefile` carrying credentials. Only `pyproject.toml` was opened, and it carries none.
- **Docs** — an auth section in `README.md` or `CLAUDE.md`. Neither mentions GitHub auth.
- **Workflow permissions** — the GitHub Actions analogue of OAuth scopes is the `permissions:` block plus `secrets.GITHUB_TOKEN`. That is exactly the thing that would live in `.github/workflows/tests.yml`, and that file's body was never returned.

## What's missing to answer definitively

- The **body** of `.github/workflows/tests.yml` (look for `permissions:`, `${{ secrets.* }}`, `github.token`).
- The **Python sources**: `reasons/cli.py`, `reasons/api.py`, `reasons/mcp_server.py` — the MCP and `langchain-*` extras suggest provider credentials, and `cli.py` must read `REASONS_EMBED_*`.
- Untracked/unscanned config: `.env`, `.env.example`, `Makefile`, `Dockerfile`, `docker-compose.yml`, `.pre-commit-config.yaml`, `.gitignore`, `SECURITY.md`, `CONTRIBUTING.md`, `scripts/`.
- Whether the repo uses **PyPI trusted publishing** (OIDC) rather than a stored token — that would appear in the publish workflow, not in the files inspected.

**Bottom line:** the configuration surface that was read (`pyproject.toml`, `README.md`, `CLAUDE.md`) contains no GitHub token or OAuth scope configuration, and the only documented env vars are `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL`. The single unread file that matters for this question is `.github/workflows/tests.yml`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only GitHub workflow; check for `permissions:`, `${{ secrets.GITHUB_TOKEN }}`, and any publish/OIDC block. This is the one file that could flip the answer.
- [function] `reasons/cli.py:main` — Must read `REASONS_EMBED_URL` / `REASONS_EMBED_MODEL`; verify whether it also reads any token-like env var and why the Python search reported zero `os.environ` hits.
- [file] `pyproject.toml` — Confirm there is no `[tool.*]` auth/publish section and check whether `[project.scripts]` entry points (`reasons`, `reasons-mcp`) imply credential-bearing runtimes.
- [general] `dotenv-and-env-files` — Establish whether `.env`, `.env.example`, `Makefile`, `Dockerfile`, or `docker-compose.yml` exist outside the scanned set; `.gitignore` would hint at them.
- [general] `workflow-token-permissions` — Understand that GitHub Actions' automatic `GITHUB_TOKEN` is granted by the workflow's `permissions:` block, which is the repository-local equivalent of OAuth scopes and can be configured without any env-var declaration.

## Beliefs

- `no-github-token-config-in-pyproject` — `pyproject.toml` declares no GitHub auth dependency, no `[tool.*]` credential section, and no token/scope keys; its extras are LLM providers, `psycopg`, and `mcp` only.
- `readme-documents-only-embed-env-vars` — The only environment variables documented anywhere are `REASONS_EMBED_URL` and `REASONS_EMBED_MODEL` in the README "Semantic search" section.
- `docs-search-contradicts-readme` — `search_docs_for_github_oauth_env_config` returned `total_count: 0` despite the inspected `README.md` containing the substring "token" in "Token-budgeted", so the zero result is a false negative.
- `python-env-search-misses-cli` — `search_python_for_env_and_token_usage` returned `total_count: 0` for `os.environ|getenv`, although `reasons embed` must read `REASONS_EMBED_URL`, implying `reasons/cli.py` was not covered.
- `workflow-body-uninspected` — Only the path `.github/workflows/tests.yml` was listed; its content, including any `permissions:` or `secrets.GITHUB_TOKEN` usage, was never returned.
