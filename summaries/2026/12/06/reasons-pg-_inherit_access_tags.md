---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Function: _inherit_access_tags in reasons/pg.py

# `_inherit_access_tags` — Access-Tag Union on Derived Nodes

**Location:** `reasons/pg.py`, private method of `PgApi`.

## Purpose

When a node is created with justifications (i.e., a *derived* belief), any access-control tags attached to its **direct antecedent** nodes are unioned onto the derived node. This enforces a "you must be able to see all the premises to see the conclusion" policy: because `_is_visible` (and the `list_nodes` SQL filter) require a viewer to hold **every** tag on the node, unioning tags from antecedents ensures the derived node is at least as restricted as its most-restricted premise.

The method exists so that access tags cannot be silently *narrowed* by derivation — a derived node will always carry the union of its direct parents' tags at creation time.

## Contract

**Preconditions (mostly implicit):**
- Called inside an open transaction, with `cur` derived from `self.conn.cursor()`. The method does **not** commit or rollback.
- The row for `node_id` already exists (all callers — `add_node`, `add_justification`, `summarize` — insert the node before calling). However, the code *tolerates* a missing node (see Error Handling) rather than raising.
- Each `j` in `justifications` is a dict with at least the key `"antecedents"`, whose value is an iterable of node IDs. `"outlist"` is present but ignored here.
- Every antecedent ID exists in `rms_nodes` for the current `domain_id` (guaranteed by `_validate_refs` / FK constraints in callers).
- Any `metadata["access_tags"]` value (on antecedents **and** on the target) must be a list of strings, or absent. This is **not** enforced anywhere.

**Postcondition:**
- After the call, `target.metadata["access_tags"]` contains the union of its prior tags and every antecedent's tags, serialized as a **sorted** list. If the union is unchanged, the row is still re-written (idempotence is fine but the UPDATE runs).
- No other key in `target.metadata` is modified; other tags/values are preserved because the whole `meta` dict is re-serialized.

**Invariants:**
- The derived node's tag set is a **superset** of every direct antecedent's tag set (as of call time).
- Tags are **never removed** by this method — it is a pure union. Explicitly passed tags survive.
- Only **antecedents** contribute; `outlist` (blocker) nodes do not. Blockers can be secret without leaking their existence through the conclusion.

## Parameters

| Param | Type | Meaning |
|---|---|---|
| `cur` | psycopg `Cursor` | Active transaction cursor. Caller owns commit/rollback. |
| `node_id` | `str` | The derived node whose metadata should be updated. |
| `justifications` | `list[dict]` | Each dict must have `"antecedents"` (iterable of `str`). Typically the freshly parsed dicts from `_parse_justifications` / `import_agent` / `summarize`. |

Edge cases handled:
- Empty `justifications`, or all justifications with empty `antecedents` → early return, no DB reads.
- Antecedents whose metadata lacks `access_tags` (or has `[]`) → contribute nothing.
- No inheritance possible (all antecedents tagless) → early return, no UPDATE.

Edge cases **not** handled:
- `access_tags == None` (JSON `null`) → `set(None)` / `.update(None)` raises `TypeError`.
- Node whose row is missing → silent no-op (see below).
- Non-list `access_tags` (e.g., a string) → `.update("abc")` would insert characters into the set. Silent corruption.

## Return Value

`None`. Side-effect only.

## Algorithm

1. `pid = self.domain_id` — domain scoping.
2. Build `all_ant_ids = set()` from every `j["antecedents"]`.
3. If `all_ant_ids` is empty → `return`.
4. `SELECT metadata FROM rms_nodes WHERE domain_id = %s AND id = ANY(%s)` — one batched query.
5. For each row: `json.loads` if it came back as a string (defensive against non-`dict_row` cursors / older psycopg config), then `inherited.update(meta.get("access_tags", []))`.
6. If `inherited` empty → `return` (avoids the write).
7. `SELECT metadata FROM rms_nodes WHERE id = %s AND domain_id = %s` — fetch target row.
8. `meta = row[0] if row else {}`; `json.loads` if string.
9. `existing = set(meta.get("access_tags", []))`; `merged = existing | inherited`.
10. `meta["access_tags"] = sorted(merged)` — canonical ordering so exports/diffs are stable.
11. `UPDATE rms_nodes SET metadata = %s WHERE id = %s AND domain_id = %s` with `json.dumps(meta)`.

Note: the `UPDATE` does not refresh `updated_at`, unlike `set_metadata` which does. That's a small inconsistency — a derived node whose tags change has an unchanged `updated_at`.

## Side Effects

- **One `SELECT`** on `rms_nodes` (antecedents), conditionally a second `SELECT` (target), and one `UPDATE`.
- The target row's `metadata` JSONB blob is rewritten wholesale (entire dict re-serialized). This is atomic within the caller's transaction.
- **No commit, no logging** (`self._log` is not called). Provenance is not recorded.
- **No `updated_at` bump** (compare `set_metadata`, which sets it).

## Error Handling

- **No try/except.** Any of the following propagate to the caller and, since callers use `with self.conn.cursor()`, will surface up through `add_node`/`add_justification`/`summarize` and cause `self.conn.commit()` to be skipped (or the outer `__exit__` to roll back).
- Possible exceptions:
  - `json.JSONDecodeError` — malformed JSONB string (shouldn't happen with a real JSONB column).
  - `psycopg` errors (constraint, connection).
  - `TypeError` if `access_tags` is `null` (see invariant note).
  - `json.dumps` errors if metadata contains non-serializable values (e.g., `datetime` inserted naively elsewhere) — this is an unenforced assumption from callers passing dicts straight through.
- **Silent no-op for missing target node:** if the `SELECT` for `node_id` returns no row, `meta = {}` and the final `UPDATE ... WHERE id = %s` matches zero rows. Any inherited tags are discarded silently. This is defensive, not diagnostic — a bug where the node wasn't inserted would be invisible.
- **Missing antecedent rows are silently skipped:** if `_validate_refs` was somehow bypassed, the loop just sees fewer rows; the union simply lacks those tags. No exception.

## Usage Patterns

Three callers, all inside an already-open cursor and before `self.conn.commit()`:

1. **`add_node`** — after `_add_node_raw` + `_validate_refs`; only when justifications were parsed. Tags the new derived node with its parents' tags before propagation and commit.
2. **`add_justification`** — after inserting the new justification rows; unions in the *new* antecedent set, **without** removing tags that may have come from justifications that were since deleted. (Removal is not implemented — tag drift on `remove_justification` is a known gap.)
3. **`summarize`** — after inserting the summary node + its `"summarizes"` justification; pulls tags from all summarized nodes.

Caller obligations:
- Ensure antecedents exist in `rms_nodes` for `self.domain_id`.
- Use it only within a transaction you intend to commit (unless it's a what-if path, which these callers are not).
- Pass `justifications` in the psycopg-friendly dict form (not DB rows).

Note: `import_json`, `import_beliefs`, `import_agent`, and `sync_agent` all skip this call — they call `_add_node_raw` directly, so imported nodes **do not** inherit access tags. Only `add_node`, `add_justification`, and `summarize` inherit.

## Dependencies

Internal:
- `self.domain_id` — set in `__init__`, always a stringified UUID.
- `_is_visible` / `list_nodes` — the *readers* whose semantics make union-merge the correct direction.
- `_parse_justifications`, `_validate_refs`, `_add_node_raw` — the surrounding write path in `add_node`.

External:
- `json` (`loads`, `dumps`).
- `psycopg` cursor via `cur.execute` / `cur.fetchall` / `cur.fetchone`.
- Relies on the JSONB `metadata` column in `rms_nodes` (see `SCHEMA`).

## Topics to Explore

- [function] `reasons/pg.py:_is_visible` — The read-side complement; understand why union and `all(t in visible_to ...)` together impose the "see premises to see conclusion" rule.
- [function] `reasons/pg.py:remove_justification` — Observe that access tags are **not** recomputed or dropped when justifications are removed (tag drift).
- [function] `reasons/pg.py:import_json` — Imports bypass `_inherit_access_tags`, so imported derived nodes may have narrower tags than their antecedents; check whether this is intentional.
- [file] `tests/test_pg.py` — Confirm whether inheritance is tested for `outlist` exclusion, `None` tags, and ordering/serialization stability.
- [general] `access-control-tag-semantics` — Union-of-antecedents (AND-visibility) vs. intersection-of-antecedents (OR-visibility) is a policy decision; explore which the product actually wants.

## Beliefs

- `inherit-access-tags-unions-antecedents` — `_inherit_access_tags` computes the union of `metadata["access_tags"]` across all antecedent nodes and writes it, sorted, to the target node's metadata.
- `inherit-access-tags-ignores-outlist` — The function only reads `j["antecedents"]`; `outlist` node tags are never inherited.
- `inherit-access-tags-skips-commit-and-log` — It performs no `self.conn.commit()` and no `self._log` call; transaction lifecycle is the caller's responsibility.
- `inherit-access-tags-is-not-recursive` — It is a one-level union of direct antecedents; it does not walk transitive dependencies, so correctness depends on children being created after parents.
- `inherit-access-tags-assumes-list-valued-access-tags` — Any `metadata["access_tags"]` value that is `null` or non-list will raise `TypeError`/corrupt the set; nothing validates this.
