---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Whether `Storage.save` persists `dependents` directly or recomputes them on load via `_rebuild_dependents()`; that decision determines whether drift can survive a save/load cycle.

## Whether `Storage.save` persists `dependents`

**Short answer: `save` does *not* persist `dependents`; `load` recomputes them from `justifications` by calling `network._rebuild_dependents()`. Therefore drift in the reverse index cannot survive a save/load cycle — it is silently healed on every load.**

### Evidence from `reasons/storage.py`

1. **The schema has no `dependents` column** (`reasons/storage.py`, `SCHEMA`, ~lines 23–98). The `nodes` table stores `id, text, truth_value, supporting_justification, source, source_url, source_hash, text_hash, date, metadata_json, created_at, updated_at, reviewed_at, verified_at, retracted_at` — nothing resembling a reverse-dependency set. The only edge-pertaining data is in `justifications` (`antecedents_json`, `outlist_json`, ~lines 42–50), which is the *forward* representation.

2. **`save()` never iterates over `node.dependents`** (~lines 239–380). It writes:
   - `nodes` rows per node (`INSERT INTO nodes ...`, ~lines 267–289)
   - `nodes_fts` rows (~lines 290–293)
   - `justifications` rows per justification (forward antecedents/outlist, ~lines 294–299)
   - `node_tags`, `node_sources`, `nogoods`, `network_meta`, `repos`, `propagation_log`
   
   Nowhere in the method is `dependents` read, marshalled, or inserted. Contrast with `node_tags`/`node_sources`, which *are* explicitly snapshotted and restored (lines 245–252 and 331–348) — no analogous handling exists for `dependents`.

3. **`load()` explicitly rebuilds the reverse index** after populating nodes (`reasons/storage.py`, ~lines 440–466):
   ```python
   # Build nodes directly (bypass add_node to preserve exact state)
   for row in node_rows:
       node = Node(... justifications=justifications_by_node.get(nid, []), ...)
       network.nodes[nid] = node

   # Rebuild dependent index from justifications (canonical method)
   network._rebuild_dependents()
   ```
   The comment at line 465 is decisive: the reverse index is treated as a *derived* index, reconstructed from the *persisted* forward data (`justifications.antecedents_json` / `outlist_json`).

### Consequence: drift heals on every save/load

Because nothing about `dependents` is stored, any in-memory drift — e.g., `net.nodes["a"].dependents.add("ghost")` like the tests inject — is **not** written by `save()` and is **erased** by the `_rebuild_dependents()` call in `load()`. The imported reverse index is a pure function of the justifications stored in the DB.

This is exactly what the tests assert:

- `tests/test_dependents_integrity.py::TestRebuildDependents::test_rebuild_clears_stale_entries` verifies that `_rebuild_dependents()` clears phantom entries and produces a clean network.
- `tests/test_dependents_integrity.py::TestStorageRoundTripDependents::test_round_trip_preserves_dependents` and `test_round_trip_complex_graph` do `store.save(net); loaded = store.load(); assert_clean(loaded)` and assert the loaded `dependents` match what the justifications imply (e.g. `loaded.nodes["a"].dependents == {"b", "c"}` for the diamond). They pass only because `load()` rebuilds instead of reading drifted state.
- `tests/test_dangling_dependents.py` exercises drift (`net.nodes[...].dependents.add("ghost")`) and shows propagation merely *tolerates* it at runtime (warns and skips). If that drifted network is saved and reloaded via `Storage`, the ghost entry disappears entirely — the reverse index is reconstructed solely from `justifications`.

### Nuance worth flagging

`save()` also does not call `_rebuild_dependents()` before writing, and since it never writes `dependents`, in-memory drift is simply *ignored* by `save` — it neither persists nor heals the in-memory object. Drift is only healed when a network is reconstructed via `load()` (or when some code explicitly calls `_rebuild_dependents()`). So:

- **Does drift survive a save/load cycle? No.** `load()` overwrites the (non-existent) persistence path with a fresh rebuild.
- **Is drift "prevented" by `save`? No.** `save` neither heals nor records; healing comes from `load`.

### Note on the observation gaps

The `find_rebuild_dependents` and `grep_storage_save_load_dependents` entries reported 0 matches/definitions. That snapshot is stale: the `_rebuild_dependents` invocation is plainly visible at line 466 of the read `reasons/storage.py`, and the definition and `verify_dependents` are referenced by `tests/test_dependents_integrity.py`. The actual `_rebuild_dependents` definition lives in `reasons/network.py`, which was **not** included in the observations, so I can describe its *contract* (it clears and rebuilds the reverse index from justifications) only via call-site behavior and tests, not its source.

## Topics to Explore

- [function] `reasons/network.py:_rebuild_dependents` — Read the actual implementation to confirm it clears every node's `dependents` set and repopulates it from `justifications` (antecedents + outlist); this is the sole source of the "recompute on load" invariant, and its definition file is missing from these observations.
- [file] `reasons/network.py` — The `verify_dependents()` implementation and how `_propagate` treats dangling dependents define the drift semantics that `load()` cleans up; also shows why dangling IDs are tolerated at runtime but not stored.
- [function] `reasons/storage.py:Storage.save` — Re-scan every INSERT statement to confirm no column/table records reverse-dependency edges; useful when adding new persistent fields to see the established "derived index is not persisted" pattern (compare with the `ext_tags`/`ext_sources` snapshot-restore logic).
- [file] `tests/test_dependents_integrity.py` — The `TestStorageRoundTripDependents` and `TestCorruptionAndRepair` classes are the executable spec for "drift cannot survive round-trip"; adding a test that writes a corrupted network to disk and reloads would lock in the behavior explicitly.
- [general] `derived-index-persistence-policy` — Broader pattern: which fields are canonical (`justifications.antecedents/outlist`) vs. derived (`dependents`, FTS, embeddings), and whether any other derived state in `Storage` has a similar rebuild-on-load guarantee.

## Beliefs

- `storage-save-skips-dependents` — `Storage.save` writes `nodes`, `justifications`, `node_tags`, `node_sources`, `nogoods`, `network_meta`, `repos`, and `propagation_log`, but never reads or serializes any node's `dependents` set.
- `storage-load-rebuilds-dependents` — `Storage.load` constructs a `Network`, populates `nodes` and `justifications`, then calls `network._rebuild_dependents()` (line 466) to derive the reverse index.
- `justifications-are-canonical-for-dependents` — The persisted `justifications.antecedents_json` and `justifications.outlist_json` columns are the single source of truth from which `dependents` is recomputed on load.
- `dependents-drift-cannot-survive-round-trip` — Any phantom or missing entry in `node.dependents` is discarded when the network is saved and reloaded, because `save` ignores it and `load` overwrites it via `_rebuild_dependents()`.
- `save-does-not-heal-in-memory-drift` — `Storage.save` neither persists nor repairs `dependents`; only an explicit `_rebuild_dependents()` call or a `load()` reconstructs the reverse index.
