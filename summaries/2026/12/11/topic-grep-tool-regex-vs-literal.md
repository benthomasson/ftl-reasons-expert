---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Determine whether the search tool supports `|` alternation or treats the pattern literally.

## Answer

The codebase does **not** treat `|` uniformly across all search paths. It supports `|` as alternation **only when the regex search backend is used**.

Evidence:

- **Regex backend supports `|`:**  
  `reasons/api.py:_regex_search` at line 3701 compiles the user query directly at line 3704:
  ```python
  pattern = re.compile(query, re.IGNORECASE)
  ```
  If this path is selected, `foo|bar` is a real regex alternation.

- **Regex mode is conditional:**  
  `reasons/api.py:search` starts at line 3236 and later references a `regex` variable at line 3323:
  ```python
  if out_ids and out_hidden is not None and (regex or re.search(r"\w", query)):
  ```
  This shows regex behavior is an optional mode, not necessarily the default. Note that the `re.search(r"\w", query)` here is an internal check for a word character; it is not compiling the user query as regex.

- **Other backends do not show `|` alternation support:**
  - `reasons/api.py:_substring_search` at line 3658 is a substring-style search; `|` would normally be literal there.
  - `reasons/api.py:_fts_search` at line 3622 is FTS-backed. The tests build an SQLite FTS5 table in `tests/test_search_sources.py`, and FTS5 query syntax uses `OR`, not `|`.
  - `reasons/api.py:_or_search` at line 3668 suggests an explicit OR search mode, but the observations do not show it parsing `|`.
  - `reasons/pg.py:search` at line 736 uses `plainto_tsquery('english', %s)` and `ILIKE %s` at lines 746–756. `plainto_tsquery` treats input as plain text, and `ILIKE` uses `%`/`_` wildcards, not `|` alternation.

- **Source chunk search is FTS-oriented:**  
  `reasons/ask.py:search_source_chunks` is defined at line 219, with `_search_source_chunks` at line 251. The tests in `tests/test_search_sources.py` exercise an FTS5 `chunks_fts` table, and there is no test covering `|` alternation.

**Conclusion:**  
If `reasons/api.py:search` dispatches to `_regex_search` or regex mode is enabled, `|` is interpreted as regex alternation. If it uses FTS, substring, plain Postgres `plainto_tsquery`, or source-chunk search, `|` is not regex alternation and is treated literally or according to that backend’s syntax.

The missing piece is the full body of `reasons/api.py:search` around lines 3236–3330, plus the CLI and MCP wrappers at `reasons/cli.py:cmd_search` line 1406 and `reasons/mcp_server.py:search` line 58. The observations do not establish the default backend or whether the CLI/MCP tool exposes a regex option.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full `search` implementation around lines 3236–3330 to see how it chooses between `_fts_search`, `_substring_search`, `_or_search`, and `_regex_search`.
- [function] `reasons/api.py:_regex_search` — Confirm the exact regex behavior and whether callers can enable it from the public search tool.
- [file] `reasons/pg.py` — Review `PgStore.search` around lines 736–756 to verify how Postgres handles user queries via `plainto_tsquery` and `ILIKE`.
- [function] `reasons/cli.py:cmd_search` — Determine whether the CLI exposes a regex flag or calls the default API search path.
- [file] `tests/test_search_sources.py` — Add or inspect tests for `|` behavior across FTS and regex modes; current tests do not cover alternation.

## Beliefs

- `regex-search-supports-pipe-alternation` — `reasons/api.py:_regex_search` compiles the query with `re.compile(query, re.IGNORECASE)` at line 3704, so `|` acts as alternation when that backend is used.
- `pg-search-uses-plainto-tsquery` — `reasons/pg.py:search` uses `plainto_tsquery('english', %s)` and `ILIKE %s` at lines 746–747, not a regex compiler.
- `search-function-has-conditional-regex-mode` — `reasons/api.py:search` references a `regex` variable at line 3323, showing regex behavior is conditional rather than universal.
- `search-source-chunks-tests-cover-fts5` — `tests/test_search_sources.py` creates an SQLite FTS5 `chunks_fts` table and tests `search_source_chunks`, with no `|` alternation case.
- `search-default-backend-is-not-shown` — The observations include only the signature of `reasons/mcp_server.py:search` at line 58 and a partial `reasons/api.py:search`, so the default backend for the public search tool cannot be determined from the provided data alone.
