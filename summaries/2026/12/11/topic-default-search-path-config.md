---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Find any `DEFAULT_SEARCH_*`, `SEARCH_PATH`, ignore-list, or `.gitignore`-style exclusion configuration that defines search roots.

## Explanation

**Short answer: there is no such configuration in the observed codebase.** No search-root constant, path, or ignore-list is defined anywhere that the search machinery reads.

### 1. `DEFAULT_SEARCH_*` constants — none exist
The `find_default_search_constants` probe (pattern `DEFAULT_SEARCH`) returned **0 matches**. There is no `DEFAULT_SEARCH_PATH`, `DEFAULT_SEARCH_ROOT`, `DEFAULT_SEARCH_DIRS`, etc.

### 2. `SEARCH_PATH` / `SEARCH_ROOT` — none exist
The `find_search_path_or_roots` probe (patterns `SEARCH_PATH|SEARCH_ROOT|search_path|search_root|search_roots`) also returned **0 matches**. There is no configured set of directories that search enumerates.

### 3. The "search" here is database-driven, not filesystem-driven
Look at how search actually works:

- `reasons/ask.py` defines **`search_source_chunks(query, sources_db, top_k=10)`**. It opens `sqlite3.connect(sources_db)` and runs a `MATCH` against the `chunks_fts` FTS5 virtual table joined to `chunks`. It **never walks a filesystem**; the "root" is whatever FTS5 DB file the caller passes in via the `sources_db` argument.
- The CLI wrapper is **`cmd_search_sources(args)`** (`reasons/cli.py`), which consumes `args.db` explicitly (see `TestSearchSourcesCli` in `tests/test_search_sources.py:118+`, which builds `args = type("Args", (), {"query": ..., "db": db, ...})()`).
- `search_source_chunks` never reads `.gitignore`, never inspects `.venv/`, `dist/`, etc., and never bails out on a "protected" path — it just queries the DB.

So the notion of "search roots" is **expressed by which DB file you point at**, not by a `DEFAULT_SEARCH_*`-style constant or ignore list.

### 4. The `.gitignore` is a red herring
`read_gitignore` shows a standard 21-line VCS ignore file (`read_gitignore` in the observations):

```
__pycache__/
*.pyc
*.egg-info/
.venv/
*.db
.pytest_cache/
dist/
build/
uv.lock
.sdlc-loop/
reviews
.code-expert/
.coverage
network.json
beliefs.md
entries/
logs/
*.log
proposed-beliefs.md
proposed-dedup.md
```

This is consumed by **git only**. Nowhere in `reasons/ask.py`, `reasons/cli.py`, or `tests/test_search_sources.py` is `.gitignore` parsed, and no parallel ignore file (e.g. `.code-expert/`, `.sdlc-loop/`) is read by the search code. The presence of `.code-expert/` and `.sdlc-loop/` in `.gitignore` should not be mistaken for a search-exclusion config — they are just untracked working directories.

### 5. The `find_ignore_or_exclusion_config` hits are all false positives
All 25 matches are unrelated to search roots:

- `reasons/export_card.py:145` — a README-style markdown string mentioning "gitignored".
- `reasons/api.py:3044,3130,3264` — docstrings for `include_out` ("exclude OUT beliefs").
- `reasons/api.py:4760,5658` — prose in the query/LLM prompt ("EXCLUDE beliefs…").
- `reasons/pg.py:1055,2257,2405` — SQL upsert clause `EXCLUDED.value`.
- `tests/**` — the word "exclude"/"excluded" appears in test *names* and comments asserting that OUT nodes or superseded beliefs are filtered from results — not a filesystem exclusion root.

None of these are configuration that defines where search looks.

### What's missing / caveats
- The observations only expose the first ~400 lines each of `reasons/ask.py` and `reasons/cli.py`. The argparse definitions for `search-sources` (and whether any command accepts a `--root`/`--dirs` flag) are not visible. However, since the *name-level* grep for `DEFAULT_SEARCH|SEARCH_PATH|SEARCH_ROOT|search_path|search_root|search_roots` returned zero hits, it is extremely unlikely that a hidden search-root config exists elsewhere.
- There is no `.gitignore`-style file (e.g. `.searchignore`, `.rmsignore`) parsed by the code; the only ignore file seen is the standard `.gitignore`.

**Bottom line:** Search roots are not modeled as configuration. The codebase treats "what to search" as "which FTS5 SQLite DB you constructed and passed in" (`sources_db` in `search_source_chunks`, `args.db` in `cmd_search_sources`). If you are looking for a knob to add/remove directories from search, you will need to add it — there is nothing to read.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — The core FTS5 retrieval function; confirm it takes `sources_db` as a parameter and never enumerates filesystem roots.
- [function] `reasons/cli.py:cmd_search_sources` — CLI wrapper that would host any hypothetical `--root`/`--exclude` flags; check the argparse definition around the `search-sources` subcommand.
- [file] `tests/test_search_sources.py` — End-to-end tests that construct a minimal FTS5 DB and pass its path in; demonstrates the "path-as-root" contract.
- [general] `sources-db-build-pipeline` — Find where `chunks_fts`/`chunks` tables (the actual "search roots" equivalent) are populated; that builder is where include/exclude decisions for source documents actually live.
- [file] `.gitignore` — Confirm it is consumed only by git and that entries like `.code-expert/`, `.sdlc-loop/`, and `logs/` are not loaded by the search code.

## Beliefs

- `search-roots-are-not-configured` — No `DEFAULT_SEARCH_*`, `SEARCH_PATH`, or `SEARCH_ROOT` constant exists anywhere in the codebase; both grep probes returned zero matches.
- `search-source-chunks-requires-sources-db` — `search_source_chunks(query, sources_db, top_k)` requires the caller to supply an FTS5 SQLite path and does not scan a filesystem.
- `gitignore-is-untouched-by-search` — `.gitignore` is a 21-line VCS ignore file; neither `reasons/ask.py` nor `reasons/cli.py` parses it to determine search scope.
- `ignore-config-grep-is-all-false-positives` — All 25 `find_ignore_or_exclusion_config` matches are docstrings, prompt prose, SQL `EXCLUDED.value`, or test names/comments — none define a filesystem exclusion root.
- `cmd-search-sources-takes-db-arg` — The `search-sources` CLI path consumes `args.db` (as shown in `TestSearchSourcesCli`) rather than a configured search root.
