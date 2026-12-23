---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: How direct SQLite writes, in-memory `Network` state, and legacy columns are reconciled during load/save.

# How direct SQLite writes, in-memory `Network` state, and legacy data are reconciled

## The moving parts

There are three persistence/state surfaces in play:

1. **Canonical storage layer** — `reasons/storage.py`. Note that `reasons_lib/storage.py` is a 3-line `import *` shim, so all real code lives under `reasons`. The storage layer holds a long-lived connection: `self.conn = sqlite3.connect(str(self.db_path))` at `reasons/storage.py:153`.
2. **In-memory model** — a single `Network` class, defined exactly once at `reasons/network.py:17` (`reasons_lib/network.py` is likewise a shim). The API layer wraps it in a module-level cache: `_network_cache` in `reasons/api.py`, mapping `db_path → (mtime, Network)` — index 0 is the db file's mtime, index 1 the cached `Network` (confirmed by `tests/test_network_cache.py` accessing `_network_cache[db][0]` as `cached_mtime` and `[1].nodes`).
3. **Direct SQLite access** — a dozen-plus call sites that bypass the storage layer and open their own connections: `reasons/api.py` lines 51, 884, 984, 1015, 1039, 1066, 1086, 1898, 2335, 2871, 3628, 5995; `reasons/embeddings.py:267-268` (`_connect`); `reasons/ask.py:249-251` (with a `sqlite3.Row` factory).

## Load reconciliation: mtime-validated cache in `_with_network`

`tests/test_network_cache.py` pins down the contract of `_with_network(db)`:

- A first read loads from storage and populates the cache (`test_read_populates_cache`).
- Subsequent reads reuse the *same object* when the mtime matches (`test_cached_read_skips_storage` asserts `net1 is net2`) — no storage round-trip.
- If the file's mtime changes — even via an external `os.utime` touch with **no content change** — the next read bypasses the cache, reloads fresh, and stores the new mtime (`test_external_modification_invalidates_cache`).

That last point is the reconciliation mechanism for direct SQLite writes: any code writing through its own `sqlite3.connect(db_path)` bumps the file's mtime, so the next `_with_network` read automatically re-materializes a `Network` from persisted rows. Direct writers don't need to know the cache exists — the cache treats the *file*, not any API, as the source of truth.

One caveat I'd flag to any colleague: validation is by mtime only, not content hash. Two writes inside a single filesystem timestamp tick can serve a stale cached `Network`. The test's `time.sleep(0.05)` before `os.utime` is a tell that granularity is a live concern.

## Save reconciliation: fresh load, cache refresh on success, no poisoning on failure

`_with_network(db, write=True)` never trusts the cache:

- A write context always builds a **new** `Network` from storage (`test_write_loads_fresh` asserts `net1 is not net2`), so mutations start from persisted truth rather than possibly stale memory.
- On clean exit, the mutated `Network` is persisted and the cache entry is **replaced**, not merely invalidated (`test_write_updates_cache`: after `add_node("b", ...)`, `_network_cache[db][1].nodes["b"]` exists).
- If the body raises, the dirty `Network` is discarded and the pre-write cached object survives (`test_write_exception_does_not_poison_cache` — the "CORRUPTED" text never reaches the cache or the db).

Hypothetical queries (`what_if_retract`, `what_if_assert`) mutate a **copy**, leaving cache and db untouched (`test_what_if_retract_does_not_corrupt_cache`, `test_what_if_assert_does_not_corrupt_cache`). So there are three access classes: read (cached), write (fresh + repersist), hypothetical (copied). `clear_network_cache()` evicts all entries or one path (`test_clear_cache_all`, `test_clear_cache_specific_path`).

## Where "legacy" actually lives

A grep for `[Ll]egacy` returns **zero matches** — nothing in the codebase is called "legacy." The reconciliation problem appears in two implicit places instead:

**1. Legacy import paths (module level).** `reasons_lib/storage.py` and `reasons_lib/network.py` are `import *` shims over `reasons.storage` and `reasons.network`. Old and new import paths alias the same objects, so there's no state to reconcile here.

**2. Legacy defeat representation (data level).** `tests/test_migrate_defeaters.py` documents an old persistence pattern: `retract_node(reason=...)` flips a node OUT and records `retract_reason` plus an internal `_retracted` key in node **metadata** (`show_node(...)["metadata"]["retract_reason"]` — metadata, not a dedicated column, as far as the observations show). The current model represents defeat *structurally*: a dedicated defeater node wired through the outlist.

`api.migrate_retract_to_defeaters` reconciles the two representations in persisted data:

- Candidates: OUT nodes with `retract_reason` **and** a satisfied justification. Nodes that are OUT merely because their antecedent is OUT are skipped (`test_skip_unsatisfied_justification`) — that's propagation, not defeat.
- It creates a defeater node named `migrated-retraction-<node>-j<n>` (indexing the node's justifications — `j0`), tagged `defeater_type: "migrated-retraction"` and `defeats_node: <id>`, and deletes `retract_reason` / `_retracted` (`test_metadata_cleared`).
- `dry_run=True` reports candidates without a `defeater_id` and without mutating (`test_dry_run`); `node_ids` scopes the run; unknown ids land in `errors` (`test_error_on_missing_node`).
- The migration is reversible *because* the result is structural: retracting the defeater node flips the original back to IN (`test_reversibility`) — the legacy flag-in-metadata form couldn't be undone that way, which is presumably why it's being replaced.

## What the observations can't answer

Being straight about the limits:

- **`_with_network` itself is unseen.** Everything above about it is inferred from a thorough contract test, not the implementation. In particular, whether direct-SQLite writers in `api.py` also call `clear_network_cache` as a belt-and-suspenders measure, or rely purely on mtime, is unknown.
- **The schema is unseen.** `reasons/storage.py` was only sampled at the connection line (153). Whether literal legacy *columns* exist (e.g., a `retract_reason` column with a metadata fallback) versus JSON metadata keys cannot be verified — though the migration tests reading `retract_reason` from `metadata` strongly suggest the latter. `tests/test_metadata.py:187-202` opens raw connections to the db and is the fastest way to settle it.
- **Which api.py functions own which connections.** The 12+ `sqlite3.connect(db_path)` sites are just line numbers; I can't say which are read-only versus writes, or whether `retract_node` goes through the storage layer or around it.
- **Row ↔ `Network` round-tripping** (including metadata serialization) lives in `reasons/storage.py` beyond what was sampled.

---

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The load/save reconciliation core; verify the mtime check, fresh-load-on-write, and post-save cache refresh inferred from the contract tests.
- [file] `reasons/storage.py` — The canonical persistence layer; read the schema (`CREATE TABLE`), the row↔Network mapping, and where node metadata physically lives.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — The legacy retract-metadata → defeater-node migration implementation, including candidate selection and the `j<n>` justification indexing.
- [general] `mtime-granularity-risks` — Failure modes of mtime-based cache invalidation: same-tick writes, coarse filesystem timestamps, and whether any direct writer also clears the cache explicitly.
- [file] `tests/test_metadata.py` — Lines 187-202 open raw sqlite3 connections; these tests reveal whether metadata like `retract_reason` is a real column or serialized JSON, settling the "legacy columns" question.

## Beliefs

- `network-cache-validates-mtime` — `_network_cache` maps db_path to `(mtime, Network)` tuples, and read contexts reuse the cached Network only while the db file's mtime is unchanged.
- `write-context-requires-fresh-load` — `_with_network(db, write=True)` always builds a new Network from persisted state instead of reusing the cache, and refreshes the cache only after a successful save.
- `write-failure-prevents-cache-poisoning` — An exception inside a write context discards the mutated Network, so neither `_network_cache` nor the db retains partial writes.
- `direct-sqlite-writes-invalidate-cache` — Writes through standalone `sqlite3.connect(db_path)` connections (e.g., `reasons/api.py:984`, `reasons/embeddings.py:268`) reconcile with cached Networks via mtime-based invalidation on the next `_with_network` read.
- `migrate-retract-to-defeaters-replaces-legacy-metadata` — `migrate_retract_to_defeaters` converts `retract_reason`/`_retracted` metadata on OUT nodes into structural defeater nodes (tagged `defeater_type: migrated-retraction`) and deletes the legacy keys.
