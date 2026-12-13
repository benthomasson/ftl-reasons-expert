---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Clarify whether the rule is "everything lands in `reasons.db`", "no writes outside `.reasons/`", or something else — the observations don't state it.

# Storage Rule: What the Code Actually Enforces

## Short answer

Neither of the two candidate rules is stated anywhere in the observations. What the code *does* establish is a narrower convention:

> **All persistent reasoner state lives in a single SQLite database whose path is resolved at runtime. There is no `.reasons/` directory and no fixed working directory requirement.**

The phrase `.reasons/` does not appear in any observed file. The search pattern included `\.reasons`, and every match it returned was either `reasons.db` or a `REASONS_*` environment variable. So "no writes outside `.reasons/`" is contradicted by the evidence rather than merely unstated.

## Evidence for "one SQLite database, path resolved at runtime"

**The default is a bare filename, not a directory.**
- `reasons/api.py:31` — `DEFAULT_DB = "reasons.db"`
- `reasons/ask.py:383` — `def ask(question, db_path="reasons.db", ...)`
- `reasons/derive.py:647` — `def apply_proposals(valid, db_path="reasons.db")`

**Path resolution is env var, then explicit arg, then filesystem walk.** `reasons/mcp_server.py:31-36` is the clearest statement of the rule:

```python
"""Walk up from cwd looking for reasons.db, matching CLI behavior."""
if os.environ.get("REASONS_DB"):
    return os.environ["REASONS_DB"]
...
candidate = os.path.join(d, "reasons.db")
```

This is the opposite of "everything lands in one canonical location." `REASONS_DB=/path/to/reasons.db` (documented at `mcp_server.py:5,9`) lets a caller put the database anywhere the OS allows.

**Everything is one file, but that file has sidecars.** `reasons/storage.py` (`Storage.__init__`) executes `PRAGMA journal_mode=WAL`, which means SQLite creates `reasons.db-wal` and `reasons.db-shm` next to the database. So even under a strict reading, three files land on disk, not one.

**All logical tables are in that one file.** `reasons/storage.py` defines `SCHEMA` (nodes, justifications, nogoods, repos, propagation_log, network_meta, node_tags, node_sources, nodes_fts), plus `EMBEDDINGS_SCHEMA` (`node_embeddings`) and `PROPOSALS_SCHEMA` (`proposals`). No companion JSON or Markdown store is created or read by the storage layer. `reasons_lib/storage.py` is just a one-line re-export.

**`.gitignore` corroborates the ignore-by-extension, not ignore-by-directory model.** The pattern is `*.db`, not `reasons.db` and certainly not `.reasons/`. Any database filename is untracked. The same file also lists `network.json`, `beliefs.md`, `entries/`, `logs/`, `proposed-beliefs.md`, and `proposed-dedup.md`, which indicates additional write targets that are intentionally untracked but are *not* inside the database.

## Where the "everything lands in `reasons.db`" rule breaks down

1. **User-directed exports.** `reasons/export_card.py:145` documents `reasons.db` as the source, and the README lists `reasons export-markdown -o FILE` and `reasons export` (stdout or caller-chosen file). Import is the inverse direction (`import-json network.json`, `import-beliefs beliefs.md`), so those files exist as first-class artifacts between the DB and the outside world.
2. **Potential unguarded file creation.** `reasons/ask.py:234` calls `sqlite3.connect(sources_db)`. Python's `sqlite3.connect` creates an empty file if the path does not exist, so this line can produce a write outside `reasons.db` with no visible guard in the observed excerpt.
3. **`.gitignore` entries with no matching code in the observations.** `entries/`, `logs/`, `*.log`, `proposed-beliefs.md`, and `proposed-dedup.md` are ignored, but none of the 300-line excerpts of `reasons/cli.py`, `reasons/api.py`, or `reasons/storage.py` show writes to them. The proposal workflow in `reasons/derive.py` (`apply_proposals`, line 647) is a plausible owner, but its body is not in the observations.

## What the observations do not tell us

- The full contents of `reasons/cli.py` (4,468 lines, 300 shown) and `reasons/api.py` (only scattered line hits). Commands like `export-markdown`, `import-json`, `pin-lines`, and `hash-sources` are where filesystem writes would live.
- The body of `reasons/derive.py:apply_proposals` and any code that emits `proposed-*.md`.
- Whether `reasons/ask.py:234` opens `sources_db` with `mode=ro` or `uri=True`, or whether a nonexistent path is rejected before connecting.
- Whether any command creates directories (`mkdir`/`makedirs` appear in the grep pattern but no hits are shown). This matters because `export-markdown -o some/nested/file.md` would fail or implicitly depend on the parent existing.

**Conclusion:** the enforceable rule the code supports is "persistent TMS state is a single SQLite file at a caller-controlled path, defaulting to `reasons.db` in the working directory or nearest ancestor." A stricter rule ("nothing is written except inside a dedicated directory") is not implemented and is contradicted by `REASONS_DB`, by `-o FILE` exports, and by the absence of any `.reasons` path.

## Topics to Explore

- [file] `reasons/storage.py` — Full 516 lines; confirms every table and migration lives in one SQLite file and that WAL sidecars are created next to it
- [function] `reasons/api.py:init_db` — Where the default database path is resolved and whether `--force` can clobber an existing file
- [function] `reasons/ask.py:ask` — Line 234 connects to a separate `sources_db`; check whether it is opened read-only or can create a file
- [general] `proposal-workflow-write-paths` — `derive.py:apply_proposals` and the `proposed-beliefs.md` / `proposed-dedup.md` targets listed in `.gitignore` are unaccounted for in the observed code
- [file] `.gitignore` — The set of ignored paths is the best available inventory of write targets the maintainers expect the tool to produce

## Beliefs

- `storage-state-is-single-sqlite-file` — All reasoner state (nodes, justifications, nogoods, propagation_log, node_tags, node_sources, node_embeddings, proposals) is created by `SCHEMA`/`EMBEDDINGS_SCHEMA`/`PROPOSALS_SCHEMA` in `reasons/storage.py` and lives in one SQLite database file.
- `db-path-resolution-precedence` — The database path resolves as `REASONS_DB` env var first, then the explicit `db_path`/`--db` argument, then a walk up from cwd looking for `reasons.db` (`reasons/mcp_server.py:31-36`).
- `no-dot-reasons-directory-exists` — No `.reasons/` path appears in any observed file; the `\.reasons` search alternative produced zero matches.
- `wal-mode-produces-sidecar-files` — `Storage.__init__` sets `PRAGMA journal_mode=WAL`, so `-wal` and `-shm` files are written alongside any database path.
- `db-files-ignored-by-extension-not-name` — `.gitignore` ignores `*.db`, so any database filename is untracked, not just the default `reasons.db`.
