---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Formulate the exact search strings (`from reasons_lib`, `import reasons_lib`, `reasons_lib.api`) and note index lag / private-repo blind spot

# Formulating the Search Strings for `reasons_lib` and Their Blind Spots

## Why these three strings

The repository ships a **backwards-compat shim package** named `reasons_lib` alongside the canonical `reasons` package (`pyproject.toml:31`: `packages = ["reasons", "reasons_lib"]`). Any consumer of feature `reasons_lib` is therefore calling an alias package. The three strings below cover the three ways an import of that alias can appear in source:

| String | What it catches | Why it's needed |
|---|---|---|
| `from reasons_lib` | `from reasons_lib import X`, `from reasons_lib.api import X`, `from reasons_lib.cli import main` | Direct import statements (most common form) |
| `import reasons_lib` | `import reasons_lib`, `import reasons_lib.api`, `import reasons_lib as rl` | Alternate import form; catches top-level and submodule imports |
| `reasons_lib.api` | Qualified attribute access such as `reasons_lib.api.create_node(...)`, plus prose in docs (e.g. `CHANGELOG.md:136`) | Catches fully-qualified use and non-Python files where `.py` import syntax doesn't appear |

Recommendation: use the word-boundary form `\breasons_lib\b` rather than a bare substring to avoid matching things like `my_reasons_lib` or `reasons_libs`. For the attribute string, `\breasons_lib\.api\b` is more precise.

### What the internal grep actually returns

From `grep_all_reasons_lib_references`, the literal `reasons_lib` matches only **4 files** — and crucially, **none of them are imports**:

- `CHANGELOG.md:136` — `"...Python API layer (\`reasons_lib.api\`)..."` (historical naming, not a call site)
- `CLAUDE.md:24` — `"...importable as \`import reasons\` (also aliased as reasons_lib for backwards compat)"` (prose describing the alias)
- `CLAUDE.md:35` — `"reasons_lib/  # backwards-compat shim..."` (project-layout annotation)
- `pyproject.toml:31` — packaging declaration

So **in this repo, no module imports the shim.** Any real consumer must be external. Two subtle traps explain why naive greps mislead:

1. **The shim files themselves don't contain the string `reasons_lib`.** Each shim file lives *under* a `reasons_lib/` directory but its content is `from reasons import *` (e.g. `reasons_lib/__init__.py:2`, `reasons_lib/api.py:2`, `reasons_lib/cli.py:2`, etc.). A grep that matches file *paths* may surface them; a grep of file *content* will not.
2. **The `(from reasons|import reasons)` pattern is not a consumer signal.** It returns **283 matches**, dominated by the shim-internal `from reasons import *` line 2 in every `reasons_lib/*.py` file (see `reasons_lib/api.py:1-2`, `reasons_lib/ask.py:1-2`, …, 30+ files). Counting those matches would wildly overstate "reasons" usage. Use `from reasons_lib`/`import reasons_lib` instead — the direction matters.

## Index lag and the private-repo blind spot

Two caveats must be attached to any result from these strings.

### 1. Index lag (stale search backend)

The codebase itself contains **no** implementation or documentation of "index lag" — `grep_index_lag_term` returned **0 matches**. That confirms index lag is an *external* concern about the search backend you use, not something the repo tracks. Concretely:

- Code-search indexes (GitHub code search, Sourcegraph, grep.app, etc.) are updated asynchronously. A consumer that only *recently* migrated to `from reasons_lib import …` may not be indexed yet, so a search can under-report.
- Conversely, a consumer that migrated **away** from the shim can still appear in stale results.
- PyPI-side signals lag too: the dist name is `ftl-reasons` at version `0.59.0` (`pyproject.toml:2-3`), and dependents-lists on PyPI/Libraries.io update on their own schedule.
- Because `reasons_lib` is shipped as a **package in the wheel** (`pyproject.toml:31`), every installed copy exposes `import reasons_lib` — a downstream consumer pinning an old version likely has zero visibility to a fresh search.

### 2. Private-repo blind spot

GitHub public code search (and most third-party indexes) cannot see private repos or internal monorepos. Any private app that depends on `ftl-reasons` and imports `reasons_lib` is invisible to all three strings. This is a genuine coverage gap, not an absence of usage.

A note on disambiguation: the other matches surfaced for "private" — `reasons/api.py:2429` and `reasons/cli.py:3621` (`--private` "Create a private repo" for HF export) and `tests/test_import_hf.py:121` (`download_network("user/private-repo")`) — are **not** about code-search blindness; they concern Hugging Face repo visibility in the export/import feature. Don't conflate the two.

### Suggested mitigations

- Search all three strings **plus** PyPI dependents and Libraries.io for the `ftl-reasons` distribution.
- Ask downstream team(s) proactively — private repos are the only authoritative source.
- Treat a "0 results" finding from any single search tool as **"not observed in indexed public repos as of T"**, not "unused."

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Shows the wildcard re-export mechanism (`from reasons import *`) that every shim module uses.
- [file] `pyproject.toml` — Line 31 ships `reasons_lib` as a top-level package; use this to drive PyPI dependents search (`ftl-reasons`).
- [general] `pypi-dependents-search` — Where to look for external consumers that GitHub code search cannot reach.
- [file] `CHANGELOG.md` — Line 136 is the only `reasons_lib.api` documentation reference and shows naming drift worth validating against actual API docs.
- [general] `code-search-tool-caveats` — Document index-lag windows and private-repo exclusions for whichever search backend your team uses.

## Beliefs

- `reasons_lib-is-a-backwards-compat-shim` — The `reasons_lib/` package contains ~30 re-export files, each performing `from reasons.<module> import *` (e.g., `reasons_lib/api.py:2`, `reasons_lib/cli.py:2`).
- `reasons_lib-has-no-internal-import-consumers` — Content grep for `reasons_lib` returns only `CHANGELOG.md:136`, `CLAUDE.md:24`, `CLAUDE.md:35`, and `pyproject.toml:31` — no actual imports.
- `reasons_lib-api-only-appears-in-doc-drift` — The sole `reasons_lib.api` occurrence (`CHANGELOG.md:136`) is a historical note, not a code path.
- `pyproject-ships-reasons_lib-as-top-level-package` — `packages = ["reasons", "reasons_lib"]` (`pyproject.toml:31`) exposes `import reasons_lib` to every installed consumer.
- `from-reasons-pattern-counts-shim-stubs` — The `(from reasons|import reasons)` pattern yields 283 matches dominated by shim-internal `from reasons import *` lines and must not be used as a consumer-usage signal.
