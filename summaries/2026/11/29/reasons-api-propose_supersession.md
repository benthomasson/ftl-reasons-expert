---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: propose_supersession in reasons/api.py

# `propose_supersession` — explanation

## 1. Purpose

`propose_supersession` stages a **change request** to replace an existing belief (`old_id`) with new text (`new_text`) — but **does not apply it**. It inserts a `pending` row into the `proposals` table and returns metadata, including a preview of the cascade impact from `what_if_supersede`.

It exists because `supersede_with_text` mutates the network immediately, whereas this function is part of a proposal/review workflow (LLM review → proposal store → human/agent accept). Nothing about the truth of any node changes when this is called; acceptance is a separate step (`accept_proposal`).

## 2. Contract

**Preconditions**
- `old_id` exists in the network.
- `net.nodes[old_id].truth_value != "OUT"`.
- If `new_id` is provided, it does not already exist in the network.
- `db_path` points to a writable SQLite file (or `pg_conninfo` is set, in which case the function delegates entirely).

**Postconditions**
- One new `proposals` row: `action='supersede'`, `status='pending'`, `target_id=old_id`, `new_id=<resolved new id>`, `proposed_text=new_text`, plus all metadata columns. `impact_json` holds the `what_if_supersede` dict. `snapshot_json` holds `{truth_value, text_hash}` for drift detection later.
- Any older `pending` row with `(target_id=old_id, action='supersede')` is updated to `status='stale'` with `resolved_at/updated_at = now`.
- **No truth values, justifications, or graph edges are modified.**

**Invariants**
- The function is idempotent only in the sense that re-calling will `stale` the previous and create a new one (counters keyed on `(target_id, action)` keep increasing — see `_next_proposal_id`).
- `new_id` is resolved (auto-generated if needed) **before** `what_if_supersede` is called and passed explicitly to it, so both sides agree on the same ID.

## 3. Parameters

| Parameter | Type | Meaning | Edge cases |
|---|---|---|---|
| `old_id` | `str` | Node to be superseded | Missing → `KeyError`; already OUT → `ValueError` |
| `new_text` | `str` | Text of the replacement belief | **Not validated for emptiness** — an empty string will still create a proposal |
| `new_id` | `str \| None` | Explicit replacement ID | If omitted, `{old_id}-v2`, `-v3`, … chosen by collision loop |
| `reason` | `str` | Free-form rationale stored on the row | Empty allowed |
| `failure_mode` | `str` | Classification of why the old belief is wrong | Not validated against an enum |
| `basis` | `str` | Evidence basis (default `"prior-knowledge"`) | Not validated |
| `evidence` | `str` | Pointer/hash/doc reference | Empty allowed |
| `proposer` | `str` | Author/LLM identity | Empty allowed (no audit guard) |
| `tags` | `list[str] \| None` | Categorization tags | **Sorted but NOT deduplicated** — `["a","a","b"]` → `["a","a","b"]` in `tags_json` |
| `db_path` | `str` | SQLite path | Default `DEFAULT_DB = "reasons.db"` |
| `pg_conninfo` | any | If truthy, dispatches to PostgreSQL backend and returns early — **all SQLite logic is skipped** | — |
| `domain_id` | any | PostgreSQL domain selector | Only used with `pg_conninfo` |

## 4. Return Value

```python
{
    "proposal_id": "prop-<target_id>-supersede-<n>",
    "target_id":  old_id,
    "new_id":     new_id,            # possibly auto-generated
    "action":     "supersede",
    "status":     "pending",
    "impact":     {                  # from what_if_supersede
        "old_id": old_id,
        "new_id": new_id,
        "already_out": False,
        "retracted": [...],
        "restored":  [...],
        "total_affected": int,
    },
    "staled": [prev_proposal_ids...],
}
```

Callers typically keep `proposal_id` to later pass to `accept_proposal`, `reject_proposal`, or `withdraw_proposal`. The `impact` dict is a read-only preview; it is **not** re-applied at accept time.

## 5. Algorithm (step-by-step)

1. **Backend dispatch** — If `pg_conninfo` is truthy, forward the call to `_pg_dispatch(... "propose_supersession" ...)` and return its result. No SQLite interaction.
2. **Load network (read-only)** via `_with_network(db_path, write=False)`:
   - Raise `KeyError` if `old_id` is not in `net.nodes`.
   - Raise `ValueError` if `net.nodes[old_id].truth_value == "OUT"`.
   - If `new_id` is falsy, generate `{old_id}-v2`; while that ID is already in the network, bump to `-v3`, `-v4`, …
   - If `new_id` is in `net.nodes`, raise `ValueError` (collision).
   - Capture `snapshot = {truth_value, text_hash}`.
3. **Compute impact** — `what_if_supersede(old_id, new_text, new_id=new_id, db_path=db_path)`. This loads the network again (or reuses a cached copy), deep-copies it, adds the new node to the copy, supersedes, and reports which nodes would flip IN↔OUT. The explicit `new_id` is passed through so IDs match.
4. **Open proposals DB** via `_proposals_db(db_path)`: applies `PROPOSALS_SCHEMA`, ensures the `tags_json` column exists (migration), enables WAL + foreign keys, returns a `sqlite3.Connection`.
5. **Stale old pendings** — `_stale_older_pending(conn, old_id, "supersede", now)` flips every existing `pending` row for that `(target_id, action)` to `stale`, returning their IDs.
6. **Allocate new ID** — `_next_proposal_id(conn, old_id, "supersede")` computes `prop-<old_id>-supersede-<count+1>`, where `count` is `SELECT COUNT(*)` for the pair (across **all** statuses — numbers never reuse).
7. **Insert row** with `status='pending'` and JSON-encoded `snapshot`, `impact`, and `sorted(tags) or []`.
8. `conn.commit()`, close in `finally`.
9. Return the summary dict.

## 6. Side Effects

- **Writes** to the `proposals` table only. No node/justification truth mutation.
- **Creates** the `proposals` table if missing (`PROPOSALS_SCHEMA`), and adds the `tags_json` column if the schema pre-dates it.
- **Sets WAL journal mode** on the proposals connection (persists on the file).
- **Reads** the network twice: once for validation, once via `what_if_supersede`. If the second read sees a different `old_id` state (e.g. it went OUT in between), the impact preview will reflect that.
- Notifies nothing — no `pubsub.publish` (contrast with `_with_network(write=True)` paths).

## 7. Error Handling

| Case | Behavior |
|---|---|
| `old_id` missing | `KeyError` raised before any DB write |
| `old_id` is `OUT` | `ValueError` raised |
| `new_id` collides with existing node | `ValueError` raised |
| `what_if_supersede` raises (e.g. race where `old_id` disappeared) | Exception propagates **before** the proposal is inserted — no partial state |
| SQL insert failure | `sqlite3` exception propagates; connection already closed in `finally` |
| Schema lacking `tags_json` | Auto-migrated (column added, default `'[]'`) |
| `pg_conninfo` set | Delegates; SQLite-specific errors do not occur, but the PG implementation may raise its own |

The function **does not swallow** exceptions — nothing is caught. Callers should be prepared for `KeyError`, `ValueError`, and DB errors.

## 8. Usage Patterns

Typical flows:
- **CLI/agent direct call** — user or agent stages a replacement, receives `proposal_id`, later inspects via `show_proposal` / `list_proposals` and resolves with `accept_proposal` / `reject_proposal`.
- **LLM supervision loop** — `store_llm_proposals(llm_result)` iterates `action == "update"` proposals from an LLM and calls this function to persist them as pending.
- **Review predicate** — callers may inspect `impact.total_affected` to decide whether to auto-accept or escalate; larger cascades suggest human review.

Caller obligations:
- Persist the returned `proposal_id` — the returned `impact` is a preview only, so its contents may drift by accept time (drift detection happens inside `accept_proposal` using `snapshot_json`).
- Do not rely on `new_id` being absent later — it is not created until accept time, so another proposal could race for it.
- If the caller needs the auto-generated `new_id` to match exactly, they should pass an explicit `new_id`.

## 9. Dependencies

- `_pg_dispatch`, `_with_network` — internal helpers in this file.
- `what_if_supersede` — same module (in-memory cascade preview).
- `_proposals_db`, `_stale_older_pending`, `_next_proposal_id` — same module helpers over the proposals table.
- `PROPOSALS_SCHEMA` (from `.storage`) — proposals table DDL.
- `json`, `sqlite3`, `datetime.datetime.now(timezone.utc)`.
- Implicitly: `Network.add_node`, `Network.supersede` via `what_if_supersede`.

## Topics to Explore

- [function] `reasons/api.py:accept_proposal` — Applies a pending supersession atomically; shows how `snapshot_json` prevents applying changes against drifted state.
- [function] `reasons/api.py:what_if_supersede` — The impact computation used for the `impact` preview; deep-copies the network so testing a supersession never mutates truth.
- [function] `reasons/api.py:store_llm_proposals` — Primary internal caller; routes LLM `action == "update"` items into this function.
- [function] `reasons/api.py:_proposals_db` — Where schema creation and the `tags_json` migration happen; determines the persistent shape of proposal rows.
- [file] `tests/test_api.py` — Existing coverage of proposal flow (accept/reject/stale paths) that reveals edge cases the function is expected to handle.

## Beliefs

- `propose-supersession-does-not-mutate-truth-values` — The function only inserts a `pending` row into `proposals`; node truth values, justifications, and graph edges are untouched.
- `proposal-id-counter-is-shared-across-statuses` — `_next_proposal_id` counts all rows for `(target_id, action)` regardless of status, so `prop-<target>-supersede-N` is monotonically increasing per target.
- `propose-supersession-stales-prior-pending` — Before inserting a new row, every existing `pending` supersede proposal for the same `old_id` is updated to `status='stale'`.
- `auto-generated-supersession-ids-start-at-v2` — When `new_id` is omitted, the generated ID begins at `{old_id}-v2` and increments to `-v3`, `-v4`, … until free.
- `accept-proposal-uses-snapshot-hashes-for-drift-detection` — The `snapshot_json` written here (`truth_value`, `text_hash`) is compared at accept time so that a supersession is staled rather than applied if the target node changed.
