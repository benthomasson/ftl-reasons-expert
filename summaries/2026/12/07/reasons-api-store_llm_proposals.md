---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: store_llm_proposals in reasons/api.py

# `store_llm_proposals` — Explanation

## Purpose

`store_llm_proposals` is a thin adapter between the LLM-driven proposal pipeline (`propose_update` / `propose_updates`) and the persistent **proposals** store. It takes the loosely-structured JSON that an LLM produces (a `{ "proposals": [...] }` dict) and, for each item, delegates to the appropriate `propose_*` helper so that each proposal is captured as a **pending** row in the `proposals` table — without mutating any truth values.

It exists so callers do not have to parse LLM output themselves, decide which `propose_*` helper to call, or hand-roll per-item error handling. It's essentially the "commit an LLM batch to the proposal ledger" step of the derive → review → propose → accept workflow.

---

## Contract

**Preconditions**
- `llm_result` is a mapping (usually the return value of `propose_update`) that may contain a `"proposals"` list. If it does not, the function returns empty results — no error.
- Every element of `proposals` is expected to be a mapping. Elements that lack keys fall back to defaults via `.get()`.
- The target database at `db_path` must be a valid SQLite RMS file (or, with `pg_conninfo`, a reachable Postgres backend). The proposals table is created lazily by `_proposals_db` via `PROPOSALS_SCHEMA`.

**Postconditions**
- For every item with `action == "retract"` that passes validation, one pending **retract** proposal is inserted (and any *older* pending retract proposal for that target is auto-staled by the helper).
- For every item with `action == "update"` **and** a truthy `proposed_text` that passes validation, one pending **supersede** proposal is inserted (older pending supersede for the target auto-staled).
- No truth value of any node changes; the network itself is not written (helpers use `_with_network(db_path, write=False)`).
- All failures on the individual item are captured in the `skipped` list — but only for `KeyError` and `ValueError`.

**Invariants**
- No atomicity across proposals: successful inserts remain even if a later item raises.
- `count == len(stored)`; `len(stored) + len(skipped)` may still be less than `len(proposals)` if a non-`KeyError`/`ValueError` exception escapes (it aborts the loop).

---

## Parameters

| Parameter | Type | Meaning / Edge cases |
|---|---|---|
| `llm_result` | `dict` | Expected to be the dict from `propose_update`, i.e. `{"proposals": [...], ...}`. Missing `"proposals"` key → empty result. |
| `proposer` | `str` | Free-form tag written to each pending proposal. Default `"llm"`. Not validated (empty string allowed). |
| `db_path` | `str` | SQLite path used **both** by the network-simulation helpers and the proposals table. Must already exist as a valid RMS database. |
| `pg_conninfo` | `str | None` | If set, forwards to `PgApi` via `_pg_dispatch`. In that case the helper does not open SQLite; the SQLite-based impact computation is skipped in the helper. |
| `domain_id` | `str | None` | Passed through to `_pg_dispatch` when Postgres is used. Ignored otherwise. |

Per-item fields read from each proposal dict (with defaults):

| Key | Default | Notes |
|---|---|---|
| `id` | `""` | Node the proposal targets. Passed unchanged to the helper (which will raise `KeyError` if missing in the DB). |
| `action` | `"update"` | Only `"retract"` and `"update"` are handled explicitly. |
| `proposed_text` | `None` | Required (truthy) for `"update"`. |
| `failure_mode` | `""` | Copied verbatim into the stored proposal. |
| `basis` | `"prior-knowledge"` | Copied verbatim. |
| `evidence` | `""` | Copied verbatim. |
| `comment` | `""` | Becomes the proposal's `reason`. |

---

## Return Value

```python
{
    "stored": [                 # one entry per successfully inserted proposal
        {"node_id": ..., "action": "retract", "proposal_id": ...},
        {"node_id": ..., "action": "supersede", "proposal_id": ..., "new_id": ...},
        ...,
    ],
    "skipped": [                # one entry per item that wasn't stored
        {"node_id": ..., "reason": "..."},
        ...,
    ],
    "count": len(stored),
}
```

- `stored[*].action` is `"retract"` or `"supersede"` — **not** the LLM's raw action (`"update"` becomes `"supersede"`).
- `count` is the number of *stored* proposals (not `len(proposals)`, not `len(stored)+len(skipped)` for pathological exceptions).
- Callers must inspect `skipped` to distinguish "LLM didn't produce x" from "DB rejected it".

---

## Algorithm (step by step)

1. `proposals = llm_result.get("proposals", [])`
2. For each `p` in `proposals`:
   1. Read `node_id`, `action` (default `"update"`), `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment`.
   2. **Branch:**
      - `action == "retract"` → `propose_retraction(node_id, reason=comment, failure_mode=..., basis=..., evidence=..., proposer=..., db_path=..., ...)`. Append `{"node_id", "action": "retract", "proposal_id": result["proposal_id"]}` to `stored`.
      - `action == "update" and proposed_text` (truthy) → `propose_supersession(node_id, proposed_text, reason=comment, failure_mode=..., basis=..., evidence=..., proposer=..., db_path=..., ...)`. Append `{"node_id", "action": "supersede", "proposal_id", "new_id": result.get("new_id", "")}`.
      - Otherwise → append `{"node_id", "reason": "update action with no proposed_text"}` to `skipped`. *(Note: this message is used even for `action="add"`/`"nogood"` — slightly misleading.)*
   3. Wrap the branch in `try: ... except (KeyError, ValueError) as e:` → append `{"node_id", "reason": str(e)}` to `skipped`. The most common cases are: node not found (`KeyError`), node already OUT (`ValueError`), or node ID collision on supersede (`ValueError`).
3. Return the aggregate dict.

There is **no batching, transaction, or rollback**.

---

## Side Effects

`store_llm_proposals` itself writes only through the helpers it calls. Each helper triggers:

- `_with_network(db_path, write=False)` — reads the network from disk (or the cache) to validate the target's existence and truth value; for `supersede` this is also used to pick the next `-vN` `new_id` if not supplied, and to snapshot `text_hash`.
- `what_if_retract` / `what_if_supersede` — `deepcopy` the network and simulate the cascade **in memory**. No write.
- `_proposals_db(db_path)` → open a SQLite connection with `WAL` + `foreign_keys=ON`, run `PROPOSALS_SCHEMA` (idempotent), and possibly `ALTER TABLE proposals ADD COLUMN tags_json ...` if the schema is older.
- `_stale_older_pending(conn, target_id, action, now)` — **updates** any existing pending proposal for the same `(target_id, action)` to `status='stale'`, setting `resolved_at`. This is a mutation on the proposals table.
- `INSERT INTO proposals (...)` with `status='pending'`, `snapshot_json`, `impact_json`, `created_at`, `updated_at`.
- `conn.commit()` and `conn.close()`.

With `pg_conninfo`, the SQLite inspection (`_with_network`) is bypassed and dispatched to `PgApi.propose_retraction` / `propose_supersession`; the same pending-proposal semantics are expected there.

Also worth noting: the simulation via `what_if_*` returns the full cascade — `total_affected` is a property of the proposal, not applied.

---

## Error Handling

- **Caught** (converted to `skipped`): `KeyError`, `ValueError`. Sources:
  - `propose_retraction`: target node not in the network (`KeyError`), or already `OUT` (`ValueError`).
  - `propose_supersession`: target not found (`KeyError`), already `OUT` (`ValueError`), or `new_id` collides with an existing node (`ValueError`).
  - PostgreSQL path may surface the same via `PgApi`.
- **Not caught** (propagates and aborts the loop): SQLite errors, `sqlite3.OperationalError` for a corrupt DB, filesystem errors, `AttributeError`/`TypeError` if an item is not a dict, etc. Any proposals already written stay written.
- **Not caught**: a `proposed_text` that is a non-string truthy value (e.g., a list) is passed through unchecked to `propose_supersession`, which stores it as-is.

Assumption not enforced by types: `proposals` contains mappings. `p.get(...)` will raise `AttributeError` for a list item, tearing down the entire batch.

---

## Usage Patterns

Typical orchestration:

```python
result = propose_update(belief_ids=None, model="claude")     # LLM call
stored = store_llm_proposals(result, proposer="reviewer:alice")
# then, in a review UI or later CLI pass:
for p in list_proposals(status="pending")["proposals"]:
    accept_proposal(p["id"], voter="alice")   # or reject/withdraw
```

Caller obligations:
- Treat `skipped` as actionable review output, not silent loss.
- Do **not** assume `count == len(llm_result["proposals"])` — the LLM can propose `add`/`nogood` actions (skipped here).
- If atomicity is required, wrap higher-level calls in your own transaction or rerun selectively; this function is not transactional across proposals.

---

## Dependencies

Internal to `reasons/api.py`:
- `propose_retraction`, `propose_supersession` — the actual insertion + auto-staling logic.
- `what_if_retract`, `what_if_supersede` (invoked via the helpers) — cascade simulations.
- `_with_network`, `_pg_dispatch` (invoked via the helpers).
- `_proposals_db`, `PROPOSALS_SCHEMA` (from `reasons.storage`) — proposals table.

Imported at module scope:
- `sqlite3`, `json`, `datetime`, `logging`.

Indirect: `reasons.pg.PgApi` when `pg_conninfo` is set; `reasons.storage.Storage` via `_with_network`.

---

## Topics to Explore

- [file] `tests/test_api.py` — Contains the behavioral expectations for `store_llm_proposals`, including batching/partial-failure semantics.
- [function] `reasons/api.py:propose_update` — The producer whose output shape `store_llm_proposals` consumes; defines `failure_mode`, `basis`, `evidence`, `proposed_text` fields.
- [function] `reasons/api.py:propose_retraction` — The helper that validates target truth value, captures snapshot, and auto-stales prior pending proposals.
- [function] `reasons/api.py:propose_supersession` — The helper that synthesizes `{old_id}-vN` IDs and computes `what_if_supersede` impact.
- [function] `reasons/api.py:accept_proposal` — The counterpart: re-validates drift and applies the pending change to the network.
- [general] `proposal-lifecycle` — How proposals move through `pending → accepted|rejected|stale|withdrawn`.

---

## Beliefs

- `store-llm-proposals-does-not-mutate-truth-values` — The function only inserts pending proposal rows; no node's truth value changes.
- `store-llm-proposals-maps-retract-to-propose-retraction` — Items with `action == "retract"` dispatch to `propose_retraction`.
- `store-llm-proposals-maps-update-with-text-to-propose-supersession` — Items with `action == "update"` and a truthy `proposed_text` dispatch to `propose_supersession`.
- `store-llm-proposals-skips-update-without-text` — Any item reaching the `else` branch is skipped with reason string `"update action with no proposed_text"`, regardless of the actual action.
- `store-llm-proposals-swallows-keyerror-and-valueerror` — Only `KeyError` and `ValueError` are converted to `skipped`; other exceptions abort the batch.
- `store-llm-proposals-has-no-batch-atomicity` — A failure mid-loop leaves earlier proposals stored; no rollback occurs.
- `store-llm-proposals-auto-stales-via-helpers` — Auto-staling of older pending proposals for the same `(target, action)` is a side effect of `propose_retraction`/`propose_supersession`, not of this function itself.
- `store-llm-proposals-count-is-stored-length` — `result["count"]` equals `len(result["stored"])` only; it excludes `skipped` entries.
- `store-llm-proposals-tolerates-missing-proposals-key` — A missing `"proposals"` key yields an empty `stored`/`skipped` result rather than an error.
