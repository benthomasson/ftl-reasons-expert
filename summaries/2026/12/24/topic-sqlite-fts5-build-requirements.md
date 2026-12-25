---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: How to verify SQLite FTS5 support and what failure looks like when missing.

# Verifying SQLite FTS5 Support and What Failure Looks Like When Missing

## TL;DR

FTS5 is an **implicit, unchecked hard dependency** of this codebase. Nothing probes for it at runtime, and when it's absent the failure is `sqlite3.OperationalError: no such module: fts5`, thrown from `Storage._init_schema` the moment any command opens a database. The grep for `no such module` across the repo returned **zero matches** — there is no handling, no version gate, no friendly error.

## Where FTS5 is required

Three distinct surfaces, all visible in the observations:

| Layer | Location | Failure without FTS5 |
|---|---|---|
| DB open (every command) | `Storage._init_schema` executes `SCHEMA`, containing `CREATE VIRTUAL TABLE IF NOT EXISTS nodes_fts USING fts5(...)` at `reasons/storage.py:78` | `no such module: fts5` at startup, before any data operation |
| Every save | `Storage.save()` runs `DROP TABLE IF EXISTS nodes_fts` then `FTS_CREATE` (`storage.py:260`; constant at `storage.py:22`) | Same error mid-write — FTS5 is a *runtime* write dependency, not just creation-time |
| Tokenizer migration | `storage.py:179–181` drops and re-creates `nodes_fts` when an old DB used a different tokenizer | Same error (though unreachable if schema init already failed) |

Plus the query paths: `reasons/api.py` search (docstrings at 3254, 3626), `reasons/ask.py:search_source_chunks` for external chunk DBs, and nine `CREATE VIRTUAL TABLE ... USING fts5` sites across four test files (`tests/test_search_sources.py:23`, `tests/test_ask.py:365/620/732/785`, `tests/test_api.py:356`, `tests/test_report_belief.py:172`).

## How to verify support

**The authoritative probe** — attempt an FTS5 create against the *same sqlite3 library Python will use*:

```bash
python3 -c "
import sqlite3
conn = sqlite3.connect(':memory:')
try:
    conn.execute('CREATE VIRTUAL TABLE probe USING fts5(x)')
    print('FTS5 OK — SQLite', sqlite3.sqlite_version)
except sqlite3.OperationalError as e:
    print('FTS5 MISSING —', e, '— SQLite', sqlite3.sqlite_version)
"
```

- Supported: `FTS5 OK — SQLite 3.x.y`
- Missing: `FTS5 MISSING — no such module: fts5 — SQLite 3.x.y`

**Three caveats a colleague should know:**

1. **Version alone is insufficient.** FTS5 landed in SQLite 3.9.0 (2015) but requires the compile-time flag `SQLITE_ENABLE_FTS5`. Check `PRAGMA compile_options` and look for `ENABLE_FTS5` — and note that `ENABLE_FTS3`/`ENABLE_FTS4` do *not* satisfy this codebase; the error will still name `fts5`.
2. **The `sqlite3` CLI binary is not authoritative.** Python's `sqlite3` module links whatever library it was built against (bundled on python.org installers, system `libsqlite3` on many Linux distros). Your CLI having FTS5 proves nothing about Python's build.
3. **This app needs only FTS5 itself.** The tokenizer string `'porter unicode61'` (`storage.py:21`) names two tokenizers compiled into FTS5 core — no auxiliary tokenizer modules.

**Fastest in-repo check:** `pytest tests/test_search_sources.py::TestSearchSourceChunks::test_basic_search`. The `_create_fts_db` fixture (`tests/test_search_sources.py:23`) creates a bare fts5 table with no Storage layer around it — a clean isolation of the dependency. On a machine without FTS5 it errors *in setup* with the module error, not as a failed assertion.

## What failure looks like

**The exception:** `sqlite3.OperationalError: no such module: fts5`.

**The traceback shape** — every DB-touching CLI command dies at startup:

```
Traceback (most recent call last):
  File "reasons/cli.py", ...
  File "reasons/storage.py", line ~158, in _init_schema
    self.conn.executescript(SCHEMA)
sqlite3.OperationalError: no such module: fts5
```

**A subtle artifact: partially-initialized database files.** `executescript` commits any pending transaction first, then runs statements in autocommit — it does not wrap the script in a transaction. `nodes_fts` sits at `storage.py:78`, in the *middle* of `SCHEMA`: after `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, but before `node_tags`, `node_sources`. So a failed init leaves a `.db` file where those first six tables exist and committed durably, while everything from `nodes_fts` onward — including `node_embeddings`, whose schema script runs after — was never created. The file *looks* initialized, which can mislead whoever debugs next. (A subsequent run on a fixed environment self-heals thanks to `IF NOT EXISTS`.)

**Test suite:** all four fixture-building test modules (`test_search_sources.py`, `test_ask.py`, `test_api.py`, `test_report_belief.py`) error at setup across their fixtures — module-level errors, not assertion failures.

**The substring fallback is not a safety net.** `reasons/api.py` documents "Falls back to substring matching if FTS5 table is not available" (`api.py:3254`, comment at `3296`) — but per those docstrings, that covers a missing/empty FTS *table* at query time. A missing *module* fails earlier, at Storage construction, so normal flows never reach the fallback. And on the external-DB path, `tests/test_search_sources.py::test_bad_db_raises` (`pytest.raises(sqlite3.OperationalError)`) shows `search_source_chunks` deliberately lets `OperationalError` propagate to the caller — the `search-sources` CLI surfaces a raw traceback too.

## Gaps in the observations

- The **implementation** of api.py's fallback isn't visible — only docstrings/comments (3249–3296, 3626–3630). Whether it catches broad `OperationalError` (which could mask missing FTS5 on read-only paths against pre-existing DBs) or narrowly handles missing-table/empty-result cases cannot be confirmed.
- The **body of `search_source_chunks`** (`ask.py` ~235–280) isn't shown; the test proves `OperationalError` escapes but not the internal try/except structure.
- The grep for `sqlite_version|sqlite3\.` returned 0 matches **even though storage.py visibly contains `sqlite3.connect(...)`** — that result is unreliable (likely a regex-escaping artifact). The full `storage.py` read confirms no version gating there, but other files are unverified by direct reading.

## Topics to Explore

- [function] `reasons/ask.py:search_source_chunks` — See how the external rag_fts.db is opened and queried, and determine which sqlite3 exceptions are caught versus propagated to the search-sources CLI (tests only prove OperationalError escapes).
- [file] `reasons/api.py` — Read the search implementation around lines 3249–3300 and 3626+ to learn whether the substring fallback catches broad OperationalError (potentially masking missing FTS5) or only missing-table/empty-result cases.
- [file] `reasons/storage.py` — Trace the full `_init_schema` migration chain (tokenizer migration at 179–181, save() drop/recreate at 260) to enumerate every path that re-instantiates FTS5.
- [general] `sqlite-fts5-build-provenance` — How python.org bundled builds vs. distro-linked libsqlite3 vs. Alpine differ in FTS5 enablement, and how to determine which SQLite library your Python actually links.
- [general] `executescript-transaction-semantics` — Why executescript autocommits per statement, and what partially-initialized DB files imply for retry and recovery logic.

## Beliefs

- `storage-init-requires-fts5` — `Storage.__init__` always executes `SCHEMA`, whose `nodes_fts` create (`storage.py:78`) makes FTS5 a hard startup dependency: on an FTS5-less build, every DB-opening command fails with `sqlite3.OperationalError: no such module: fts5` before any data operation.
- `storage-save-recreates-nodes-fts` — `Storage.save()` drops and recreates `nodes_fts` via `FTS_CREATE` (`storage.py:260`) on every save, so FTS5 is required at write time, not just schema-creation time.
- `fts5-tokenizers-are-builtin` — The `'porter unicode61'` tokenizer (`storage.py:21`) names only tokenizers compiled into FTS5 core, so a build with `ENABLE_FTS5` fully satisfies the index's requirements — `ENABLE_FTS3`/`FTS4` is not a substitute.
- `missing-fts5-failure-is-unhandled` — The codebase contains zero `no such module` handling and no SQLite version gating, so a missing FTS5 module surfaces as a raw OperationalError traceback from `Storage._init_schema` rather than a friendly error.
- `fts5-init-failure-leaves-partial-schema` — Because `executescript` runs statements in autocommit, a failed `_init_schema` on an FTS5-less build durably commits the six tables declared before `nodes_fts` (nodes, justifications, nogoods, repos, propagation_log, network_meta) while `nodes_fts`, `node_tags`, `node_sources`, and `node_embeddings` are never created.
