---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Whether `os.path.getmtime(db_path)` is safe for cross-process cache invalidation under WAL, and what alternatives (`PRAGMA data_version`, `-wal` mtime, monotonic `updated_at`) exist.

## Short answer

`os.path.getmtime(db_path)` is **not safe under WAL** — it can validate a stale cache for an unbounded time. This repo currently gets away with it only because it never enables WAL: the repo-wide search for `journal_mode|WAL|wal` returned **zero matches**, so every connection runs in SQLite's default rollback-journal (`DELETE`) mode, where each commit writes the main file and mtime is a usable proxy for "someone changed the data." The trap is that **WAL is a persistent property of the database file**, recorded in its header. A GUI tool, an external script, or a future PR can flip a database into WAL with one `PRAGMA journal_mode=WAL;`, and the cache breaks silently — no code change, no failing test.

## How the cache works today

`_with_network` (docstring at `reasons/api.py:119`) keeps a module-level dict `_network_cache: db_path -> (mtime, network)`:

```python
mtime = os.path.getmtime(db_path)      # api.py:127 (falls back to None, api.py:129)
if cached and mtime is not None and cached[0] == mtime and not write:   # api.py:131
    # serve cached Network
...
mtime = os.path.getmtime(db_path)      # api.py:163 — after a write
_network_cache[db_path] = (mtime, self.network)                        # api.py:164
```

Two properties matter:

- **The failure direction is dangerous.** The check errs toward "cache is valid." False invalidation costs a reload; false validity serves stale data — and this is a reasoning tool (`what_if_retract`/`what_if_assert` compute consequences from the cached `Network`).
- **In-process writes are safe; all risk is external.** Writes bypass the cache (`not write`, api.py:131) and refresh it afterward (api.py:163–164). (`clear_network_cache` exists as an escape hatch but only works within one process.) Staleness therefore requires another process committing — exactly the cross-process question. And since each process has its own `_network_cache`, the *only* channel between an external writer and a cached reader is the filesystem or re-opening the database. That constraint shapes every alternative below.

## Why WAL breaks it

In WAL mode, a committing writer appends pages to `db-wal`; the main `db` file is only modified when a **checkpoint** copies WAL content back (default autocheckpoint at 1000 pages, or when the last connection closes cleanly). After an external process commits:

1. `os.path.getmtime(db_path)` (api.py:127) returns the *same* value as before the commit,
2. `cached[0] == mtime` (api.py:131) holds,
3. the stale `Network` is served — for as long as no checkpoint touches the main file. If any connection stays open (a server, an editor, a long-lived CLI session), that window is effectively **unbounded**.

One mitigating nuance: if every writer is a short-lived process (this repo's CLI pattern — open, write, exit), the last-connection-close checkpoint usually rewrites the main file and its mtime, masking the bug. So severity depends on deployment topology, which the observations can't tell us.

The deeper reason stat fails: under WAL, the database's "current state" lives in `-wal` plus the shared-memory wal-index; the main file is deliberately immutable between checkpoints. A stat of the main file reads yesterday's news. This also kills other header-peeking schemes — the file change counter (header offset 24) and `PRAGMA user_version` (offset 60) are only reflected in the main file at checkpoint, so raw header reads share mtime's blindness. Anything read *through a connection* is fine, because SQLite applies the WAL.

## How good is the current scheme even without WAL?

In rollback mode it mostly works, with warts:

- **Timestamp granularity.** Some filesystems truncate to 1s (FAT: 2s). Two writes in the same tick compare equal. The test suite betrays awareness of this: `test_external_modification_invalidates_cache` sleeps 0.05s before `os.utime` (tests/test_network_cache.py:83–99) — but 50ms doesn't cross a 1-second boundary, so that test is latently flaky on coarse filesystems, and the same hazard exists in production.
- **Float precision.** `getmtime` returns a float (`st_mtime_ns` is exact; the float is good to ~0.24µs at current epoch magnitudes — fine in practice, but there's no reason to prefer it).
- **mtime is not monotonic.** It's settable (`os.utime`, as the test uses) and unreliable across machines (clock skew on NFS).

Crucially, that test simulates an external writer by bumping mtime **in-process**. It verifies the stat call is consulted — not that a real second process's commit invalidates. Cross-process invalidation is untested, and untested precisely where it fails.

## Alternatives

### 1. `PRAGMA data_version` — semantically the correct one

Contract: the value is per-connection; it does not change for commits on *that* connection, and it increments when **any other** connection or process commits. It works in both rollback and WAL modes and is cheap. This is exactly the signal the cache wants.

The catch: comparison semantics are defined for repeated reads on the *same* connection. That means restructuring the cache entry from `(mtime, network)` to `(connection, last_data_version, network)` — a persistent read connection per cached `db_path`. Since `_network_cache` already holds a whole `Network` in memory per path, one open connection is a modest increment — but we can't size the migration because the full `_with_network` body wasn't observed: if connections are currently open-and-closed per call, this is a real architectural change. (`data_version` appears nowhere in the repo today.)

### 2. `-wal` mtime — minimal hardening of the existing design

Keep the stat approach, but also stat the sidecar:

```python
def _change_token(db_path):
    mtime = os.stat(db_path).st_mtime_ns
    try:
        wtime = os.stat(db_path + "-wal").st_mtime_ns
    except FileNotFoundError:
        wtime = -1  # WAL absent ⇒ checkpointed & deleted ⇒ main file changed anyway
    return (mtime, wtime)
```

Every WAL commit appends frames to `-wal`, so its mtime moves even when the main file's doesn't. Covers both journal modes with no connection. Still heuristic (granularity, settable timestamps), but a small diff to api.py:127/163 that closes the unbounded-staleness hole.

### 3. Monotonic `updated_at` — the repo's existing timestamps don't qualify (yet)

The codebase is full of `updated_at` — on nodes (`reasons/network.py:82, 98, 110, 165, 171, 196`), in project metadata (`reasons/metadata.py:52`, alongside `schema_version` per `metadata.py:37`), and as a Postgres column (`reasons/pg.py:34`). But as a SQLite invalidation key it has three problems:

- **Granularity:** node timestamps use `datetime.now(timezone.utc).isoformat(timespec="seconds")` (`reasons/network.py:196`) — one-second resolution, *coarser* than ext4/tmpfs mtime.
- **Coverage:** node-level `updated_at` only bumps on that node's mutation; a deletion leaves no row to update, and edge/link-only changes may touch no node's timestamp (mutation sites at `network.py:165/171` weren't observed in full). `SELECT MAX(updated_at) FROM nodes` can miss entire commit classes.
- **Persistence:** the only *observed* schema with an `updated_at` column is Postgres (`pg.py`). Whether the SQLite layer persists it is unknown — the real `reasons/storage.py` (behind the `reasons_lib/storage.py` shim) wasn't read. And a per-check `MAX()` query costs a connection anyway — at which point `data_version` is cheaper and complete.

The fixable variant: a monotonically increasing integer in the metadata table (there's already `schema_version` to piggyback on), bumped in every write transaction and read through a connection. Most work, buys less than `data_version` — unless you want the version human-visible (e.g., `reasons/export_markdown.py:27` already emits `updated_at`).

| Approach | Sees WAL commits | Needs open connection | Granularity-safe | Diff size |
|---|---|---|---|---|
| main mtime (today) | ✗ until checkpoint | no | FS-dependent | — |
| main + `-wal` mtime | ✓ | no | FS-dependent | small |
| `PRAGMA data_version` | ✓ | yes, persistent per path | ✓ | medium |
| `MAX(updated_at)` | ✓ | yes, per check | ✗ (1s) + coverage gaps | large |

## What the observations can't tell us

- **Full `_with_network`** (api.py ~115–170): connection lifecycle — everything about `data_version` feasibility hinges on it.
- **`reasons/storage.py`**: the real SQLite schema — is `updated_at` persisted? Is there a metadata table to host a version counter? Is save a full rewrite or incremental?
- **`init_db`**: whether any pragmas are issued at creation — the natural place to pin `journal_mode` or seed a counter.
- **Deployment topology**: any long-lived process holding the DB open changes the WAL staleness bound from "seconds" to "unbounded."
- Note the grep's limit: zero matches for `journal_mode|WAL|wal` proves the repo never *enables* WAL; it cannot prove databases aren't *in* WAL, since the flag persists in the file header and external tools can set it.

## Bottom line

Today: works by default-mode accident, with timestamp granularity as the residual risk. Under WAL: unsafe, silently, unboundedly. Minimal fix: stat `-wal` alongside the main file, use `st_mtime_ns`. Correct fix: `PRAGMA data_version` on a persistent read connection. Either way, add a test with a real second writer — the current one (tests/test_network_cache.py:83–99) asserts the mechanism, not the guarantee.

## Topics to Explore

- [file] `reasons/storage.py` — The real SQLite layer behind the `reasons_lib/storage.py` shim; its schema determines whether `updated_at`/metadata are queryable for invalidation and whether any pragmas are ever issued.
- [function] `reasons/api.py:_with_network` — The full cache policy (api.py:119–164); its connection lifecycle decides whether `PRAGMA data_version` can replace mtime without restructuring.
- [function] `reasons/api.py:init_db` — The database creation path; the natural chokepoint to pin `journal_mode=DELETE` or seed a monotonic version counter in the metadata table.
- [general] `wal-checkpoint-timing` — When the main file's mtime actually changes under WAL (1000-page autocheckpoint, last-connection close), which bounds real-world staleness if WAL is ever enabled.
- [general] `cross-process-invalidation-tests` — Designing tests with a genuine second writer (subprocess CLI invocation or separate connection, WAL enabled) so the invalidation guarantee is exercised, not just the stat call.

## Beliefs

- `repo-sets-no-journal-mode` — A repo-wide search for `journal_mode`/`WAL`/`wal` returns zero matches, so every SQLite database runs in the default rollback-journal mode unless an external tool flips the persistent WAL flag in its header.
- `cache-hit-requires-mtime-equality` — `_with_network` serves the cached `Network` only when the current `os.path.getmtime(db_path)` equals the stored mtime and the call is read-only (reasons/api.py:127–131), and it refreshes the entry after writes (reasons/api.py:163–164).
- `wal-mode-prevents-mtime-invalidation` — Under WAL, commits append to `db-wal` and the main file's mtime changes only at checkpoint, so the equality check at reasons/api.py:131 can validate a stale cache for as long as any connection holds the database open.
- `updated-at-collides-within-one-second` — Node timestamps are written with `isoformat(timespec="seconds")` (reasons/network.py:196), so two updates in the same UTC second are indistinguishable — coarser than filesystem mtime on ext4/tmpfs.
- `invalidation-test-omits-cross-process-writer` — `test_external_modification_invalidates_cache` (tests/test_network_cache.py:83–99) simulates external modification with in-process `os.utime` after a 0.05s sleep; no test commits from a second process or uses a WAL-mode database.
