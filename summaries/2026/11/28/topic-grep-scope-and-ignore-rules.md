---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Determine the recursive search’s working directory, path args, glob/include flags, and ignore behavior.

# Recursive Search: Working Directory, Path Args, Include Flags, and Ignore Behavior

## Short answer

The observations **do not contain a recursive filesystem search**. There is no `os.walk`, `os.scandir`, `glob.glob`, `iglob`, or `rglob` call in any matched file. The terms that look "recursive" describe **in-memory / database graph traversal and content hashing**, not file discovery. So questions like "what's the working directory of the recursive search", "which path args does it take", "what glob/include flags exist", and "what does it ignore" cannot be answered from this data.

The rest of this explanation documents what the code actually contains, so a reader can see why the premise is mismatched, and points to the nearest analogues.

## What is actually "recursive" in this codebase

All 11 `recurs|rglob|os.walk|glob.glob|iglob` matches fall into two categories:

1. **Recursive Merkle hashing** — `reasons/merkle.py:5` (docstring only): *"the recursive Merkle hashes of all antecedents."* This walks a **belief dependency graph** in the database, not a directory tree.

2. **Recursive graph traversal in the Postgres backend** — `reasons/pg.py`:
   - `_explain_recursive` (definition at line 3428, recurse call at line 3487)
   - `_trace_assumptions_recursive` (definition at line 3373, recurse call at line 3395)
   - `_trace_access_tags_recursive` (definition at line 3397, recurse call at line 3425)
   - Entry points at lines 2129, 2138, 2164, 3305

   These recurse over **antecedent/dependency edges** using a `visited` set to break cycles. They operate on a DB cursor (`cur`) plus a `node_id`, not on filesystem paths.

None of these functions accept, use, or resolve a working directory, glob, or ignore pattern.

## The `search-sources` command is a database search, not a filesystem search

- `cmd_search_sources` — `reasons/cli.py:1351`
- Registered as subcommand `"search-sources"` — `reasons/cli.py:4166`
- Subparser — `reasons/cli.py:3759-3760`:
  ```python
  p = sub.add_parser("search-sources",
                     help="Search source document chunks from an FTS5 index (no LLM)")
  p.add_argument("query", help="Search query")
  ```
- Backing implementation is `search_source_chunks(query, sources_db, top_k=10)` — `reasons/ask.py:219`.

The tests in `tests/test_search_sources.py` construct a `chunks` table and a `chunks_fts` FTS5 virtual table (`_create_fts_db`, lines 11–46) and then call `search_source_chunks("retraction", db)`. The function queries an **already-built SQLite FTS5 index** in a path the caller supplies. It does not crawl, glob, or walk any directory.

From the same tests, the CLI args consumed by `cmd_search_sources` are `query`, `db`, `top_k`, and `format` (`tests/test_search_sources.py:113-117`). The `db` argument is a **path to the pre-existing index file**, not a directory to recurse into.

## The search terms that DO have a "working directory" concept

The `include|exclude|ignore|workdir|working_dir|cwd` grep surfaced two unrelated uses:

1. **Database discovery, not file search** — `reasons/mcp_server.py:31-34`:
   ```python
   """Walk up from cwd looking for reasons.db, matching CLI behavior."""
   ...
   d = os.getcwd()
   ```
   This is a single upward walk for a specific DB file. It is not a recursive search over a directory tree, has no path/glob flags, and has no ignore semantics — the only "include" rule is "named `reasons.db`."

2. **Subprocess working directories** — `reasons/check_stale.py:211,230,241,279`:
   ```python
   cwd=str(filepath.parent),
   ```
   These set the `cwd=` for spawned commands to the parent of a file being checked. Again not a recursive search; the working directory is derived from the file's path, not from the caller.

## What the "include / ignore" flags actually are

Every `include_out` match — `reasons/mcp_server.py:59,66,71,251,257,260`, `reasons/pg.py:736,773,940,984,1830,1847`, `reasons/api.py` — is about **including retracted (`OUT`) beliefs** in a belief-network query. Example, `reasons/pg.py:773`:

```python
if not include_out and tv == "OUT":
```

That is a **belief visibility toggle**, not a filesystem include/glob filter. There is no `--include`, `--exclude`, `--ignore`, or `--glob` argument anywhere in the observations.

## Summary of the four requested dimensions

| Dimension | Answer from these observations |
|---|---|
| Working directory of "recursive search" | N/A — no recursive filesystem search exists. The only `cwd` uses are `reasons/mcp_server.py:34` (upward DB discovery) and `reasons/check_stale.py` (`cwd=filepath.parent` for subprocesses). |
| Path args | `search-sources` takes a `db` path (`tests/test_search_sources.py:113-117`), which must be an existing FTS5 file. `cmd_search_sources` expects `args.query`, `args.db`, `args.top_k`, `args.format`. |
| Glob / include flags | None found. `include_out` is a belief-visibility toggle (`reasons/pg.py:773`, etc.), not a file filter. No `--glob`, `--include`, or `--exclude` appears. |
| Ignore behavior | None found for file search. `visited` sets in `reasons/pg.py` (lines 3373, 3397, 3428) prevent re-visiting graph nodes during recursive traversal, but that is graph cycle-breaking, not filesystem ignore. |

## What is missing

To answer the original question literally, we would need one of:

- The source of a file-walking utility (any module importing `os.walk`, `glob`, or `pathlib.Path.rglob`).
- The full definition of `cmd_search_sources` (`reasons/cli.py:1351`) — the `search_sources` symbol lookup returned `count: 0`, so only `cmd_search_sources` exists and its body was not included.
- The CLI argument-parser block around `reasons/cli.py:3759` in full, to confirm exactly which path flags `cmd_search_sources` accepts.
- Any "index-sources" / "build-sources-index" command that would be the actual filesystem crawler feeding the FTS5 `chunks` table the search reads from.

## Topics to Explore

- [function] `reasons/cli.py:cmd_search_sources` — The full body will show exactly which args (`query`,`db`,`top_k`,`format`) are consumed and whether any path/glob logic exists at all.
- [function] `reasons/ask.py:search_source_chunks` — Confirms the query is FTS5-only and takes a DB path, not a directory.
- [general] `sources-index-builder` — Find the command that populates the `chunks` / `chunks_fts` tables; that is almost certainly where any real filesystem walking and ignore rules live.
- [file] `reasons/pg.py` — Read `_trace_assumptions_recursive`, `_trace_access_tags_recursive`, and `_explain_recursive` (lines ~3373–3487) to see how cycle-breaking with `visited` works for graph recursion.
- [file] `reasons/mcp_server.py` — Inspect `find_db`/`os.getcwd` at lines 31–34 to understand the only upward directory search in the codebase.

## Beliefs

- `search-sources-is-db-not-filesystem` — `cmd_search_sources` (reasons/cli.py:1351) and `search_source_chunks` (reasons/ask.py:219) query an FTS5 SQLite index; they do not walk directories.
- `no-filesystem-recursion-in-matches` — None of the recursive matches use `os.walk`, `glob.glob`, `iglob`, or `rglob`; all "recurs" hits are Merkle or dependency-graph traversal.
- `include-out-controls-belief-visibility` — `include_out` flags in reasons/pg.py (e.g. line 773) toggle inclusion of `OUT` (retracted) beliefs in results, not files.
- `recursive-traversal-is-cycle-safe-via-visited` — `_trace_assumptions_recursive` and `_trace_access_tags_recursive` use a `visited` set (reasons/pg.py:3373, 3397) that is an in-memory cycle guard, not a filesystem ignore list.
- `mcp-server-finds-db-by-walking-up-cwd` — `reasons/mcp_server.py:31-34` locates `reasons.db` by walking up from `os.getcwd()`, which is the only directory-search behavior observable here.
