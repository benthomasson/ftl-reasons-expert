---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The concrete search: BigQuery `pypi.file_downloads` for `ftl-reasons`, libraries.io dependents, and deps.dev.

## Summary

**The concrete search you're describing does not exist in this codebase.** The observations show zero matches for any of the three external data sources you named:

| Search target | Pattern | Result |
|---|---|---|
| BigQuery PyPI downloads | `pypi\.file_downloads` | `total_count: 0` |
| libraries.io | `libraries\.io` | `total_count: 0` |
| deps.dev | `deps\.dev` | `total_count: 0` |
| BigQuery (any) | `BigQuery` | `total_count: 0` |

There is no `search_sources` function either — `find_search_sources_symbol` returned `count: 0` with no definitions, which confirms the only "search" surface in this repo is the FTS5 chunk search described below (its real public function is `reasons.ask.search_source_chunks`, imported in `tests/test_search_sources.py:7` and wired to a CLI command `cmd_search_sources`).

## What `ftl-reasons` actually refers to

All 23 `ftl-reasons` matches are **the package name as a string**, not a query subject. They fall into two buckets:

1. **Install-hint strings in user-facing error paths**
   - `reasons/cluster.py:6` and `:30` — `pip install 'ftl-reasons[cluster]'`
   - `reasons/llm.py:210`, `:217`, `:254` — `pip install 'ftl-reasons[api|vertex|openai]'`
   - `reasons/mcp_server.py:20` — `pip install 'ftl-reasons[mcp]'`

2. **Metadata / generator identifiers**
   - `reasons/metadata.py:18` — `v = version("ftl-reasons")` (reads the installed package version via `importlib.metadata`)
   - `reasons/metadata.py:21` — `return f"ftl-reasons/{v}"` — the generator string written into exported belief-network cards
   - `reasons/cli.py:3204` — `--version` action pulling `_pkg_version('ftl-reasons')`

   The generator string is asserted in tests, e.g. `tests/test_metadata.py:22`, `tests/test_metadata_extended.py:55`, `tests/test_export_card.py:107`. It is not used to drive any download/dependent lookup.

The only path-shaped reference is a **local filesystem path** in a test fixture: `tests/test_roundtrip.py:262` — `repos = {"ftl-reasons": "/Users/ben/git/ftl-reasons"}` — a repo-name → local-path mapping used by `Network.repos` (`reasons/network.py:21`), not a URL fetch.

## What search *does* exist in the codebase

`tests/test_search_sources.py:1-151` documents the actual search implementation. It is **SQLite FTS5 over documentation chunks** — completely unrelated to PyPI, libraries.io, or deps.dev:

- The test helper `_create_fts_db` (`tests/test_search_sources.py:10-56`) builds a `chunks` table plus a `chunks_fts` virtual table (`fts5(text, content=chunks, content_rowid=id)`).
- The production function under test is `reasons.ask.search_source_chunks(query, db, top_k=...)` (`tests/test_search_sources.py:7`), returning `list[dict]` with keys `text`, `filename`, `section`.
- The CLI entry point is `reasons.cli.cmd_search_sources(args)` with `query`, `db`, `top_k`, `format` (`tests/test_search_sources.py:80-111`).
- Behavior contracts visible in tests: empty query returns `[]` (`:64`), missing DB raises `sqlite3.OperationalError` (`:67`), `top_k` caps results (`:61`), JSON format emits a serialized list (`:97`).

So the "search" the reader is likely conflating with PyPI downloads is actually a **local BM25 keyword search over the project's own markdown docs**, not a popularity/dependent query against external registries.

## What's missing

To actually answer the question as posed, the observations would need at minimum:

- A file or module containing a BigQuery client (e.g. `google.cloud.bigquery`, `bigquery.Client(...)`, or a `SELECT ... FROM \`bigquery-public-data.pypi.file_downloads\`` SQL string).
- An HTTP client or SDK call to `libraries.io` (e.g. `https://libraries.io/api/pypi/<pkg>/dependents`) or `deps.dev` (`https://api.deps.dev/v3/systems/PYPI/packages/<pkg>`).
- A cron/Task entry point or CLI subcommand that invokes them, plus tests.

None of these appear in the supplied grep output. This is likely an **unimplemented feature, a design doc item, or code from an external repo** — not code in `reasons/`.

## Topics to Explore

- [file] `reasons/ask.py` — Contains `search_source_chunks(query, db, top_k)`, the only real search primitive the repo implements; understand its FTS5 schema, tokenization, and ranking before assuming a PyPI metric belongs here.
- [file] `reasons/metadata.py` — Source of the `ftl-reasons/<version>` generator string; confirms `ftl-reasons` is used as a package identity, not a query subject.
- [function] `reasons/cli.py:cmd_search_sources` — The CLI surface for the local FTS search; if a PyPI/libraries.io/deps.dev feature were added, it would likely land as a sibling subcommand here.
- [general] `external-data-sources` — Verify whether `google-cloud-bigquery`, `libraries-io`, and `deps.dev` clients are declared in `pyproject.toml`/`requirements*.txt`; absence would confirm the feature is unimplemented.
- [general] `search-sources-vs-registry-search` — Disambiguate the two unrelated "search" meanings in this repo: local doc FTS (§ above) vs. external registry popularity lookups (not present).

## Beliefs

- `bigquery-search-absent` — No source file references `BigQuery`, `pypi.file_downloads`, `libraries.io`, or `deps.dev`; the concrete external search is not implemented in this codebase.
- `ftl-reasons-is-a-package-name` — Every `ftl-reasons` occurrence is either an install-hint string or the `importlib.metadata.version("ftl-reasons")` generator identifier in `reasons/metadata.py:18-21`.
- `existing-search-uses-sqlite-fts5` — The only search implementation is `reasons.ask.search_source_chunks`, backed by an SQLite FTS5 virtual table over a `chunks` table (`tests/test_search_sources.py:10-56`).
- `generator-string-is-asserted-in-tests` — The `ftl-reasons/<version>` format is contractually asserted in `tests/test_metadata.py:22`, `tests/test_metadata_extended.py:55`, and `tests/test_export_card.py:107`.
- `search-source-chunks-has-explicit-error-semantics` — `search_source_chunks` returns `[]` for empty or unmatched queries and raises `sqlite3.OperationalError` for a missing DB (per `tests/test_search_sources.py:61-68`), making it fail-loud on infrastructure errors and fail-quiet on empty results.
