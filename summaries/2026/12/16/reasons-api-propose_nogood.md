---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Function: propose_nogood in reasons/api.py

## `propose_nogood` — Deferred contradiction proposal

### Purpose

`propose_nogood` records a **pending proposal** that a set of nodes is mutually contradictory (a *nogood*), without applying the contradiction yet. It is one of a family of deferred-write proposals (`propose_retraction`, `propose_supersession`, `propose_addition`, `propose_nogood`) that let a caller submit a change to the belief hive for review/approval before it touches live truth values.

The actual contradiction — and the dependency-directed backtracking that retracts the "weakest premise" — only happens later, when someone calls `accept_proposal` on the new `proposal_id`; that path invokes `add_nogood`.

### Contract

**Preconditions**
- `node_ids` contains **at least 2** distinct identifiers (a nogood of one node is a self-contradiction and is rejected with `ValueError`).
- Every id in `node_ids` must already exist in the network (`KeyError` otherwise).
- `db_path` (SQLite) must be a valid RMS database, or `pg_conninfo` must be provided for the Postgres path.

**Postconditions**
- A row is inserted into the `proposals` table with `action='nogood'`, `status='pending'`, and a snapshot of the current truth values of the involved nodes in `snapshot_json`.
- Any *older* pending proposal with the same `(target_id, 'nogood')` pair is marked `'stale'`.
- **No node truth value changes** — the network is loaded read-only.
- Returns a dict `{proposal_id, node_ids, action, status, staled}`.

**Invariants assumed but not enforced**
- The function does **not** verify that `node_ids` are currently `IN`. It only checks existence. (By contrast, `propose_retraction`/`propose_supersession` reject `OUT` targets.)
- Truth values are snapshotted, but the accept path for `nogood` only re-checks existence, not drift — unlike `retract`/`supersede` which compare snapshot `truth_value` and `text_hash`.

### Parameters

| Name | Type | Meaning | Edge cases |
|------|------|---------|------------|
| `node_ids` | `list[str]` | The contended nodes forming the nogood | Length `< 2` → `ValueError`; duplicates are not deduped but not harmful (target_id becomes `a-a`) |
| `reason` | `str` | Free-form human rationale | stored verbatim |
| `basis` | `str` | Epistemic basis label (default `"prior-knowledge"`) | stored verbatim |
| `evidence` | `str` | Supporting evidence text | stored verbatim |
| `proposer` | `str` | Who is proposing | stored verbatim |
| `tags` | `list[str] | None` | Provenance/classification tags | Sorted and stored as JSON; **silently dropped on the Postgres dispatch path** |
| `db_path` | `str` | SQLite database path (default `DEFAULT_DB = "reasons.db"`) | ignored when `pg_conninfo` is set |
| `pg_conninfo` | any | Postgres connection info; when truthy, routes to `PgApi.propose_nogood` | drops `tags`, `db_path` |
| `domain_id` | any | Postgres domain/tenant id | used only with `pg_conninfo` |

### Return Value

```python
{
    "proposal_id": "prop-a-b-c-nogood-1",   # generated
    "node_ids": ["a", "b", "c"],            # sorted copy
    "action": "nogood",
    "status": "pending",
    "staled": ["prop-a-b-c-nogood-0"],      # older pending proposals auto-staled, may be []
}
```

On the Postgres path it returns whatever `PgApi.propose_nogood(...)` returns — shape not guaranteed identical.

### Algorithm

1. **Backend dispatch.** If `pg_conninfo` is truthy, delegate to `_pg_dispatch(..., "propose_nogood", node_ids=..., reason=..., basis=..., evidence=..., proposer=...)` and return.
2. **Validate length.** `len(node_ids) < 2` → `ValueError`.
3. **Load network read-only** (`_with_network(db_path, write=False)`), which may hit the `_network_cache` if the DB mtime is unchanged.
4. **Existence check.** Iterate `node_ids`, raise `KeyError` for the first missing id.
5. **Snapshot.** Build `{node_ids: sorted(...), truth_values: {nid: tv}}` for later drift detection.
6. **Derive target_id** as `"-".join(sorted(node_ids))` — deterministic across orderings of the same set.
7. **Open the proposals store** via `_proposals_db(db_path)` — ensures `PROPOSALS_SCHEMA` is applied, adds `tags_json` column if migrating an older table (`PRAGMA journal_mode=WAL`, `foreign_keys=ON`).
8. **Stale older pendings** for `(target_id, "nogood")` via `_stale_older_pending`.
9. **Generate the next proposal id** via `_next_proposal_id` — `prop-{target_id}-nogood-{count+1}` (count = number of existing rows for that target/action, so ids remain monotonic per suffix).
10. **INSERT** the pending row: action=`"nogood"`, empty `impact_json` (`{"total_affected": 0}`), `tags_json` as sorted JSON.
11. **Commit / close** the proposals connection in a `finally`.
12. **Return** the summary dict.

### Side Effects

- SQLite: creates/upgrades the `proposals` table (idempotent).
- SQLite: writes one new row in `proposals`.
- SQLite: `UPDATE proposals SET status='stale'` for older pending duplicates of the same target+action.
- Network: **read-only load**; no save (the `_with_network` context exits with `write=False`, so the store is closed without a save).
- Cache: refreshes `_network_cache[db_path]` after the read.
- Postgres path: delegates over the wire to `PgApi.propose_nogood`.

### Error Handling

- `ValueError("A nogood requires at least 2 node IDs")` — refused up front.
- `KeyError("Node '<id>' not found")` — first unknown id wins.
- `sqlite3.*` errors (schema lock, disk, etc.) propagate unwrapped.
- No exceptions are swallowed; the `finally` only ensures the connection closes.
- The `_pg_dispatch` path may raise whatever the `PgApi` backend raises (e.g. `NotImplementedError`).

### Usage Patterns

- Called from CLI / MCP tools when a user wants to **flag a contradiction** for review rather than immediately trigger backtracking. (Note: `detect_contradictions(auto_apply=True)` bypasses proposals and calls `add_nogood` directly.)
- Callers must remember the returned `proposal_id` and later call `accept_proposal(proposal_id)` (which calls `add_nogood`) or `reject_proposal` / `withdraw_proposal`.
- Because `target_id` is `"-".join(sorted(node_ids))`, the same set of nodes produces the same `target_id` regardless of order — so re-proposing the same nogood systematically stales the previous attempt instead of duplicating.
- Expected to be called with nothing set up in advance (schema is created on first use).

### Dependencies

- Internal: `_with_network`, `_proposals_db`, `PROPOSALS_SCHEMA`, `_stale_older_pending`, `_next_proposal_id`, `_pg_dispatch`.
- Standard: `sqlite3`, `json`, `datetime.timezone`.
- Indirect (via accept path): `add_nogood` → `Network.add_nogood` (backtracking).

### Assumptions not enforced by types

- Postgres path drops `tags` silently — callers expecting tag persistence will be surprised.
- Node existence is checked; **truth value is not** — a nogood can be proposed over mixed IN/OUT sets, and `accept_proposal`'s `nogood` branch only re-checks existence (no drift check). This makes `snapshot["truth_values"]` effectively informational.
- No impact/cascade is computed (unlike `propose_retraction`, which runs `what_if_retract`). Impact is hard-coded to `{"total_affected": 0}`, because the retraction set is only known once backtracking picks a culprit.
- `proposal_id` uniqueness relies on `(target_id, action)` count at insert time; concurrent inserters on the same target could collide.

---

## Topics to Explore

- [function] `reasons/api.py:accept_proposal` — how a `nogood` proposal is applied: it re-validates existence, then calls `add_nogood` and records `result_json`.
- [function] `reasons/api.py:add_nogood` — the underlying contradiction handler that finds culprits and triggers backtracking retraction of the weakest premise.
- [function] `reasons/api.py:propose_retraction` — the sibling proposal that *does* compute cascade impact via `what_if_retract`; useful for comparing the impact strategy.
- [file] `reasons/storage.py` — defines `PROPOSALS_SCHEMA`; the columns `_proposals_db` reads and migrates live here.
- [general] `proposal-lifecycle` — the pending → accepted/stale/rejected/withdrawn state machine across `accept_proposal`/`reject_proposal`/`withdraw_proposal`, and how `_stale_older_pending` interacts with it.

## Beliefs

- `propose-nogood-requires-two-node-ids` — `propose_nogood` raises `ValueError` when fewer than two `node_ids` are supplied.
- `propose-nogood-requires-node-existence` — `propose_nogood` raises `KeyError` for any `node_ids` entry missing from the network.
- `propose-nogood-does-not-check-truth-values` — the function snapshots truth values but never rejects `IN`/`OUT` mixes; `accept_proposal`'s nogood branch only re-checks existence, not drift.
- `propose-nogood-produces-zero-impact` — `impact_json` is hard-coded to `{"total_affected": 0}` because the affected set is only determined at accept time by `add_nogood`'s backtracking.
- `propose-nogood-stales-prior-pendings` — an older pending proposal with the same `(target_id, 'nogood')` is marked `stale` before the new row is inserted.
- `propose-nogood-pg-path-drops-tags` — the `pg_conninfo` dispatch branch does not forward the `tags` argument to `PgApi.propose_nogood`.
