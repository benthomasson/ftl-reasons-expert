---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Determine whether this project pins any external CLI tools at all, or only Python package dependencies.

# Does this project pin external CLI tools?

**Short answer: no.** Every dependency the project declares is a Python package on PyPI — and even those are floor-constrained (`>=`) rather than pinned to exact versions. Nothing observed installs, versions, or programmatically invokes an external CLI tool. In fact, the relationship runs the other way: the project *produces* CLI tools (`reasons`, `reasons-mcp`) rather than consuming them.

*(Line numbers below are 1-based; quotes are given so any off-by-one from the tooling's 0-based indexing is harmless.)*

## The dependency surface is 100% Python

`pyproject.toml` is the only manifest observed, and everything in it is a PyPI package:

- **Line 2** — `requires = ["setuptools>=68.0"]`: build-time, PyPI, floor constraint.
- **Line 12** — `dependencies = []`: **zero runtime dependencies**. The core package runs on the standard library alone (Python ≥ 3.10, line 11).
- **Lines 15–24** — ten optional extras (`test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`): all PyPI packages (`psycopg`, `sentence-transformers`, `scikit-learn`, `mcp`, `langchain-*`, `langfuse`, `openai`, `pytest`, `pytest-cov`, `pyyaml`). Constraints are `>=` floors — the `test` extra (line 15) has no version constraints at all.
- **Lines 26–28** — `[project.scripts]` maps `reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main`. These are the project's *own* console scripts, not external tools.

So strictly speaking, the project doesn't *pin* anything, Python or otherwise — it declares lower bounds. No lockfile (`uv.lock`, `requirements.txt`, constraints) appears in the observations, and no root directory listing was gathered to confirm one way or the other.

## Nothing in the code shells out

Three greps all returned zero matches:

| Check | Pattern | Matches |
|---|---|---|
| Programmatic CLI invocation | `subprocess\|shutil.which\|Popen\|os.system\|check_output` | 0 |
| System package installs | `apt-get\|apt install\|brew install\|pipx\|npm install\|asdf\|mise\|choco\|winget\|curl -fsSL` | 0 |
| External tool names in docs | `sqlite3\|psql\|postgres\|ffmpeg\|pandoc\|ripgrep\|git-lfs\|huggingface-cli\|ollama\|jq` | 0 |

If nothing invokes a binary, there's nothing to pin. Storage is SQLite accessed from Python (README: "SQLite only"), not the `sqlite3` CLI; the `pg` extra (line 16) is the `psycopg` *driver*, not the `psql` client.

One caveat on those greps: the patterns are narrow. They don't include `uv`, `uvx`, `git`, or `llama.cpp` — all of which the README *does* mention. Zero matches means "no invocations of the searched kind," not "no external tools referenced."

## External tools referenced but never pinned

- **uv / uvx** — README's Install section offers `uv tool install ftl-reasons` and `uvx ftl-reasons`; CLAUDE.md's Commands section runs everything through `uv run`. But CONTRIBUTING.md (lines 9–15) gives a plain `python -m venv` + `pip install -e ".[test]"` alternative, so even `uv` is optional — and never versioned anywhere.
- **llama.cpp (or any OpenAI-compatible embeddings server)** — README's "Semantic search" section expects a user-started local server, reached over HTTP (`POST {url}/v1/embeddings`) via `REASONS_EMBED_URL` / `REASONS_EMBED_MODEL`, and explicitly says "No extra dependency is needed." It's a service boundary, deliberately not a tool pin.
- **git** — implied by `reasons check-stale --git` (README Commands table: "takes it from the pinned commit"). See the caveat below.

## What the observations don't cover

1. **`.github/workflows/tests.yml` was listed but never read.** CI is the likeliest place a repo pins tooling — `setup-uv@vX`, `setup-python@vY`, `apt-get install`, pinned action SHAs. The system-install grep returned 0, but we can't confirm it scoped the workflow file, and pinned *actions* wouldn't match those patterns anyway.
2. **The `--git` flag is an unexplained inconsistency.** README says `check-stale --git` reads file text "from the pinned commit," which requires git history access — yet the subprocess grep found zero invocations and no git library appears in any extra. Either the grep's scope excluded `reasons/check_stale.py` (per CLAUDE.md's structure listing), or git is reached some other way. This is the one place a real, unpinned external-tool dependency might exist.
3. **No root listing or container files.** Absence of a Dockerfile, devcontainer, or Makefile can't be confirmed from these observations.

## Bottom line

The project pins **no external CLI tools** and only *constrains* (doesn't lock) Python package dependencies. The external tools that appear in docs — uv, llama.cpp, git — are assumed-present or user-provided, never declared or version-constrained.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow and the likeliest hiding place for tool pins (pinned action versions, setup-uv/setup-python, apt installs); it was listed but never read.
- [file] `reasons/check_stale.py` — Implements `check-stale` and its `--git` flag; resolving it explains how git history is read despite the zero-match subprocess grep.
- [file] `reasons/storage.py` — Confirms persistence goes through Python's stdlib `sqlite3` module, so no external sqlite3 CLI or library is needed.
- [general] `lockfile-presence` — Whether `uv.lock`, `requirements.txt`, or constraints files exist at the repo root; determines whether even the `>=` floors are locked in practice.
- [general] `embeddings-endpoint-contract` — The OpenAI-compatible HTTP API (`POST {url}/v1/embeddings`) behind `reasons embed`/`similar`; the project's one external service boundary, deliberately unpinned.

## Beliefs

- `ftl-reasons-has-zero-runtime-dependencies` — pyproject.toml line 12 declares `dependencies = []`, so the installed package runs on the Python standard library alone (requires-python >= 3.10).
- `optional-extras-contain-only-pypi-packages` — All ten extras in pyproject.toml lines 15–24 are PyPI packages constrained only by `>=` floors (or not at all, for `test`); none names an external CLI tool.
- `project-pins-no-external-cli-tools` — No observed file installs, versions, or programmatically invokes an external CLI tool; greps for subprocess, system-install, and external-tool-name patterns all return zero matches.
- `semantic-search-depends-on-external-embeddings-endpoint` — `reasons embed`/`similar` require a user-run OpenAI-compatible embeddings server (e.g., llama.cpp) configured via `REASONS_EMBED_URL`/`REASONS_EMBED_MODEL`, which the project neither packages nor pins.
- `check-stale-git-flag-implies-unpinned-git-dependency` — README documents `reasons check-stale --git` as reading text from a pinned git commit, yet no observed dependency declaration or subprocess call provides git access.
