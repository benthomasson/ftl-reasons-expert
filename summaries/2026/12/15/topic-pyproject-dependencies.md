---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: No HTTP client for Sourcegraph / grep.app / Libraries.io / pypistats is visible in the observations; check `pyproject.toml` to confirm there is no hidden integration.

## Conclusion

Within the gathered observations, there is **no visible HTTP client or dependency for Sourcegraph, grep.app, Libraries.io, or pypistats**. `pyproject.toml` confirms there is no declared hidden integration for those services: base `[project] dependencies = []`, and the optional extras contain unrelated packages such as `pytest`, `psycopg`, `sentence-transformers`, `mcp`, `langchain-*`, `langfuse`, and `openai`.

That is strong evidence of no declared integration, but not an absolute proof against dynamically constructed URLs or transitive behavior not visible in these observations.

## Evidence

### 1. `pyproject.toml` has no declared dependency for those services

`pyproject.toml` shows:

- `[project] dependencies = []` — no base runtime dependencies.
- `[project.optional-dependencies]` contains:
  - `test`, `pg`, `test-pg`
  - `cluster`
  - `mcp`
  - `api`, `vertex`, `langfuse`, `openai`, `llm`

None of these are Sourcegraph, grep.app, Libraries.io, or pypistats clients. There is also no extra named for code search, package metadata, or PyPI stats.

### 2. Repo-wide search for the service names returns zero matches

The search:

```text
Sourcegraph|sourcegraph|grep\.app|Libraries\.io|libraries\.io|pypistats
```

returned:

```json
{
  "matches": [],
  "total_count": 0
}
```

So there is no literal reference to those service names in the observed repository search.

### 3. `reasons/network.py` has no HTTP imports

`network_module_imports` shows only:

- `collections.deque`
- `datetime.datetime`, `datetime.timezone`
- local model imports: `Node`, `Justification`, `Nogood`

`reasons/network.py` is the dependency network implementation, not a remote search client. Its first 300 lines show propagation, retraction, access-tag inheritance, and graph tracing logic — no HTTP client.

### 4. Visible HTTP usage targets other services

The generic HTTP client search found actual `urllib` usage in:

- `reasons/hf.py:6-7` — imports `urllib.error.HTTPError` and `urllib.request.Request, urlopen`
- `reasons/hf.py:77`, `reasons/hf.py:117`, `reasons/hf.py:157` — `urlopen(...)` calls, apparently for Hugging Face operations
- `reasons/mind_service.py:5-6`, `reasons/mind_service.py:37`, `reasons/mind_service.py:74` — `urllib` calls for a mind service
- `reasons/embeddings.py:32-33`, `reasons/embeddings.py:123-130` — `urllib.request` calls for embedding endpoints
- `tests/test_hf_default_org.py` — mocks `reasons.hf.urlopen`

Some other matches are false positives from prose, e.g. `reasons/cli.py:1458` and `reasons/cli.py:3953` contain the English word `"requests"` in user-facing messages.

None of the visible HTTP calls target Sourcegraph, grep.app, Libraries.io, or pypistats.

### 5. `search-sources` is local SQLite FTS5, not a remote search API

`tests/test_search_sources.py` imports `sqlite3` at line 4 and uses `_create_fts_db(...)` to create a temporary SQLite FTS5 database. The tests exercise:

- `reasons.ask.search_source_chunks(...)`
- `reasons.cli.cmd_search_sources(...)`

Those tests use local `chunks.db` data and assert local search behavior. There is no mock or HTTP call for Sourcegraph, grep.app, Libraries.io, or pypistats.

## Caveat

The observations are enough to say **there is no visible or declared integration**. A fully exhaustive negative proof would require:

- a complete lockfile/transitive dependency audit
- searches for dynamically constructed URLs, environment variables, or base-URL config
- inspection of any code paths not covered by the observed search snippets

But based on `pyproject.toml` and the repo-wide service-name search, there is no hidden declared integration for those services.

## Topics to Explore

- [file] `reasons/hf.py` — Contains the visible `urllib` HTTP calls; inspect the exact request URLs to confirm they target Hugging Face, not search/package services.
- [function] `reasons/ask.py:search_source_chunks` — Backs the `search-sources` command and tests against local SQLite FTS5 rather than a remote Sourcegraph or grep.app API.
- [file] `pyproject.toml` — Base dependencies are empty and optional extras contain no Sourcegraph/grep.app/Libraries.io/pypistats client; this is the declared dependency source of truth.
- [general] `dynamic-endpoint-construction` — Search for URLs assembled from config, environment variables, or base URLs, which a literal service-name grep could miss.
- [general] `lockfile-and-transitive-deps` — Not present in the observations; check the lockfile/CI environment to rule out a transitive or hidden install path.

## Beliefs

- `pyproject-has-empty-base-dependencies` — `pyproject.toml` sets `dependencies = []`, so no HTTP client for those services is declared in the base install.
- `service-name-search-is-empty` — A repo-wide search for Sourcegraph/grep.app/Libraries.io/pypistats returned zero matches.
- `network-module-has-no-http-imports` — `reasons/network.py` imports only `collections.deque`, `datetime`, and local model classes, with no HTTP client.
- `visible-http-usage-targets-other-services` — Visible HTTP calls appear in `reasons/hf.py`, `reasons/mind_service.py`, and `reasons/embeddings.py` using `urllib`, not the named services.
- `search-sources-is-local-sqlite-fts5` — `tests/test_search_sources.py` verifies `search_source_chunks` and `cmd_search_sources` against a temporary SQLite FTS5 database, not a remote HTTP API.
