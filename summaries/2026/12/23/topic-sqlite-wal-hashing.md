---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Determine whether the test must hash `reasons.db`, `reasons.db-wal`, and `reasons.db-shm` together, or open the seed DB with `PRAGMA journal_mode=DELETE` to make a single-file hash sufficient.

# Determination

**The test should not hash the three files together. Hashing `reasons.db-shm` is never correct under any circumstances, and hashing `reasons.db-wal` is only a fallback when you can't control connection lifetime. The right move is the second option: normalize the seed DB out of WAL mode (`PRAGMA journal_mode=DELETE`, or a checkpoint + clean close), then hash `reasons.db` alone.**

The catch is that the codebase fights you on this: WAL mode is hard-coded at two call sites, so the seed DB will be a WAL database unless the test explicitly converts it.

## What the codebase pins down

Two independent connection setups force WAL mode:

- `reasons/storage.py:154` — `self.conn.execute("PRAGMA journal_mode=WAL")`, followed by `PRAGMA foreign_keys=ON` at `:155` and schema introspection (`PRAGMA table_info(nodes)` at `:166`/`:388`, `table_info(justifications)` at `:186`/`:423`)
- `reasons/api.py:5996` — a second connection also sets WAL, then introspects a `proposals` table at `:5999`

Two consequences matter for the hashing question:

1. **WAL mode is persistent.** Unlike DELETE/TRUNCATE/PERSIST (which are per-connection settings), `journal_mode=WAL` is recorded in the database header (the read/write version bytes are set to 2). Once either call site touches the seed, it *stays* a WAL database on disk, and even a read-only reopen wants to create the `-shm`/`-wal` sidecars.
2. Meanwhile, this is a greenfield decision: `hashing_in_tests` found zero `sha256|hashlib|blake2` usage in tests, `wal_shm_file_references` found zero `-wal|-shm` mentions anywhere, and `seed_db_references_in_tests` found zero `reasons.db` references in tests. Nothing in the existing suite constrains the choice — but `reasons/merkle.py` is full of `hashlib.sha256` (`compute_text_hash`, `compute_content_hash`), and that's *content-level* hashing of node text in memory, not file hashing. Don't conflate the two.

## Why hashing all three files is the wrong branch

- **`reasons.db-shm`** is the wal-index: shared-memory bookkeeping (frame hash tables, reader marks). It's derived state — delete it and SQLite rebuilds it from `-wal`; it's deleted on last connection close; its bytes contain volatile process-level data. It may not even exist at hash time. Including it adds nondeterminism and zero content signal. Never hash it.
- **`reasons.db-wal`** is genuinely load-bearing for *completeness*: pages committed since the last checkpoint live here, not in the main file. This is the trap the question is probing — **under WAL, hashing only `reasons.db` can report "unchanged" while committed writes sit in the WAL.** But the WAL is a terrible hash target: its 32-byte header carries a checkpoint-sequence counter and two salts (salt-2 is randomized on each WAL reset), so identical logical content can produce different WAL bytes across runs. A cross-run or golden comparison that includes the WAL is inherently unstable.
- The *set of files that exists* depends on connection lifecycle (sidecars exist while a connection is open, usually vanish on last close), so even the inputs to a three-file hash are nondeterministic.

## Why `PRAGMA journal_mode=DELETE` makes one file sufficient

In rollback-journal mode, all committed state lives in `reasons.db`; the `-journal` file exists only mid-transaction and is deleted on commit. With no live connection, one hash of `reasons.db` is the complete state.

You don't need to build the seed that way from scratch: `PRAGMA journal_mode=DELETE` against a WAL database performs the conversion — it checkpoints the WAL into the main file, resets the header bytes to non-WAL, and removes `-wal`/`-shm`. Precondition: it must be the only connection, and the pragma's return value must be checked (it returns `wal` if the conversion failed because another connection was open).

One asymmetry to keep in mind: DELETE is **not** persistent. The moment the app opens the seed via `reasons/storage.py:154` or `reasons/api.py:5996`, `PRAGMA journal_mode=WAL` flips it back and sidecars can reappear. "The seed is in DELETE mode" is a snapshot you establish at hash time, not an invariant.

## Practical recipe, and the conftest interaction

1. **Copy the seed into a tmpdir first.** `tests/conftest.py` states the rule in its comment block (~line 13: "A test must write into its temporary directory, never into the checkout") and enforces it: `pytest_sessionfinish` (~lines 30–41) diffs repo-root entries against `pytest_sessionstart` and fails the whole session if anything new remains. `_TOOL_ARTEFACTS` doesn't whitelist `reasons.db-wal`/`-shm`, so a leaked connection past session end fails the run with "tests left new entries in the repository root". The tmpdir copy is also required because journal-mode conversion needs write access — a checked-in read-only seed can't be converted in place (and read-only WAL opens fail outright if SQLite can't create the `-shm`).
2. Open the copy with plain `sqlite3`, run `PRAGMA journal_mode=DELETE`, verify it returned `delete`, close.
3. `hashlib.sha256` over `reasons.db` only.

If the test truly must hash while an app connection is live, the fallback is hashing `reasons.db` + `reasons.db-wal` in a fixed order — never `-shm` — and accepting the hash is a within-run change detector, not a cross-run golden value.

## What the observations don't establish

- **The `Storage` connection lifecycle is a blind spot.** `read_storage_connection_setup` searched `def connect|def open|journal|synchronous|wal` and reported 0 matches, yet `reasons/storage.py:154` provably contains "journal" — the search clearly failed to capture the constructor/close code. We can't see whether `Storage` has a `close()` or checkpoint logic, so we don't know if last-close checkpointing is guaranteed by usage rather than just by SQLite defaults.
- **Seed provenance is unknown.** Zero test references to `reasons.db` mean we don't know if it's checked in, generated by a script, or built by a fixture — i.e., whether the test can control journal mode at creation time (the cleanest option).
- **`reasons/api.py:5996-5999` may be a second database.** It introspects `proposals`, not `nodes`/`justifications` — if it targets a separate file, the hashing question multiplies.
- **The hash's purpose is unknown** (golden comparison vs. "operation didn't mutate the DB"). Both favor DELETE mode, but the immutability case makes it effectively mandatory given the WAL false-negative above.

## Topics to Explore

- [file] `reasons/storage.py` — The constructor around line 154 and any `close()`/checkpoint logic (missed by the failed `read_storage_connection_setup` search) determines whether last-close checkpointing is actually guaranteed.
- [file] `reasons/api.py` — Lines ~5990–6005 open a second WAL connection over a `proposals` schema; establish whether it targets the same `reasons.db` or a second file the test must also hash.
- [file] `tests/conftest.py` — The `pytest_sessionstart`/`pytest_sessionfinish` repo-root guard that fails the session if WAL sidecars leak into the checkout.
- [general] `sqlite-journal-mode-persistence` — Header version bytes (1 vs 2), auto-checkpoint on last close, and WAL salt/checksum semantics — the facts that decide file-hash sufficiency.
- [general] `seed-db-provenance` — Where `reasons.db` comes from (checked-in artifact vs. generated), since creation-time journal mode is the cleanest control point.

## Beliefs

- `wal-mode-is-persistent-in-db-header` — `PRAGMA journal_mode=WAL` at `reasons/storage.py:154` and `reasons/api.py:5996` persists mode 2 in the database header, so the seed remains a WAL database on disk even after every connection closes.
- `wal-commits-live-in-wal-until-checkpoint` — In WAL mode, committed writes append to `reasons.db-wal` and reach `reasons.db` only at checkpoint, so a main-file-only hash can miss committed data.
- `shm-file-is-derived-and-never-hashable` — `reasons.db-shm` is a wal-index rebuilt from `-wal` on demand and deleted on last close, so it must be excluded from any content hash.
- `delete-conversion-checkpoints-and-removes-sidecars` — `PRAGMA journal_mode=DELETE` on a WAL database (as the sole connection) checkpoints the WAL, resets the header to non-WAL, and deletes `-wal`/`-shm`, making a single-file hash complete.
- `conftest-fails-session-on-leaked-sidecars` — `tests/conftest.py`'s `pytest_sessionfinish` hook fails the session with "tests left new entries in the repository root" if `-wal`/`-shm` files persist in the checkout to session end.
