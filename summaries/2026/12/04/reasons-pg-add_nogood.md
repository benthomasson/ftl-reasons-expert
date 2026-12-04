---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: add_nogood in reasons/pg.py

# `add_nogood` — `reasons/pg.py`

## Purpose

Records a **nogood** — the assertion that a particular set of nodes cannot all be simultaneously `IN` — and, if that set is currently all `IN` (i.e., the contradiction is actually active), performs **dependency-directed backtracking** by retracting a victim node so the inconsistency disappears.

The function exists because the network is monotonic (nodes are IN iff they have a valid justification): you cannot just "assert ¬(a ∧ b ∧ c)" as a fact. Instead, a nogood is meta-data recording the forbidden confluence, and the resolver must give something up. `add_nogood` is the single entry point that both persists the nogood and drives the resolver.

## Contract

**Preconditions**
- `self.conn` is an open psycopg v3 connection with `autocommit=False` and `self.domain_id` set.
- `node_ids` is a non-empty iterable of strings, all of which exist as rows in `rms_nodes` for `self.domain_id`. (An empty iterable will pass existence checks but crash later — see Error Handling.)
- Caller either wraps the instance in `with PgApi(...)` or manages rollback on exception, because the cursor context manager alone will **not** roll back.

**Postconditions on success**
- A row exists in `rms_nogoods` with a unique ID.
- If all nodes were already `IN`: exactly one node (the "victim") was flipped to `OUT` and had `metadata["_retracted"] = true` set, and its dependents were propagated.
- Log entries exist in `rms_propagation_log` (at minimum one `"nogood"`, and on the backtracking path a `"retract"`).
- The transaction was committed (once).

**Invariants / assumptions not enforced by the type system**
- `node_ids` has no duplicates (duplicates would appear in sorted slug and in `found` lookups, yielding duplicate `-` segments).
- `len(node_ids) >= 2` (single-node nogoods are semantically meaningless but accepted).
- No concurrent writers are adding the *same* nogood set simultaneously — there is no `SELECT … FOR UPDATE` or advisory lock, so a race between the existence check and the insert can cause a duplicate-PK error.
- Callers treat `changed` as unique; this is guaranteed only because `_propagate` never re-enqueues the seed id.

## Parameters

| name | type | meaning |
|---|---|---|
| `node_ids` | iterable of `str` | The set of node IDs that must not all be `IN`. Order-insensitive; used only for the ID slug, the existence check, the `all_in` check, and the culprit search. |

Edge cases specific to `node_ids`:
- **Empty iterable** → `slug = ""`, `nogood_id = "nogood-"`; `all_in` returns `True` for the empty set; `_find_culprits_internal` returns `[]`; then `dep_counts[0]` raises `IndexError`.
- **Duplicates** → appear twice in the slug and in `found.get` calls (harmless for the checks but makes the ID non-canonical, e.g. `nogood-a-a-b`).
- **Unknown IDs** → `KeyError` before any write occurs.
- **Nodes not all `IN`** → the nogood is recorded; no victim is chosen.

## Return Value

Two shapes, both dicts:

```python
# Contradiction not active (or partial)
{"nogood_id": str, "changed": [], "backtracked_to": None}

# Contradiction active, victim retracted
{"nogood_id": str, "changed": [victim, *went_out, *went_in], "backtracked_to": str}
```

- `changed` starts with the victim (guaranteed truth change IN → OUT) followed by propagated nodes in BFS order. It may be `[victim]` only if nothing else depended on the victim.
- `backtracked_to` mirrors `victim` so callers can distinguish "stored only" from "stored and resolved."
- The function does not signal back whether the same nogood was previously known; the caller must inspect `nogood_id` (suffix `-2`, `-3`, … indicates a repeat).

## Algorithm

1. **Snapshot truth values.** `SELECT id, truth_value … WHERE id = ANY(%s)`. Build `found = {id: tv}`. Raise `KeyError` for any ID not present. This is the only validation step; there is no schema validation on what `node_ids` looks like.
2. **Content-derived ID.** `slug = "-".join(sorted(node_ids))`, `nogood_id = "nogood-" + slug`. This makes the ID deterministic for the same *set*, which the tests (`test_nogood_id.py`) exercise.
3. **Collision avoidance.** If that ID already exists in `rms_nogoods` for the domain, loop over `-2`, `-3`, … until free. Note the loop uses `candidate = f"{nogood_id}-{suffix}"` where `nogood_id` is the *original* value — you get linear suffixes, not nested ones.
4. **Insert + log.** `INSERT INTO rms_nogoods (id, …, nodes, discovered)` and `self._log(cur, "nogood", nogood_id, str(node_ids))`. Note `datetime.now()` (naive) is used here — inconsistent with `retract_node`, which uses `datetime.now(timezone.utc)`.
5. **Early exit if not active.** `all_in = all(found.get(nid) == "IN" for nid in node_ids)`. If false, `self.conn.commit()` **inside the cursor block** and return `{changed: [], backtracked_to: None}`. This is the only path that returns without hitting the propagation code, and it's the only other commit site.
6. **Pick a victim (dependency-directed).**
   - `culprits = self._find_culprits_internal(cur, node_ids)` — traces each currently-IN nodog member back to its premises, scores them by `_entrenchment`, sorts ascending (least entrenched first). Each entry is a dict with key `"premise"`.
   - If non-empty: `victim_id = culprits[0]["premise"]` and log `("backtrack", victim_id, "culprit for …")`.
   - Else (no premises traceable — e.g., purely cyclic justifications): for each `nid` in the nogood, count dependents via `_find_dependents(cur, [nid])`, sort ascending on count, pick the first. Ties implicitly resolve to input order because Python's `sort` is stable.
7. **Retract the victim.** Read its `metadata`, ensure it is a dict (JSON-decode if the driver returned a string), set `meta["_retracted"] = True`, and `UPDATE rms_nodes SET truth_value = 'OUT', metadata = …`. Log a `"retract"` entry tagged `"backtrack for <nogood_id>"`. The `_retracted` flag is what `_propagate` and `propagate()` later honor to prevent the derived node from being flipped back to IN.
8. **Propagate.** `went_out, went_in = self._propagate(cur, victim_id)` — BFS over dependents using the "any justification whose antecedents are all IN and outlist is all OUT wins" rule.
9. **Commit + return.** `self.conn.commit()` then `changed = [victim_id] + went_out + went_in`.

## Side Effects

- **Writes** to four tables within the same transaction: `rms_nogoods` (insert), `rms_propagation_log` (≥ 1 insert), `rms_nodes` (victim metadata + truth_value; plus dependent truth_value updates from `_propagate`).
- **Commits** exactly once per successful call — either at the early-return branch (step 5) or after propagation (step 9). On an unhandled exception, **no commit occurs**, but also **no rollback occurs inside the method**. The connection is left with an open transaction waiting for a caller (or `PgApi.__exit__`) to roll back.
- **Mutates** `cur` state (`fetchone()` cursors advance) but the cursor is local and closed at the end of the `with` block.
- **No** network I/O or LLM calls.

## Error Handling

| Condition | Behavior |
|---|---|
| Unknown node in `node_ids` | `raise KeyError(f"Node '{nid}' not found")` — no writes have happened yet (existence probe precedes insert), driver transaction is dirty and must be rolled back by caller / context manager. |
| Empty `node_ids` | `IndexError` on `dep_counts[0]` deep in the fallback branch; nogood row is **already inserted** at that point, so the caller sees a *failed-but-written* transaction that must be rolled back. |
| Concurrent duplicate insert | psycopg raises `UniqueViolation` from the `INSERT INTO rms_nogoods`; transaction is dirty. |
| `_find_culprits_internal` finds a premise that no longer exists | Will not occur because the caller just verified presence; but `_find_dependents` and `_entrenchment` share `cur` and would propagate any SQL error unchanged. |

Errors are **not swallowed**; nothing is caught.

## Usage Patterns

- Called by the higher-level API/dispatcher when the caller wants to assert a contradiction between nodes. Typical usage: `api.add_nogood(["a", "b", "c"])` after `api._add_node_raw` etc. — always through the `PgApi` façade so `__exit__` will `rollback()` on exception.
- Because the transaction-management protocol is split between `add_nogood` (commit on success) and `PgApi.__exit__` (rollback on exception), the standard usage is:

  ```python
  with PgApi(conninfo, domain) as api:
      result = api.add_nogood([...])
  ```

  Using the raw instance (`api = PgApi(...)`; `try: api.add_nogood(...)`; `except: api.conn.rollback()`) is possible but on the caller.
- **Caller obligations**:
  1. Treat returned `changed` as best-effort ordering (BFS), not sorted.
  2. Don't assume the `nogood_id` is the canonical slug — inspect for `-N` suffixes when dedup matters.
  3. If a stale `_retracted` flag needs to be cleared, use `assert_node` (which removes it), not another `add_nogood`.

## Dependencies

- `json`, `datetime` (module-level imports)
- Internal methods on `self`:
  - `_find_culprits_internal` — premise discovery + entrenchment ranking.
  - `_entrenchment` — score used to break ties (premise-ness, source, dependencies, `beliefs_type`).
  - `_find_dependents` — JSON containment query against `rms_justifications`.
  - `_propagate` — BFS truth propagation (respects `_retracted` metadata).
  - `_log` — appends to `rms_propagation_log`.
- Tables: `rms_nodes`, `rms_nogoods`, `rms_propagation_log`.
- psycopg v3 semantics around `with conn.cursor() as cur`: closes the cursor, does **not** commit or roll back.

## Topics to Explore

- [function] `reasons/pg.py:_find_culprits_internal` — Decides which traced premises could resolve the contradiction, so backtracking changes the least.
- [function] `reasons/pg.py:_entrenchment` — The scoring heuristic that sorts "least entrenched first," determining which premise is sacrificed.
- [function] `reasons/pg.py:_propagate` — The BFS that turns a single retraction into a set of downstream truth-value changes, and how `_retracted` metadata halts re-assertion.
- [file] `tests/test_nogood_id.py` — Exercises the deterministic, content-based nogood-ID build (and its suffix collision path).
- [file] `tests/test_backtracking.py` — Exercises the dependency-directed culprit selection + fallback victim choice.

## Beliefs

- `nogood-id-is-content-based` — A nogood's ID is derived from `"-".join(sorted(node_ids))` prefixed with `nogood-`, with a numeric `-N` suffix appended only when that ID already exists in the domain.
- `add-nogood-requires-all-in` — Backtracking occurs only when every `node_id` in the nogood has `truth_value == 'IN'`; otherwise the method records the nogood and returns with `changed: []` and `backtracked_to: None`.
- `add-nogood-prefers-least-entrenched-premise` — When culprits exist, the victim is `culprits[0]["premise"]`, chosen by lowest `_entrenchment` score; otherwise the victim is the nogood member with the fewest `_find_dependents` results.
- `add-nogood-commits-once` — The transaction is committed exactly once per successful call, either at the early-return branch or at the end after propagation.
- `add-nogood-assumes-non-empty-node-ids` — An empty `node_ids` list passes existence checks and `all(...)` but crashes with `IndexError` in the fallback branch after the nogood row has been inserted, leaving the transaction dirty without an internal rollback.
