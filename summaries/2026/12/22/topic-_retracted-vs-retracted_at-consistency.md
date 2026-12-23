---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Search `reasons/*.py` for writes to `metadata["_retracted"]` and `retracted_at` to enumerate every point where the two could drift out of sync.

# Enumerating `_retracted` / `retracted_at` drift points

**Bottom line: the requested enumeration cannot be completed from these observations.** Half the evidence is provably wrong (the greps), and the files that would contain the actual retraction *writes* were never read. What we *can* do is establish the dual-channel storage design that makes drift structurally possible, and pin down the drift-relevant points inside `reasons/storage.py` — the only substantive file we got.

(Line numbers below are 0-indexed against the returned content and approximate where counting is ambiguous.)

## 1. The grep evidence refutes itself — discard it

All three greps report zero matches: `"retract"` in `reasons/*.py` (×2) and `"retracted_at"` in tests (×1). Yet the read of `reasons/storage.py` contains **at least six** literal occurrences: the `nodes` schema column (~line 39), the migration tuple (~line 167), the `'retract'` value in the proposals `CHECK` constraint (~line 120), the `save()` INSERT column list (~line 269), the `node.retracted_at` bind value (~line 286), and the `load()` SELECT (~line 396).

A search that misses a file we can see in full cannot support any "there are no other writes" conclusion. Most likely the glob `reasons/*.py` was treated literally or the search ran from the wrong directory. **The zero-match results must be thrown out and re-run recursively over the real package path**, with storage.py's known hits as a sanity check.

One caveat worth preserving: within the observed 400 lines of storage.py, **no `_retracted` key appears at all**. The only metadata keys touched are `access_tags`, `tags`, `source_type`, `pinned_sha`, and `pinned_lines`. So either `metadata["_retracted"]` is written in files we haven't seen, or it doesn't exist in this codebase and the two-channel premise is stale. The broken greps can't tell us which.

## 2. What the observations do establish: two parallel channels per node

| Channel | In memory | In SQLite | Evidence |
|---|---|---|---|
| Dedicated timestamp | `node.retracted_at` | `nodes.retracted_at` column | schema ~line 39; `save()` ~lines 266–286; `load()` SELECT ~line 396 |
| Opaque metadata blob | `node.metadata` dict (where `_retracted` would live) | `nodes.metadata_json` JSON string | `save()` ~line 281: `json.dumps(node.metadata)` |

`Node` comes from the package root (`from . import Node, Justification, Nogood`, storage.py ~line 11), so it carries `retracted_at` and `metadata` as **independent attributes**. Drift is therefore possible at every site that writes one attribute without the other — and storage round-trips both without validation.

`reasons/metadata.py` is a red herring for this question: `build_meta()` (~lines 23–56) produces **network-level** export metadata only (`schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`). It never touches retraction state and is not a write site for either channel.

## 3. Drift-relevant points visible in the observed code

**(a) `_init_schema()` migration — drift-creating, one-time (~lines 164–169).** Legacy databases get `ALTER TABLE nodes ADD COLUMN retracted_at TEXT DEFAULT ''` with **no backfill from `metadata_json`**. If older rows recorded retraction only in the metadata blob, they now read `retracted_at = ''` while the blob still says retracted.

**(b) `save()` — drift-preserving (~lines 238–298).** Writes both channels verbatim from the same `Node` object, in one transaction, with no `_retracted ⟺ retracted_at` invariant check. Note the clear-and-rewrite strategy (`DELETE FROM nodes` etc. at ~lines 253–263 before reinsertion): in-memory drift becomes durable drift on every save. There's no *transactional* drift here — both values land atomically — only semantic drift.

**(c) `load()` — unknown, truncated (~line 381 onward).** The SELECT pulls `retracted_at` alongside `metadata_json`, but the read cut off mid-statement at line 399 of 516. The `Node` reconstruction — the one place that *could* reconcile the channels — plus the legacy `else` branch for databases without timestamp columns are both unseen. Whether migration drift survives a load/save round-trip depends entirely on that tail.

**(d) The proposals subsystem — inferred write site (~lines 117–141).** `PROPOSALS_SCHEMA` allows `action IN ('retract','supersede','add','nogood')` with `snapshot_json`/`result_json`. Two red flags: (1) the observed `_init_schema()` executes only `SCHEMA` and `EMBEDDINGS_SCHEMA` (~lines 161–162) — it never runs `PROPOSALS_SCHEMA`, so proposal table creation *and* the accept/apply logic live elsewhere; (2) an apply path for an accepted 'retract' proposal is exactly the kind of code that sets `retracted_at = now` while forgetting `metadata["_retracted"]` (or vice versa).

**(e) Referenced-but-unseen files.** The header comment cites `api._fts_search` (~lines 16–19), confirming `reasons/api.py` exists — the CLI `retract` command almost certainly lives there. `from .network import Network` (~line 13) plus the docstring's "propagation cascades are atomic" suggest `reasons/network.py` may cascade retraction to dependent nodes — each cascade write is another potential drift point.

## 4. What's missing to finish the enumeration

1. **Corrected greps** for `retract|_retracted|retracted_at` across the actual package tree (and tests — that 0-count is equally suspect).
2. `reasons/__init__.py` (or wherever `Node` is defined): field declarations, defaults, any `retract()` method or syncing property.
3. `reasons/api.py`: the `retract` command path.
4. `reasons/storage.py` lines 400–516: rest of `load()`, and wherever `PROPOSALS_SCHEMA` gets executed.
5. `reasons/network.py`: propagation/cascade logic.
6. JSON/markdown exporters, which consume node metadata and could *surface* drift even if they don't create it.

---

## Topics to Explore

- [function] `reasons/storage.py:load` — The unseen tail (lines ~400–516) reconstructs Node objects from `retracted_at` and `metadata_json`; whether it reconciles the two channels determines if migration-induced drift survives a round-trip.
- [file] `reasons/__init__.py` — Defines or re-exports `Node` (imported by storage.py as `from . import Node`); the place to check whether `retracted_at` and `metadata["_retracted"]` are declared together and whether any method keeps them in sync.
- [file] `reasons/api.py` — The CLI surface (storage.py's FTS comment references `api._fts_search`); likely home of the `retract` command that writes retraction state.
- [general] `proposal-apply-path` — `PROPOSALS_SCHEMA` (storage.py ~lines 117–141) permits `action='retract'` with snapshot/result JSON, yet nothing in the observed code executes that schema or applies proposals; the accept/apply logic is a prime drift site.
- [file] `reasons/network.py` — The `Network` class and its atomic propagation cascades; retraction cascading to dependent nodes would multiply the number of write sites that must keep both channels aligned.

## Beliefs

- `storage-save-persists-both-retraction-channels-independently` — `Storage.save()` writes `json.dumps(node.metadata)` into `metadata_json` and `node.retracted_at` into the `retracted_at` column from the same Node object, with no check that the two agree.
- `retracted-at-migration-lacks-backfill` — `_init_schema()` adds `retracted_at TEXT DEFAULT ''` to legacy databases via ALTER TABLE and never backfills it from `metadata_json`, so pre-migration retractions surface as empty strings.
- `build-meta-omits-retraction-fields` — `build_meta()` in `reasons/metadata.py` returns exactly six keys (`schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`) and never reads or writes node retraction state.
- `init-schema-skips-proposals-schema` — `_init_schema()` executes only `SCHEMA` and `EMBEDDINGS_SCHEMA`; the module-level `PROPOSALS_SCHEMA` (with its `'retract'` action CHECK) is created somewhere outside the observed code.
- `storage-save-uses-clear-and-rewrite` — `Storage.save()` deletes every row from `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, and `network_meta` and reinserts from the in-memory Network, so in-memory drift becomes durable on every save.
