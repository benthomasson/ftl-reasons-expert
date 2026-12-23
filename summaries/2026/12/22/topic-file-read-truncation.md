---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Inspect the search implementation for byte limits, `MAX_BYTES`, per-file truncation, or bounded reads that could hide later matches.

## Verdict

**In the code we can actually see: no byte limits, no `MAX_BYTES`-style constant, no per-file truncation, no bounded reads.** Both search paths are SQLite-backed rather than file-scanning, so there is no query-time file I/O to bound in the first place. The caps that *do* exist are **result-count caps** (`top_k`, `limit`/`offset`) and **semantic filters** (`include_out`, `visible_to`) — none of them truncate content.

Two caveats before you trust that: the repo-wide greps in this observation set are demonstrably unreliable, and the two highest-risk locations — the body of `api.search` and the chunk ingestion pipeline — were never read.

## Evidence

### 1. The greps came back empty — but two of them are provably wrong

- `MAX_BYTES|max_bytes|BYTES|byte_limit|BYTE_LIMIT` → **0 matches**
- `\.read\(|\.seek\(|readlines\(|\[:\d+\]|islice|truncate` → **0 matches**

Both are consistent with the files we read in full or in part. But compare these other greps from the same set:

- `def .*(search|grep|scan|find|lookup)` → **0 matches**, yet `find_symbol_search` located `def search` at `reasons/mcp_server.py:58` and `reasons/api.py:3236`.
- `limit|LIMIT|cap|CAP|first \d+|top_k|max_` → **0 matches**, yet `limit` appears at `reasons/mcp_server.py:58` and `top_k` saturates `tests/test_search_sources.py`.

So the zero-match greps either ran over an unrecorded subset of files or failed silently. Treat "no `MAX_BYTES` anywhere in the repo" as **unverified, not proven**. And note the patterns themselves have blind spots even when they run correctly — `\[:\d+\]` misses variable-bound slices like `text[:limit]`.

### 2. Search never touches files at query time

There are two distinct search systems:

**Belief search** — `reasons/mcp_server.py:58` defines the MCP `search` tool. It's a pure wrapper; the whole body is one delegation:

```python
return api.search(query, db_path=_get_db(), format=output_format, depth=depth,
                  include_out=include_out, limit=limit or None, offset=offset)
```

The real implementation is `reasons/api.py:3236` — `def search(query: str, visible_to: list[str] | None = None, db_path: str = DEFAULT_DB, ...` — and its **body was not captured**.

**Source-chunk search** — `search_source_chunks` in `reasons/ask.py` (imported at `tests/test_search_sources.py:8`; implementation unseen). `_create_fts_db` (~line 11) shows the schema: an FTS5 virtual table `chunks_fts` (`fts5(text, content=chunks, content_rowid=id)`) over a `chunks` table with `text`/`cluster`/`filename`/`section` columns. `test_bad_db_raises` (~line 103) shows a missing DB raises `sqlite3.OperationalError` — search time goes straight to SQLite and never opens a source file.

Since neither path reads files at query time, "per-file truncation during search" is structurally impossible here. If truncation exists, it lives at **ingestion** — whatever pipeline populates `chunks`/`chunks_fts` (the tests build the DB by hand, so that pipeline is invisible in these observations). A byte cap or chunk-count cap in the chunker would silently drop tail-of-file content from the index — exactly the "hidden later matches" failure mode — and no amount of query-time inspection would reveal it.

One subtle FTS5 note: `content=chunks, content_rowid=id` makes this an *external-content* table — the index stores only tokens, and text is fetched from `chunks` at query time. Anything that desynchronizes `chunks` from `chunks_fts` (the test helper maintains both manually) also hides matches.

### 3. The limits that do exist are count-based and mostly opt-in

| Mechanism | Location | Default | Hides later matches? |
|---|---|---|---|
| `top_k` | `search_source_chunks` (`reasons/ask.py`) | CLI tests pass 10; production default lives in `reasons/cli.py` (unread) | Yes — chunks ranked below the cutoff are dropped. Count cap, not byte cap. |
| `limit` / `offset` | MCP `search` → `api.search` | `0` → `limit or None` → unlimited (docstring: "0 for no limit") | Only if the caller sets it |
| `include_out` | MCP `search` (`reasons/mcp_server.py:58`) | `False` | Yes — OUT (retracted) beliefs are excluded by default. The only *default-on* hiding observed, and it's semantic, not byte-based. |
| `visible_to` | `api.search` (`reasons/api.py:3236`) | `None`; the MCP wrapper never passes it | Unknown — body unseen |

So the observed hiding vectors are: caller-requested rank cutoffs, retracted-belief exclusion, and (potentially) visibility filtering. None of them truncate bytes.

### 4. Test-quality footnotes

- `test_top_k_limits` (~line 77) asserts `len(results) <= 1` — it passes even if the search returns nothing, so it proves the cap works but not that the *best* match survives it.
- `test_stop_words_fallback_still_searches` (~line 87) only asserts `isinstance(results, list)` — it cannot fail on an empty result set.

## What's missing from the observations

1. **`api.search` body** (`reasons/api.py:3236`) — the core belief-search implementation; any default SQL `LIMIT`, output truncation, or `visible_to` semantics live there.
2. **`search_source_chunks` body** (`reasons/ask.py`) — how the FTS5 `MATCH` query is built and how `top_k` maps to SQL.
3. **The chunk ingestion pipeline** — the only plausible home for per-file byte caps or truncation.
4. **`reasons/mcp_server.py` lines 250–600** — two-thirds of the file unread; remaining tools may carry their own caps.
5. **Grep scopes** — the observations never record which paths each grep covered, and at least two greps contradict content we know exists.

## Topics to Explore

- [function] `reasons/api.py:search` — The real belief-search implementation at line 3236; only its signature was captured. Check for default SQL `LIMIT` clauses, output truncation, and how `visible_to` filters results.
- [function] `reasons/ask.py:search_source_chunks` — Builds the FTS5 `MATCH` query; verify how `top_k` maps to SQL `LIMIT` and what the stop-word fallback path actually does.
- [general] `chunk-ingestion-pipeline` — The code that populates `chunks`/`chunks_fts`; the only plausible home for per-file byte caps or truncation that would hide tail-of-file matches from search.
- [file] `reasons/mcp_server.py` — Lines 250–600 are unread; the remaining Tier 2/3 tools may carry their own caps or filters.
- [general] `fts5-matching-semantics` — SQLite FTS5 tokenizer and ranking behavior, which determine which "later matches" survive a `top_k` cutoff.

## Beliefs

- `search-source-chunks-queries-fts5-not-files` — `search_source_chunks` runs against an SQLite FTS5 virtual table (`chunks_fts`) and raises `sqlite3.OperationalError` on a missing DB, so query-time search performs no per-file reads that could be truncated.
- `top-k-caps-result-count-not-bytes` — `top_k` in `search_source_chunks` limits the number of chunks returned (verified by `test_top_k_limits`), not the volume of text scanned or indexed.
- `mcp-search-limit-zero-means-unlimited` — The MCP `search` tool maps `limit=0` to `None` via `limit or None`, so its default behavior returns all matches with no count cap.
- `mcp-search-hides-retracted-by-default` — The MCP `search` tool defaults `include_out=False`, excluding OUT (retracted) beliefs from results unless explicitly requested.
- `api-search-accepts-visibility-filter` — `api.search` (`reasons/api.py:3236`) takes a `visible_to` parameter that can filter results independently of count or byte limits; the MCP wrapper never passes it.
