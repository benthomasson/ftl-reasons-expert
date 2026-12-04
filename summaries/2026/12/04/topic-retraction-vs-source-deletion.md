---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Explore `retracted_at`, `truth_value`, propagation, and any tombstone/soft-delete paths outside the searched terms.

## Explanation

### 1. `truth_value` — the logical state machine

`truth_value` is a two-state enum (`"IN"` / `"OUT"`) carried on every node:

- **Declaration**: `reasons/__init__.py:35` — dataclass field, `truth_value: str = "IN"`.
- **Assignment on creation**: `reasons/network.py:140` calls `self._compute_truth(node)`; if there are no justifications, it is forced to `"IN"` (line 143) and logged via `_log("add", id, node.truth_value)` (line 145).
- **Broad consumers**:
  - `reasons/derive.py:208, 365, 498, 613` — filtering/derivation only considers `"IN"` nodes.
  - `reasons/contradictions.py:141, 147, 206, 212` — contradiction scans consider only `"IN"` nodes.
  - `reasons/check_stale.py:87, 332` — staleness checks skip anything that is not `"IN"`.
  - `reasons/compact.py:38` — compaction targets only `"IN"` nodes.
  - `reasons/export_markdown.py:49, 53`, `reasons/export_card.py:54`, `reasons/build_wiki.py:57, 196` — status is written to output.
  - `reasons/import_agent.py:135, 141, 312, 414-415, 429, 468, 474, 486, 495` — retracted (`"OUT"`) nodes are filtered on ingest and can be forced to `"OUT"` during merge.

So `truth_value` is the **filter predicate** used throughout the codebase; nothing else needs a "deleted" flag.

### 2. `retracted_at` — the timestamp paired with the `OUT` state

- **Declaration**: `reasons/__init__.py:49` — `retracted_at: str = ""`.
- **Construction plumbing**: `reasons/network.py:85` (parameter to `add(...)`) and `reasons/network.py:113` (`retracted_at=retracted_at`) — the constructor lets callers seed a pre-existing retraction timestamp (relevant for import).
- **Setting**: `reasons/network.py:164` and `reasons/network.py:170` — both set `node.retracted_at = now` when a node transitions to `"OUT"`.
- **Clearing**: `reasons/network.py:195` — `node.retracted_at = ""` when a node is marked `"IN"`.

The inferred invariant is: `truth_value == "OUT"` ⇔ `retracted_at` is set. Restoration resets both. (We don't have the method bodies, so this is inferred from the call-site symmetry, not verified.)

### 3. Propagation — how retraction cascades

- `reasons/network.py:927-954` — `_propagate(changed_id)`: **BFS over dependents**, flipping each one whose justification set no longer supports `"IN"` and logging at line 954.
- `reasons/network.py:907` — `recompute_all()` iterates the recompute to a **fixpoint** so cascading flips settle.
- Called from many mutators: `add` (line 178), `restore` (line 201), updates (485), `_recompute` calls (608), remove-justification (749, 693), etc.
- Audit trail exists in two places:
  - **In-memory**: `self.log` (declared line 24, appended via `_log` at `reasons/network.py:995`).
  - **Persistent**: `rms_propagation_log` table (`reasons/pg.py:61-83`) with `idx_rms_log_domain`.

**Open question**: does `_propagate` also write `retracted_at` on dependents it flips to `"OUT"`, or does the timestamp only reflect nodes that were *explicitly* retracted? The grep cannot tell — this requires reading `_propagate` and `_compute_truth`.

### 4. Storage backend mapping

- **Postgres** (`reasons/pg.py`):
  - Column type: `retracted_at TIMESTAMPTZ` (line 37) — nullable.
  - Restoration clears to `NULL` (`pg.py:425`).
  - Timestamps are formatted back to strings via `_fmt_ts` on read (lines 733, 1377).
  - Rows are round-tripped in the standard read lists at lines 683, 692, 1348, 1358.
- **SQLite** (`reasons/storage.py`):
  - Column type: `retracted_at TEXT DEFAULT ''` (line 33) — empty-string sentinel.
  - `retracted_at=retracted_at or ""` normalizes (line 428).
  - Read path at 411, write path at 237-254.

**Implication**: the *semantics* are shared, but the *sentinel* differs (`NULL` vs `""`). Anything comparing to `""` or `None` must account for both.

### 5. API round-trip

- **Export**: `reasons/api.py:981` and `reasons/api.py:1938` include `"retracted_at": node.retracted_at` in node JSON.
- **Import/upsert**: `reasons/api.py:2261` and `reasons/api.py:2305` restore `node.retracted_at = ndata.get("retracted_at", "")`.

So the retraction timestamp is **portable** — it survives export → import across stores, which is why `add()` accepts it as a parameter (`network.py:85`).

### 6. Tombstone / soft-delete paths

The grep for `tombstone|soft.delete|soft_delete|deleted_at|is_deleted` returned **zero matches**. That is the key finding:

- **There is no explicit soft-delete flag or table.**
- The *de facto* soft-delete mechanism is retraction: the node row is never removed; `truth_value` flips to `"OUT"`, `retracted_at` is stamped, and every downstream consumer filters by `truth_value == "IN"`.
- Filters that effectively hide "deleted" nodes: `reasons/derive.py:498`, `reasons/import_agent.py:135`, `reasons/contradictions.py:141`, `reasons/compact.py:38`, `reasons/check_stale.py:87`.
- One subtlety: `reasons/import_agent.py:402` mentions an `_retracted` local variable — a **runtime** tracked set (probably to avoid re-flipping already-OUT nodes during import), *not* a persisted column. That code path is worth reading.

### 7. Gaps in the observations

The following are call sites only; the semantics would be confirmed by reading:

- The body of `_compute_truth` (how a node is initially determined to be `IN`/`OUT`).
- The retract/restore methods at `network.py:149-201` — specifically whether `retracted_at` is set only on explicit retractions or on any transition to `"OUT"`.
- Whether `_propagate` at line 954 logs a retraction event or a plain truth-value change.
- The `rms_propagation_log` schema beyond the domain index (`pg.py:61-83`).
- `import_agent.py:400-490` — the `_retracted` tracking and merge semantics.

---

## Topics to Explore

- [file] `reasons/network.py` — Contains `_compute_truth`, `retract`, `restore`, and `_propagate`; needed to confirm whether cascading `"OUT"` dependents also get `retracted_at`.
- [function] `reasons/network.py:_propagate` — BFS cascade that decides which dependents flip to `"OUT"`; the behavioral core of retraction propagation.
- [function] `reasons/network.py:recompute_all` — Fixpoint iteration that makes add/restore idempotent; explains convergence guarantee.
- [file] `reasons/import_agent.py` — Around lines 400-490 the `_retracted` set and merge logic live; explains how retracted nodes survive import.
- [file] `reasons/pg.py` — Lines 61-83 (`rms_propagation_log`) and 380-425 (retract/restore SQL paths) show the persistent side of propagation.

## Beliefs

- `soft-delete-is-implemented-as-retraction` — No `is_deleted`/`deleted_at` column exists anywhere; deletion is expressed solely as `truth_value="OUT"` plus a `retracted_at` timestamp, with the row retained.
- `truth-value-and-retracted-at-are-coupled` — `truth_value` and `retracted_at` track the same transition: `network.py:164/170` set the timestamp when a node goes `"OUT"`, and `network.py:195` clears it to `""` when a node is restored to `"IN"`.
- `retracted-at-round-trips-through-api` — The timestamp is serialized at `api.py:981`/`1938` and re-ingested at `api.py:2261`/`2305`, so retraction history survives export/import between stores.
- `propagation-is-bfs-with-fixpoint-iteration` — `_propagate` (`network.py:927-954`) is a BFS over dependents, and `recompute_all` (`network.py:907`) iterates to a fixpoint so cascades settle regardless of order.
- `pg-and-sqlite-use-different-null-sentinels-for-retracted-at` — Postgres stores `TIMESTAMPTZ` with `NULL` for "not retracted" (`pg.py:37`, `pg.py:425`); SQLite uses `TEXT DEFAULT ''` with `''` as the sentinel (`storage.py:33`, `storage.py:428`).
