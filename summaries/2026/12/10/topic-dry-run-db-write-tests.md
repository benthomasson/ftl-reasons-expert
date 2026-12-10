---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Add tests that hash or mock the DB file before/after `dry_run=True` calls to prove no writes occur, not just that selected mutation functions are not called.

## What this task is really asking for

The goal is to **prove absence of writes at the filesystem level**, not at the call-graph level. The current test suite cannot do that yet, and the observations make the gap concrete:

- `dry_run_tests`: **0 matches** in `tests/` — `dry_run` is not referenced by a single test.
- `existing_dry_run_test_patterns`: **0 matches** for `assert_not_called` / `patch(...write...)` — so even the weaker "mutation function was not called" style does not exist today.
- `db_file_hash_or_mock_assertions`: **0 matches** for `sha256|md5|hashlib|read_bytes|filecmp|st_mtime|st_size|mock.*open|patch.*open` — nothing in the repo hashes or intercepts file I/O.
- `tests/conftest.py` only ships a `pg_api` fixture gated on `DATABASE_URL`; there is **no SQLite fixture**.

So you are starting from zero on both axes. The instruction is to make the *stronger* assertion first, because the weaker one is provably insufficient in this codebase.

## Why "selected mutation functions were not called" is not enough here

`dry_run` in this repo is enforced by a **spread of guarded branches**, not a single choke point. Counting from `dry_run_usage`:

- `reasons/repair.py` — guards at lines **344, 437, 455, 464, 476, 597**, plus helper parameters at **301, 361, 430, 497**.
- `reasons/api.py` — guards at lines **1674, 1718, 1786, 4339, 4436, 4669, 4969**, plus call-limit defaults at **1623, 1728, 4209, 4607, 4884**.

A test that patches, say, `add_node` and asserts it is not called covers **one** of roughly a dozen branches. A write can still leak through:

1. `_with_network(db_path, write=not dry_run)` is invoked at **api.py:1634** and **api.py:4246**. If a code path forgets to pass `dry_run` down, the network opens in write mode even though the public entry point advertised `dry_run=True`.
2. Migration/meta side effects — see `if not dry_run and migrated:` at **api.py:1718** and `if not dry_run and results:` at **api.py:4969**; these are easy to miss when only spying on a few functions.
3. `dry_run` booleans are threaded through helper signatures (`reasons/repair.py:301`, `:430`), so a caller can silently flip the flag.
4. Defaults differ across functions — `dry_run: bool = True` at **api.py:1623** and **:1728**, but `dry_run: bool = False` at **api.py:4209**, **:4607**, **:4884**, and `reasons/repair.py:361` / `:497`. A regression could change a default from `True` to `False` and mutation-spy tests on a single function would still pass.

Hashing the DB file before and after any `dry_run=True` call is the only check that closes all of those independently of the call graph.

## What the codebase actually gives you to work with

- **A single structural gate:** `_with_network(db_path, write=not dry_run)` at **reasons/api.py:1634** and **:4246**. Asserting that `write=False` on this context manager, *in combination with* a byte-stable DB file, is the strongest contract you can write for the `api.py` paths.
- **Guards only, no gate:** `reasons/repair.py` (guards at 344/437/455/464/476/597) does not appear in the observations as routing through `_with_network`. For those paths, file bytes are the *only* meaningful proof.
- **Pervasive relative default `db_path="reasons.db"`:** `reasons/ask.py:383`, `reasons/derive.py:647`, plus `mcp_server.py` discovery around line 36. Any new test must pass `db_path=tmp_path / "test.db"` explicitly. Otherwise the test would mutate the checkout — which the `pytest_sessionfinish` hook in `conftest.py` only detects for **new** root entries, not in-place writes to an existing `reasons.db`.
- **The existing sentinel is insufficient by design:** `pytest_sessionfinish` compares root directory entries — it will not catch a `dry_run=True` call that flips bytes in an existing DB. That is precisely the class of bug this task is meant to catch.

## What is missing (be explicit with the reviewer)

- The **body of `_with_network`** is not in the observations. You need to read it to know whether `write=False` uses `mode=ro` on the URI, opens a normal connection and skips `commit()`, or opens and simply never mutates. That determines whether `.db-wal` / `.db-shm` sidecars can appear during a `dry_run=True` call.
- There is **no SQLite fixture** in `tests/conftest.py` (only `pg_api`). You will need to seed a temp DB (e.g. call the existing `init_db` / import path against `tmp_path`) before hashing.
- `reasons/repair.py` has no visible connection helper in the observations. Check whether it calls `sqlite3.connect(db_path)` directly (the grep in `db_connection_and_path_logic` shows `sqlite3.connect` at `reasons/ask.py:234` but not in `repair.py`). If it does, you can additionally patch `sqlite3.connect` and assert the connection string is `file:...?mode=ro` or the path is only consulted read-only.

## The test shape this unlocks

For each `dry_run=True` entry point (at minimum `api.py` functions at 1623/1728/4209/4607/4884 and `repair.py` at 361/497):

1. **Set up** a temp DB under `tmp_path`, seeded via the project's own `init_db` path, with `db_path=` passed explicitly.
2. **Snapshot** `sha256(db.read_bytes())`, plus `st_mtime_ns` and `st_size`, plus the hashes of any sidecar files (`db-wal`, `db-shm`) if they exist.
3. **Call** the entry point with `dry_run=True` (and `db_path=<tmp>` — never the default).
4. **Recompute** the same fingerprints and assert equality for every file in the triplet. This is what catches a regression at e.g. `api.py:1634` where someone accidentally passed `write=True`.
5. **Positive control:** call the same function with `dry_run=False` and assert the hash *does* change. A dry-run test that passes for a function that also never writes in the non-dry-run case is vacuous.
6. **Optional structural check** for `_with_network`: `patch.object(..., wraps=...)` and assert `write is False` for every `dry_run=True` call. This is the model-level check that complements the file-bytes check.

Never open the test DB in `:memory:` — the whole point is to hash a real file.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Read the implementation to confirm whether `write=False` uses `file:...?mode=ro`, skips `commit()`, or both; this decides whether `.db-wal`/`.db-shm` sidecars can change during `dry_run=True` and therefore whether the hash comparison must include them.
- [file] `reasons/repair.py` — Trace the `dry_run` flags at lines 344, 437, 455, 464, 476, 597 and identify which connection helper they route through; repair does not appear to use `_with_network`, so file-byte hashing is the only cover.
- [file] `reasons/api.py` — Inspect the `dry_run` entry points at 1623, 1728, 4209, 4607, 4884 to confirm the argument is threaded to `_with_network(write=not dry_run)` in every path (only 1634 and 4246 are visible).
- [general] `sqlite-wal-hashing` — Determine whether the test must hash `reasons.db`, `reasons.db-wal`, and `reasons.db-shm` together, or open the seed DB with `PRAGMA journal_mode=DELETE` to make a single-file hash sufficient.
- [general] `tmp-path-parameterization` — Design a pytest fixture that copies a seeded DB into `tmp_path` per test so the same hash/assert harness can be applied uniformly to every `dry_run` entry point without cross-test contamination from relative `reasons.db` defaults.

## Beliefs

- `_with_network-receives-write-flag` — `reasons/api.py:1634` and `reasons/api.py:4246` open the network context manager with `write=not dry_run`, making `_with_network` the single structural gate for `api.py` dry-run calls.
- `dry-run-is-enforced-by-scattered-guards` — The codebase enforces `dry_run` through at least ten separate `if not dry_run:` branches in `reasons/repair.py` (344, 437, 455, 464, 476, 597) and `reasons/api.py` (1674, 1718, 1786, 4339, 4436, 4969) rather than a single choke point.
- `no-existing-dry-run-tests` — The test suite contains zero references to `dry_run` and zero hash/file-assertion helpers, so this task is net-new coverage rather than an extension.
- `default-db-path-is-relative` — Several public entry points (`reasons/ask.py:383`, `reasons/derive.py:647`) default `db_path="reasons.db"`, so any new dry-run test must pass `db_path=tmp_path/...` explicitly to avoid writing to the checkout.
- `conftest-detects-new-root-entries-only` — The `pytest_sessionfinish` guard in `tests/conftest.py` only flags *new* entries in the repo root and will not detect in-place byte changes to an existing `reasons.db`.
- `dry-run-defaults-differ-by-function` — `dry_run` defaults to `True` at `reasons/api.py:1623` / `:1728` and to `False` at `reasons/api.py:4209` / `:4607` / `:4884` and `reasons/repair.py:361` / `:497`, so a regression in the default value is a real risk the file-hash test should be run against all six entry points.
