---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The actual GitHub result set is missing and is the source-level evidence needed to find import sites outside this repo.

## Why the GitHub result set is missing

The observations contain **only local filesystem searches**, not the output of an actual GitHub code search. Nothing in the gathered data represents "import sites outside this repo." The phrase is a gap diagnosis: the tooling you'd expect to answer the question — a GitHub code-search result set — was never captured here.

### What the observations actually show

1. **`search-sources` is a local FTS5 corpus search, not a GitHub search.**
   - `reasons/cli.py:1529` defines `cmd_search_sources(args)`.
   - `tests/test_search_sources.py` builds a local SQLite database via `_create_fts_db` (`CREATE VIRTUAL TABLE chunks_fts USING fts5(...)`) and queries it with `search_source_chunks` imported from `reasons.ask`. Results are chunks from a local `chunks.db` (e.g., `architecture.md`).
   - `find_search_sources_symbol` returns **0 definitions for `search_sources`**, so there is no separate, unobserved "GitHub-backed" search implementation. The snake_case helper is `search_source_chunks` (in `reasons/ask.py`, per the test import), and it operates on FTS5, not on GitHub.

2. **The `GitHub` matches are URL construction/parsing, not evidence gathering.**
   - `reasons/check_stale.py:572,577` — `Rewrite GitHub blob URL from branch ref to commit SHA` via regex `https://github\.com/...`.
   - `tests/test_hf_default_org.py:64` — `resolve_repo_id("https://github.com/org/repo")`.
   - `tests/test_import_hf.py:55` — `_parse_repo_id("https://github.com/user/repo")`.
   - The 33 `total_count` matches are all strings, fixtures, or assertions about `source_url` / `accepted_pr` metadata. None of them enumerate external importers.

3. **The docs search confirms the same gap.**
   - `search_docs_for_github_import_context` finds only mentions in `CHANGELOG.md:60` (CI workflow), `CODE_OF_CONDUCT.md:63` (profile link), and `CONTRIBUTING.md:38` (open an issue). No "import sites" documentation exists.

4. **`inspect_network_imports` shows only internal relative imports.**
   - `reasons/network.py` imports `deque`, `datetime`/`timezone`, and a relative `from . import Node, Justification, Nogood` (module field is empty string). This is an *internal* import graph, not evidence about external consumers.

### What the missing evidence would have to be

To find **import sites outside this repo** you need one of:

- A `gh search code "from reasons"` / `gh search code "import reasons"` result set (or the GitHub Code Search API response), including `repository.full_name`, `path`, and `html_url` per hit.
- A reverse-dependency lookup (PyPI dependents, libraries.io, or `pipdeptree -r` against the published package name).
- A cached JSON file / log of a prior external scan committed somewhere in the repo.

None of those exist in the observations. The `search_for_github_references` tool grep'd the local repo for the literal token `GitHub`, which cannot surface external consumers. So the premise "the actual GitHub result set is missing" is correct: the local tools collected cannot produce that result set, and the codebase has no artifact (`search_sources` symbol = 0, no scan output file module) that would have stored it.

### Bottom line

`search-sources` in this repo means "search the local chunk corpus used for RAG retrieval" (`reasons/ask.py:search_source_chunks` + `reasons/cli.py:1529`), **not** "search GitHub for importers." The GitHub strings in the code (`check_stale.py:572-577`, the tests) are only URL parsers/rewriters for `source_url` and `accepted_pr` metadata. The evidence required to answer "who imports this outside the repo" — a GitHub/registry reverse-dependency result set — was never produced or stored, so it must be gathered before the import-site question can be answered.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The real implementation behind `search-sources`; confirm it only queries local FTS5 `chunks.db` and never touches the network.
- [function] `reasons/check_stale.py:_rewrite_github_blob_url` (around line 572) — Shows how `github.com/.../blob/` URLs are rewritten to commit SHAs; useful for understanding the only GitHub-adjacent logic in the repo.
- [file] `tests/test_import_hf.py` — Contains `_parse_repo_id` around line 55; illustrates how GitHub URLs are parsed for `source_url` metadata rather than for external-import discovery.
- [general] `reverse-dependency-scan` — Missing capability: a `gh search code` / PyPI-dependent lookup that would produce the actual "import sites outside this repo" result set.
- [file] `pyproject.toml` — Package name and entry points needed to run any external dependent search (the observations don't include this file).

## Beliefs

- `search-sources-is-local-fts5` — `cmd_search_sources` in `reasons/cli.py:1529` calls `search_source_chunks`, which queries a local SQLite FTS5 `chunks` table, not GitHub or any remote API.
- `search_sources-symbol-does-not-exist` — A symbol named `search_sources` has 0 definitions in the repo; the tested helper is `search_source_chunks` imported from `reasons.ask` in `tests/test_search_sources.py`.
- `github-strings-are-url-parsing` — Every `GitHub` match (`check_stale.py:572,577`, `test_hf_default_org.py:64`, `test_import_hf.py:55`, etc.) is a URL parse, rewrite, or fixture string, not evidence of external importers.
- `network-imports-are-internal-only` — `reasons/network.py` imports only `collections.deque`, `datetime.datetime/timezone`, and the relative intra-package `Node, Justification, Nogood`; no external consumer information is encoded there.
- `github-result-set-requires-external-tooling` — The observed tool set grep'd the local filesystem only; producing an actual external-import result set requires a GitHub code-search or reverse-dependency mechanism not present in these observations.
