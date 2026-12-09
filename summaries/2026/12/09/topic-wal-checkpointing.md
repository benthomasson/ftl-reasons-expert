---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Understand WAL checkpoint timing to see why hashing only the `.db` file misses recent commits and what including `-wal` buys you.

# WAL Checkpoint Timing and Why File Hashing Misses Recent Commits

## The setup: this codebase runs SQLite in WAL mode

Two places in the observed code switch the connection to write‑ahead‑logging:

- `reasons/storage.py:154` — `self.conn.execute("PRAGMA journal_mode=WAL")` (the `Storage` class used by `store.save(net)` in `tests/test_merkle.py`)
- `reasons/api.py:5994` — same pragma in the API layer, so anything that goes through `api.add_node`, `api.add_justification`, `api.retract_node`, etc., is writing into a WAL‑mode database.

Everything downstream of that — including the integrity tests in `tests/test_merkle.py` and the commands exposed via `reasons/mcp_server.py` — is reading/writing through that connection.

## What WAL mode actually changes on disk

In rollback‑journal mode (`DELETE`/`TRUNCATE`), a committed transaction is (roughly) visible in `reason.db` as soon as `COMMIT` returns. In WAL mode:

1. `COMMIT` **appends framed pages to `reasons.db-wal`** and updates the WAL header. It does **not** write to `reasons.db` itself.
2. Readers see the merge of `reasons.db` + `reasons.db-wal` because SQLite walks the WAL index (`reasons.db-shm`).
3. Pages only land inside `reasons.db` when a **checkpoint** runs.

So immediately after `api.add_node(...)` returns, or after `store.save(net)` in `tests/test_merkle.py::test_content_hash_incorporates_antecedents`, the new bytes live in `reasons.db-wal`. `reasons.db` is still the old pre‑commit snapshot.

## When does a checkpoint actually happen?

Default behavior in SQLite:

- **Automatic**, once the WAL exceeds roughly 1000 pages (about 4 MB with default page size), decided per‑connection.
- **On clean shutdown of the last connection** — `sqlite3_close_v2` will attempt a passive checkpoint. That is why `Storage.close()` matters (see `store.close()` in the tests).
- **`PRAGMA wal_checkpoint(...)`** — explicit, from `PASSIVE` (no truncate) up to `TRUNCATE` (reset WAL to zero).
- It is **not** triggered per transaction, and it is **not** triggered by `COMMIT`.

That is the crucial timing detail: after a commit, there is a window of arbitrary length during which `reasons.db` on disk is stale even though the database "contains" the new rows from any reader's perspective.

## Why hashing only `reasons.db` misses recent commits

The hashing primitives visible in the codebase are pure file-byte hashers:

- `reasons/check_stale.py:23-25`
  ```python
  def hash_file(path: Path) -> str:
      return hashlib.sha256(path.read_bytes()).hexdigest()
  ```
- `reasons/build_wiki.py:423-425`
  ```python
  def _file_hash(path):
      with open(path, "rb") as f:
          return _sha256(f.read())
  ```

`path.read_bytes()` is a raw `open(2)` — it does **not** go through SQLite. It has no idea that `reasons.db-wal` exists. So:

1. `api.add_node("p1", "Safety is established", db_path=...)` returns after `COMMIT`.
2. New pages are in `reasons.db-wal`; `reasons.db` is unchanged.
3. `hash_file(Path("reasons.db"))` hashes the **old** snapshot.
4. A follow‑up commit adds another node — same effect, same stale hash as before if no checkpoint ran in between.

The failure mode is not "the hash is wrong for the current state". It's worse: **the hash is identical for two states that differ in commits.** You will report "no drift" when there is drift, and you will report "stale source" incorrectly once you compare across a checkpoint boundary (the hash flips at an unpredictable moment when 1000 pages fill up or a connection closes).

Note the codebase already works around this in one place: `reasons/merkle.py` (`compute_text_hash`, `compute_merkle_hash`, `compute_content_hash`, and every test in `tests/test_merkle.py` that calls `api.check_integrity`) hashes the **logical content**, read through the connection. A connection naturally sees `db + wal`, so those hashes are WAL‑checkpoint‑independent. The integrity subsystem is safe. Any *file‑hash* of `reasons.db` in a build manifest or staleness check is not.

Caveat on the observations: I do not see a hash of `reasons.db` itself. `check_stale.hash_file` is applied to **source files** (`node.source_hash = hash_file(path)` at `check_stale.py:125`, `hash_file(path)` at `:286` and `:340`), and `build_wiki._file_hash` is applied to wiki output artifacts (`:515`, compared against the manifest at `:489-490`). If `reasons.db` is being hashed somewhere for snapshotting, that call site is not in the observations and should be located.

## What including `reasons.db-wal` buys you

Hashing `db` **and** `db-wal` closes the checkpoint window:

- Every committed transaction that hasn't been checkpointed is captured in `-wal` bytes.
- A snapshot taken immediately after commits produces a different digest than one taken before.
- You no longer depend on whether `checkpoint` happened to fire between two reads.

The cost, and why naive `-wal` hashing is fragile:

1. **WAL is not canonical.** Two databases with identical committed rows can have completely different `-wal` bytes — different frame alignments, different checkpoint history, different connection counts. Digest equality no longer implies content equality.
2. **Uncommitted frames live in the WAL during a transaction.** If you hash mid‑commit, you can hash bytes that will be discarded on rollback/crash recovery. You must serialize or checkpoint before hashing.
3. **The WAL file is transient.** A checkpoint can truncate it, delete it, or reset its header. `-wal` can go from N bytes to 0 with no logical change. Digest instability works in both directions.
4. **`-shm` should be excluded.** It's a memory-mapped index, not durable state, and it changes for reasons unrelated to commit content.
5. **Ordering matters.** `sha256(db || wal)` is only meaningful if you take a consistent snapshot of both files. Without a `PRAGMA wal_checkpoint` or a transaction-level lock, a concurrent writer can interleave.

Practical recipe:

- **Preferred:** `PRAGMA wal_checkpoint(TRUNCATE)` (or a `BEGIN IMMEDIATE` around the hash) before hashing `reasons.db` only — yields a single canonical file, matching what existing file hashers such as `hash_file` and `_file_hash` already expect.
- **Alternative:** `VACUUM INTO 'snapshot.db'` then hash `snapshot.db` — produces a clean, checkpoint-free copy.
- **Better for integrity:** hash at the content layer, exactly as `reasons/merkle.py` does, over a connection — no WAL concerns at all.
- **Avoid:** hashing `db || wal || shm` as your canonical identity.

## How this maps onto this codebase

| Concern | Where | Effect |
|---|---|---|
| WAL is enabled | `reasons/storage.py:154`, `reasons/api.py:5994` | All writes go through `-wal` until checkpoint |
| Byte hasher (single file) | `check_stale.py:23` `hash_file` | Misses `-wal`; currently applied to source files, not the DB |
| Byte hasher (single file) | `build_wiki.py:423` `_file_hash` | Misses `-wal`; currently applied to wiki artifacts |
| Content hasher (WAL-immune) | `merkle.py` via `api.check_integrity` | Reads through connection, sees `db + wal` merged |
| Explicit checkpoint | **Not observed** | No `PRAGMA wal_checkpoint` call sites found |
| `-wal` hashing | **Not observed** | No code path found that reads `*.db-wal` |

The design implication is clear: the integrity story in `reasons/merkle.py` is checkpoint‑agnostic because it works above SQLite. Any *file‑level* snapshot of `reasons.db` must either checkpoint first or include `-wal` (accepting canonicalization issues). Mixing the two — content hashes for integrity, raw file hashes for staleness — is where the "hash only `.db`" bug lives: the two hash meanings are not comparable.

## Topics to Explore

- [file] `reasons/storage.py` — Confirms whether `Storage.close()`/`save()` issue any checkpoint; this is where a `PRAGMA wal_checkpoint(TRUNCATE)` would naturally live.
- [function] `reasons/api.py:init_db` — Is the `journal_mode=WAL` at line 5994 inside `init_db`? Check whether any init/close path forces a checkpoint, and whether `-wal`/`-shm` cleanup is handled.
- [general] `db-file-hash-call-sites` — Grep for `hash_file(...)`/`_file_hash(...)`/`read_bytes()` targeting `reasons.db` specifically, to see whether any snapshot/build/staleness path is actually hashing the database bytes.
- [function] `reasons/merkle.py:compute_merkle_hash` — Reference implementation for WAL-immune content hashing; the alternative to file hashing worth standardizing on.
- [general] `wal-checkpoint-strategy` — Decide between (a) `PRAGMA wal_checkpoint(TRUNCATE)` before hashing, (b) `VACUUM INTO` snapshots, or (c) content-level hashes; each has different failure modes and neither `-wal` nor `-shm` can be treated as canonical on their own.

## Beliefs

- `wal-mode-is-enforced` — Both `reasons/storage.py:154` and `reasons/api.py:5994` set `PRAGMA journal_mode=WAL`, so every write through `Storage.save` or the `api.add_*` helpers goes through `reasons.db-wal` before reaching `reasons.db`.
- `commits-do-not-write-to-db-file` — A `COMMIT` in WAL mode appends to `-wal` rather than modifying `reasons.db`, so `Path("reasons.db").read_bytes()` returns a pre-commit snapshot until a checkpoint runs.
- `file-bytes-hashing-ignores-wal` — `check_stale.hash_file` (`reasons/check_stale.py:23`) and `build_wiki._file_hash` (`reasons/build_wiki.py:423`) read a single path via `read_bytes()`/`f.read()`, so they never see `-wal` bytes and their digests are identical across committed-but-uncheckpointed states.
- `merkle-hashing-is-wal-agnostic` — Content hashes in `reasons/merkle.py` (`compute_text_hash`, `compute_merkle_hash`, `compute_content_hash`) are computed from logical node text read through the SQLite connection, so they correctly reflect recent commits regardless of checkpoint timing.
- `no-explicit-checkpoint-in-observations` — No `PRAGMA wal_checkpoint` call site and no code hashing `*.db-wal` appears in the gathered observations; whether a checkpoint is forced before any DB snapshot is unverified.
- `source-files-are-the-current-hash-target` — In the observed code, `hash_file` is applied to referenced source documents (`check_stale.py:125, 286, 340`) and `_file_hash` to wiki artifacts (`build_wiki.py:515`), not to `reasons.db` itself; the location that hashes the DB file, if any, is not in the observations.
