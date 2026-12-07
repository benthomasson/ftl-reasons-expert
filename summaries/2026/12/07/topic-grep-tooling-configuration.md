---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Investigate ignore files, glob semantics, flags, and working-directory assumptions that could cause the false 0-match result.

# Investigating the false 0-match: ignore files, glob semantics, flags, and cwd

## Bottom line up front

The searches in `find_glob_and_match_usage` and `find_ignore_and_exclusion_handling` returned 472 and 286 hits respectively, but **none of them are filesystem globbing or ignore-file handling**. The "match" hits are regex over LLM Markdown output (`reasons/contradictions.py:81` `_NOGOOD_PATTERN.finditer`, `reasons/derive.py:395` `new_pattern.finditer`, `reasons/ask.py:209` `re.match` for `- **X** (IN|OUT):` lines), keyword scoring (`reasons/derive.py:158` "Filter nodes by keyword matching", `reasons/build_wiki.py:25` topic matching), and domain messages (`reasons/ask.py:341` `NO_BELIEFS_MSG`). The "skip/hidden" hits are belief-engine concepts (`hidden_count` = nodes collapsed by summaries in `reasons/compact.py:133` and `reasons/pg.py:1999`), validation skips in `reasons/derive.py:623-644`, and CLI `--skip-trust` for the Gemini binary in `reasons/llm.py:51`.

That matters because it means **the investigation cannot confirm or rule out a glob mismatch from this code alone** — this repo appears not to glob the filesystem at all. The 0-match is more plausibly attributable to (a) gitignored artifacts that were never generated, (b) a working-directory-dependent DB lookup, (c) empty/syntactically-invalid FTS queries, or (d) an *external* enumerator (the `.code-expert` tool, `git ls-files`, ripgrep, etc.) applying `.gitignore`.

---

## 1. The ignore file: which artifacts are invisible to git-aware tooling

`.gitignore` (21 lines) contains entries that are directly relevant to a "search returns nothing" symptom:

| Entry | Why it could produce 0 matches |
|---|---|
| `*.db` | Excludes `reasons.db` **and** `chunks.db`. `reasons/export_card.py:145` confirms this: *"`reasons.db` \| SQLite database (gitignored, regenerate with `reasons import-json network.json`)"*. |
| `network.json` | The source of truth that `reasons.db` is regenerated from. Also ignored. A fresh clone has **neither**. |
| `beliefs.md`, `entries/`, `logs/` | Ingestion inputs (`reasons/import_beliefs.py`, `reasons/import_agent.py`) and log output. Ignored. |
| `.code-expert/` | The tool that produced these very observations ignores its own artifact directory — relevant if it is the enumerator behind the 0-match. |
| `reviews`, `*.log`, `.coverage`, `proposed-beliefs.md`, `proposed-dedup.md` | Review/proposal outputs; ignored and thus invisible to `git ls-files`-style discovery. |

Concrete consequence: **any enumerator built on git tracking will see zero `.db` and zero `network.json` files.** If the failing search is "find the chunks database" or "find files to index" via a git-aware walk, the answer is legitimately 0. The chain would be:

> fresh clone → no `network.json` (ignored) → no `reasons.db` (ignored) → no FTS `chunks` table → `search_source_chunks` has nothing to query.

Two glob-semantics caveats worth checking if `.gitignore` *is* being interpreted somewhere:
- `reviews` has **no trailing slash**, so it matches a file *or* directory named `reviews` at any depth; `logs/` (with slash) only matches directories.
- `*.db` is depth-agnostic and will also exclude `tests/fixtures/*.db` or a `chunks.db` you created by hand.

Note also that `pyproject.toml` has **no** `[tool.setuptools.package-data]`, no `MANIFEST.in` reference, and no `include`/`exclude` globs — so nothing in the build config is hiding files. `[tool.pytest.ini_options]` only sets `testpaths = ["tests"]`.

## 2. Glob semantics: no glob library is used in this codebase

A targeted read of the matches shows `glob`, `fnmatch`, `iglob`, `rglob`, and `Path.glob` do **not** appear anywhere in `reasons/`. The only filesystem-adjacent calls are:

- `reasons/mcp_server.py:31-34` — a manual upward walk from `os.getcwd()` looking for `reasons.db`.
- `reasons/api.py:2777, 2836, 2922, 2950, 2976, 3007` — `P(db_path).resolve().parent` to derive `db_dir`.
- `reasons/import_agent.py:271, 344` — `Path(source_path).resolve().parent` stored as the repo root.
- `reasons/check_stale.py:211, 230, 241, 279` — `cwd=str(filepath.parent)` when shelling out to git.

So the classic glob gotchas (`**` vs `*`, whether `*` matches leading dots, symlink following, absolute vs relative patterns) **are not in play here**. If the 0-match comes from a glob, it comes from the *caller* of this code (a shell, an IDE task, the `.code-expert` runner), not from `reasons/`.

## 3. Flags: what the CLI actually parses

`reasons/cli.py` is a thin layer — every command forwards to `reasons.api` and takes `**_backend_kwargs(args)`. The observed portion shows `cmd_init`, `cmd_add`, `cmd_add_justification`, `cmd_remove_justification`, `cmd_retract`, `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_defeat_justification`, `cmd_defeat_with_scope`. `cmd_search_sources` is exercised in `tests/test_search_sources.py` and takes `query`, `db`, `top_k`, `format` (text/json). Flags that could silently narrow to 0:

- `--db` / `_backend_kwargs`: if a default db path is resolved from cwd and the file is absent, the failure mode depends on the code path — see §5.
- `--top-k`: caps result count; a small value cannot produce 0 on a match, so this is a weak suspect.
- `--format json`: only changes rendering (`tests/test_search_sources.py:99-110`), not matching.
- `--offset` in `reasons/mcp_server.py:68, 111` ("Number of matched results to skip"): an offset ≥ hit count legitimately yields an empty page. If an agent sets `offset` and then reports "0 matches", that is a false negative caused by pagination, not by matching.
- `--skip-trust` (`reasons/llm.py:51, 188`) is a Gemini CLI flag and unrelated to matching.

## 4. Working-directory assumptions

Two competing cwd conventions coexist:

1. **Walk-up-from-cwd** (`reasons/mcp_server.py:31-34`): the MCP server finds the DB by ascending from the process cwd, "matching CLI behavior" per its own docstring. `tests/test_mcp_server.py:35-60` patches `os.getcwd` to prove it ascends from `tmp_path/subdir` and `tmp_path`. A cwd outside the project tree (e.g., `/`, `$HOME`, or a temp dir in a subprocess) → DB not found → 0 matches.
2. **Resolve-relative-to-DB** (`reasons/api.py:2777` et al., and `tests/test_check_stale.py:48` `test_resolve_relative_to_db_dir`): relative source paths are interpreted against the database's parent directory, not the cwd. If the DB sits in a different directory than the one you `cd`'d into, relative paths resolve to the wrong tree.

`tests/test_pin_sources.py:27-49` shows git operations always pin `cwd=` explicitly, so `check_stale` is insulated; but the *search* commands are not shown to pin cwd.

## 5. Ordering hypotheses with falsifiers

Run these in order; the earliest hit explains the false 0.

1. **Cwd/first match** — is the process cwd an ancestor of `reasons.db`? Falsifier: `python -c "import os; print(os.getcwd())"` in the failing context and run `cmd_search_sources` from the repo root. If it succeeds there, the cause is §4.1.
2. **Gitignored artifacts absent** — `ls reasons.db network.json chunks.db`. If all three are missing, regenerate with `reasons import-json network.json` (the exact command named in `reasons/export_card.py:145`). This is the only hypothesis consistent with a *fresh clone*.
3. **SQLite missing vs. empty** — `tests/test_search_sources.py:113-115` asserts `test_bad_db_raises` raises `sqlite3.OperationalError` for a nonexistent file, while `test_no_results_message` asserts a clean `"No matching chunks"` for a valid DB with no rows. **This is the discriminating test**: a clean 0-match message means the DB opened fine → the problem is in the FTS query or the data, not the path. An exception means it's a path/cwd problem.
4. **FTS query semantics** — an empty query returns `[]` per `test_empty_query` (`tests/test_search_sources.py:82-85`), while a stop-word-only query still searches per `test_stop_words_fallback_still_searches` (line 87-90). So a query that is whitespace/punctuation-only yields 0 by design; a query of ordinary words yields 0 only if nothing matches in `chunks_fts`. Verify by running the same string directly against `chunks.db` (`SELECT count(*) FROM chunks_fts WHERE chunks_fts MATCH ?`).
5. **External enumerator applying `.gitignore`** — if the 0 is "found 0 files to index" rather than "found 0 rows", the enumeration happens outside `reasons/` and the `*.db`/`network.json`/`entries/` entries are the cause.

## 6. What is missing from the observations

- The body of `reasons/ask.py:search_source_chunks` — I can see how it is *tested* but not how it resolves the DB path or builds the FTS query.
- `reasons/cli.py:cmd_search_sources` and `_backend_kwargs` — the default `--db` resolution is not in the 250 lines shown.
- Any code in `reasons/` that populates `chunks.db` (the indexer). Without it, I can't tell whether empty `chunks` is an expected fresh-clone state.
- The actual failing command, its cwd, and whether it emitted a clean message or an exception. That single detail collapses the hypotheses in §5 to one.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — Verify whether it opens the DB directly, resolves a default path, and how it composes the FTS5 `MATCH` expression and stop-word fallback
- [file] `reasons/mcp_server.py` — The walk-up-from-cwd DB discovery at lines 31-34 is the most direct cwd-coupled failure path
- [file] `reasons/import_beliefs.py` — Confirms whether a missing (gitignored) `beliefs.md` / `entries/` yields 0 claims imported, which would cascade into an empty DB
- [general] `chunks-db-population-pipeline` — Find the command that builds `chunks.db`; if it does not exist as a shipped command, every fresh clone starts with an empty search index
- [general] `gitignore-vs-enumerator` — Determine whether the failing tool enumerates via `git ls-files` (which honors `.gitignore`) or via `os.walk` (which does not); the answer changes whether `*.db` matters

## Beliefs

- `gitignore-excludes-all-sqlite-databases` — `.gitignore` lists `*.db`, so `reasons.db` and `chunks.db` are never present in a fresh clone.
- `gitignore-excludes-search-inputs` — `.gitignore` lists `network.json`, `beliefs.md`, `entries/`, and `logs/`, so ingestion inputs and logs are absent from any git-derived file listing.
- `mcp-server-requires-cwd-ancestor-db` — `reasons/mcp_server.py:31-34` locates `reasons.db` by walking up from `os.getcwd()`, so a cwd outside the project tree produces no DB.
- `search-source-chunks-raises-on-missing-db` — Per `tests/test_search_sources.py:113-115`, a nonexistent DB path raises `sqlite3.OperationalError` rather than returning an empty list, distinguishing path failures from query failures.
- `empty-query-returns-empty-list` — Per `tests/test_search_sources.py:82-85`, `search_source_chunks("")` returns `[]` by design, while a stop-word-only query still dispatches a search.
- `no-filesystem-glob-in-reasons` — No `glob`, `fnmatch`, `iglob`, `rglob`, or `Path.glob` call appears in the observed matches; the "match" hits are regex over LLM output and domain keyword scoring.
