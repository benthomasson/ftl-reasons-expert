---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Investigate why the exact `-U0` search reports zero matches while `reasons/check_stale.py:277` contains `-U0`.

## Explanation

The zero-match result is explained by a combination of **wrong line attribution**, a **duplicate/shim module path**, and the **search corpus/index not covering the code file** (plus likely query parsing of the leading hyphen). Details, in order of certainty:

### 1. The `-U0` literal is at line 514, not line 277

`find_u0_occurrences` reports exactly one match in the observed tree:

- `reasons/check_stale.py:514` → `["git", "diff", "-U0", since_sha, "--", str(filepath.name)],`

Meanwhile `read_check_stale_line_277` reads 35 lines starting at line 260 of the 765-line `reasons/check_stale.py`. Counting from line 260, line 277 is:

```python
results.append(_pinned_result(nid, node, path, pinned, verdict))
```

So the premise “`reasons/check_stale.py:277` contains `-U0`” is incorrect. An exact search scoped to line 277 *should* report zero matches for `-U0`; the `-U0` literal lives ~237 lines lower, inside a git subprocess argument list.

### 2. There are two `check_stale.py` files; the `reasons_lib` one is a 3-line shim

`read_reasons_lib_check_stale_line_277` targets `reasons_lib/check_stale.py`, which has `total_lines: 3` and returns empty content for line 277. That is a separate, minimal file (almost certainly a re-export/compat shim) from the 765-line `reasons/check_stale.py`. If the exact search was pointed at `reasons_lib/` (e.g., a configured source root, symlink, or stale module path), it would only ever see a 3-line file that cannot contain `-U0`, producing zero matches even though the real implementation in `reasons/` does contain it.

### 3. “Search” in this codebase queries indexes, not raw `.py` files

The observed search implementations are:

- `reasons/ask.py:search_source_chunks` (line 219)
- `reasons/api.py:search` (3236), `_fts_search` (3622), `_substring_search` (3658), `_or_search` (3668), `_regex_search` (3701)
- `reasons/cli.py:cmd_search` (1406), `cmd_search_sources` (1529)
- `reasons/mcp_server.py:search` (58)
- `reasons/pg.py:search` (736)

`tests/test_search_sources.py` shows `search_source_chunks` running against a SQLite **FTS5 `chunks` table** populated with markdown sources (`architecture.md`, `usage.md`), not `reasons/*.py` files. If the corpus being searched is the chunk/belief index rather than the Python source tree, then `-U0` in `reasons/check_stale.py:514` is simply not in the index, and zero matches is expected. Also, FTS5 treats punctuation specially — a bare query starting with `-` can be parsed as a negation/operator rather than a literal, which would contribute to zero results before any substring fallback (the bodies of `_fts_search` / `_substring_search` in `reasons/api.py` are not in the observations, so the fallback chain can’t be confirmed).

### 4. Wiring observations are incomplete

Two gaps undercut the investigation:

- `find_search_sources_symbol` found **0 definitions** for `search_sources`. The implemented symbol is `search_source_chunks` in `reasons/ask.py`. If the CLI/command is wired to a non-existent `search_sources`, it would resolve to a no-op.
- `find_search_cli_wiring` returned **0 matches for “search”**, meaning that observation target was empty/irrelevant. So we cannot see how `cmd_search_sources` (cli.py:1529) or `cmd_search` (1406) invoke the searchers, nor whether an `--exact` flag exists.
- `find_exact_search_usage` (26 matches) shows no dedicated “exact search” implementation — all “exact” hits are prose in prompts/docs, tag-filter help (`cli.py:3944`, `4358`), or test names. So the “exact search” path is not visible in the observations.

### Summary

The report is a false premise plus a scope problem: `-U0` is at `reasons/check_stale.py:514` (not 277), the line-277 reader confirms line 277 is `results.append(...)`, and `reasons_lib/check_stale.py` is a 3-line shim that cannot contain the token. A search that targets the shim, or that queries the FTS `chunks`/belief index rather than `reasons/*.py`, will legitimately return zero for `-U0`. To prove which cause applies, we need the actual command/query and the bodies of `search`, `_fts_search`, `_substring_search`, `cmd_search`, and `cmd_search_sources`, plus confirmation of whether `reasons/` source is chunked into the search DB.

## Topics to Explore

- [file] `reasons/check_stale.py` — Inspect around line 514 to see the full `git diff -U0` subprocess construction and whether the literal is ever stored/indexed anywhere.
- [function] `reasons/ask.py:search_source_chunks` — Determine how the FTS5 query is built from the user input and whether leading `-`/punctuation is escaped or tokenized away.
- [function] `reasons/api.py:_substring_search` — Verify whether substring fallback runs when FTS returns zero vs. only when FTS raises, and whether it escapes `-`.
- [file] `reasons_lib/check_stale.py` — Confirm the 3-line shim and whether any search/read path is configured to target `reasons_lib` instead of `reasons`.
- [general] `search-index-coverage` — Check whether `reasons/*.py` source files are ever chunked into the `chunks_fts` DB, or whether `search`/`search-sources` only cover beliefs and markdown docs.

## Beliefs

- `u0-occurrence-is-at-check-stale-line-514` — The only `-U0` literal in the observed tree is `reasons/check_stale.py:514` in the git diff argument list.
- `check-stale-line-277-is-not-u0` — Line 277 of `reasons/check_stale.py` is `results.append(_pinned_result(...))`; it does not contain `-U0`.
- `reasons-lib-check-stale-is-shim` — `reasons_lib/check_stale.py` has 3 lines and no content at line 277, distinct from the 765-line `reasons/check_stale.py`.
- `search-sources-symbol-is-search-source-chunks` — No `search_sources` definition exists; the implemented function is `reasons/ask.py:search_source_chunks`.
- `search-source-chunks-queries-sqlite-fts5` — `search_source_chunks` queries an SQLite FTS5 `chunks` table populated from documents, not directly from `reasons/*.py` source files.
