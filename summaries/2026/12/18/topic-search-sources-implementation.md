---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: The observations did not locate `search_sources`; find its real definition to verify its limit behavior.

## What the observations actually found

The symbol `search_sources` does **not exist** in the codebase. The initial `find_search_sources_symbol` lookup returned `definitions: []` and `count: 0`, and the grep results only contain the **prefixed** name `cmd_search_sources`. So the premise of "find its real definition" needs a slight correction: there is no `search_sources` to define — the search behavior lives behind two other symbols:

1. **`cmd_search_sources`** — a CLI handler defined at `reasons/cli.py:1529` and registered under the subcommand name `"search-sources"` in the command map at `reasons/cli.py:4442`. This is a thin adapter that consumes an `args` namespace.
2. **`search_source_chunks`** — the actual search engine, imported at `tests/test_search_sources.py:7` via `from reasons.ask import search_source_chunks`. This is where the limit semantics must live.

## Where the limit behavior is actually specified (per tests)

The only evidence about the limit lives in `tests/test_search_sources.py`, which exercises `search_source_chunks` directly rather than `cmd_search_sources`:

- `TestSearchSourceChunks.test_top_k_limits` (mid-file, ~line 71) calls `search_source_chunks("network belief retraction", db, top_k=1)` and asserts `len(results) <= 1`. This confirms **`search_source_chunks` accepts a `top_k` keyword argument** and that it is intended to cap the result set.
- `test_basic_search` and `test_returns_list_of_dicts` establish the return contract: a `list[dict]`, each with `text`, `filename`, `section`.
- `test_empty_query` asserts `search_source_chunks("", db) == []`, so empty queries short-circuit before hitting FTS.
- `test_bad_db_raises` expects `sqlite3.OperationalError` to propagate — so the function does not swallow DB errors.

For the CLI side, `TestSearchSourcesCli` (`tests/test_search_sources.py:112`, `126`, `141`) constructs an `args` object with `query`, `db`, `top_k`, and `format` attributes and calls `cmd_search_sources(args)`. That tells us the CLI **contracts** on `args.top_k`, but not how (or whether) it forwards that value to `search_source_chunks`.

## What is missing (and why we can't fully verify the limit)

The observations are insufficient to *verify* limit behavior for three concrete reasons:

- **No source body for `search_source_chunks`.** We only see the import in `tests/test_search_sources.py:7`. We cannot see whether `top_k` is translated to `LIMIT ?` in the FTS5 query, whether it is clamped, or what its default value is when omitted (`test_basic_search` omits it, so a default clearly exists but is not shown).
- **No source body for `cmd_search_sources`.** Only the definition line (`reasons/cli.py:1529`) is visible. We cannot confirm it passes `args.top_k` through to `search_source_chunks`, or whether it clamps/augments it before calling.
- **The only limit assertion is weak.** `test_top_k_limits` asserts `len(results) <= 1`, which is trivially satisfied if the query matches zero rows. It does not assert `== 1` on a query known to produce multiple hits, so it does not prove the cap is enforced rather than incidental.

To close the gap, read `reasons/ask.py` (the definition of `search_source_chunks`) and `reasons/cli.py` around line 1529.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Source of the real search logic; this is where `top_k` must be validated as an SQL `LIMIT` and where any default/ceiling is defined.
- [function] `reasons/cli.py:cmd_search_sources` — Confirms how `args.top_k` and `args.format` are forwarded to `search_source_chunks`; needed to know the CLI's effective limit.
- [file] `tests/test_search_sources.py` — Current test coverage; `test_top_k_limits` may need strengthening to assert an exact count against a multi-hit query.
- [general] `top-k-default-value` — The default passed when callers (e.g., `test_basic_search`) omit `top_k`; unknown from observations.
- [general] `fts5-query-construction` — How the user `query` is escaped/interpolated into the FTS5 `MATCH` clause, which determines injection safety and stop-word fallback behavior.

## Beliefs

- `search-sources-is-implemented-by-search-source-chunks` — The CLI subcommand `"search-sources"` (registered at `reasons/cli.py:4442`) is backed by `reasons.ask.search_source_chunks`, not by any symbol named `search_sources`.
- `search-source-chunks-accepts-top-k` — `search_source_chunks(query, db, top_k=1)` is invoked in `tests/test_search_sources.py:test_top_k_limits`, so `top_k` is a supported keyword argument.
- `cmd-search-sources-requires-args-namespace-with-query-db-top-k-format` — The CLI handler expects `args.query`, `args.db`, `args.top_k`, and `args.format`, as constructed in every `TestSearchSourcesCli` test.
- `search-source-chunks-returns-list-of-dicts` — The function contract is a list of dicts containing `text`, `filename`, and `section`, asserted by `test_returns_list_of_dicts`.
- `search-source-chunks-raises-on-bad-db` — `sqlite3.OperationalError` propagates from a nonexistent DB path, per `test_bad_db_raises`, so the function does not swallow storage errors.
