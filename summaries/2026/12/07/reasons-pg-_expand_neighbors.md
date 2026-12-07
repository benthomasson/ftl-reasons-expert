---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _expand_neighbors in reasons/pg.py

## `_expand_neighbors` — 1-hop neighborhood expansion for search results

### Purpose

Given the IDs of nodes that matched a search, produce the set of their immediate graph neighbors ("1 hop") and return their full records, filtered by visibility. It exists to make `search()` results more useful: a matched belief is shown alongside what it depends on and what depends on it, so a caller can see surrounding context without a second round-trip. It is a private read-only helper in `PgApi`, the PostgreSQL-native backend.

### Contract

**Preconditions**
- `cur` is an open psycopg cursor inside an active transaction (the caller `search()` opens it with `with self.conn.cursor() as cur:`). This function never commits.
- `matched_ids` is a *list* of node-id strings. It is passed directly to `= ANY(%s)`, so psycopg must be able to adapt it as a Postgres array — psycopg adapts `list`/`tuple`, not arbitrary iterables such as `set`. `search()` always passes a list comprehension.
- `visible_to` is either `None` or a collection that supports `in` (e.g. a `list`/`set` of access-tag strings).
- Each fetched node's `metadata` is a JSON object (dict or JSON string). The schema defaults `metadata` to `'{}'` but does not mark it `NOT NULL`, so a `NULL` metadata on a visible-filtered call would raise `AttributeError` in `_is_visible`.

**Postconditions**
- The return value is a list of dicts, each with exactly `id`, `text`, `truth_value`, `source`, `metadata`.
- No returned ID is in `matched_ids`.
- All returned IDs belong to `self.domain_id`.
- If `visible_to` is not `None`, every returned node passes `_is_visible` (all of its `access_tags` are contained in `visible_to`).
- Ordering is `ORDER BY id` (ascending by text id).
- Metadata is normalized to a Python dict whenever it was stored/returned as a string.

**Invariants**
- Read-only: no `INSERT/UPDATE/DELETE`, no logging, no commits/rollbacks.
- `neighbor_ids` is a `set`, so duplicates from multiple justifications or from both directions are collapsed before the single fetch query.
- Missing/dangling referenced IDs are silently dropped by the `domain_id = %s AND id = ANY(%s)` fetch (no error).

### Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `cur` | psycopg cursor | Caller-owned cursor; function never commits. Must be usable for multiple `execute` calls. |
| `matched_ids` | `list[str]` | IDs of matched nodes. Empty list is permitted and short-circuits: the antecedent query is skipped, `_find_dependents` returns `set()` immediately, function returns `[]`. |
| `visible_to` | `None` or collection of strings | When not `None`, used with `_is_visible(metadata, visible_to)`, which requires **all** of a node's `access_tags` to be present in `visible_to` (AND semantics). |

### Return Value

- `[]` if there are no neighbors or every neighbor is filtered out by visibility or by the domain scoping.
- Otherwise a list of dicts (see postconditions). The caller (`search`) either embeds them in its `dict` result or hands them to `_format_results`, whose formatters read `n["id"]`, `n["text"]`, `n["truth_value"]`, and `n["source"]` — so every returned dict carries those keys.
- Callers do **not** get an error when referenced nodes are missing; they simply do not appear.

### Algorithm (step by step)

1. **Upstream (dependencies).** If `matched_ids` is non-empty, query `rms_justifications` for rows whose `node_id` is in `matched_ids`, selecting the `antecedents` JSONB arrays. For each row, if the value came back as a `str`, run `json.loads` (defensive; psycopg3 normally returns JSONB as native Python lists). `neighbor_ids.update(ants)` unions all antecedent IDs into the neighbor set. Note: only the anchors' **antecedents** are collected here — the anchors' own `outlist` targets are not.
2. **Downstream (dependents).** Call `self._find_dependents(cur, matched_ids)`. Internally that method runs one query per ID looking for justification rows where `antecedents @> '["<id>"]'` **or** `outlist @> '["<id>"]'` and returns the `node_id` (i.e., the *owner* of the justification). The union is added to `neighbor_ids`. So "dependents" includes any node that references a matched node either positively (as antecedent) or negatively (as an outlist/unless).
3. **Remove self.** `neighbor_ids -= set(matched_ids)` — anchors are never returned as their own neighbors.
4. **Short-circuit.** If `neighbor_ids` is now empty, return `[]` immediately without a second round-trip.
5. **Single fetch.** `SELECT id, text, truth_value, source, metadata FROM rms_nodes WHERE domain_id = %s AND id = ANY(%s) ORDER BY id`, passing `list(neighbor_ids)`. The `domain_id` predicate means cross-domain or nonexistent references are dropped silently.
6. **Materialize.** For each row: tuple-destructure, `json.loads` metadata if it is a string, apply `_is_visible` when `visible_to is not None` (skip non-visible rows), and append the 5-key dict.
7. **Return** the resulting list.

### Side Effects

- Reads only. No mutations, no log rows, no commits or rollbacks.
- Issues **at least two** SQL statements (antecedents query, then fetch), plus `N = len(matched_ids)` statements inside `_find_dependents` (one per matched ID — a per-ID loop, not a single batched `ANY` query).
- The caller's transaction sees consistent state; no MVCC surprises beyond that.
- Notably, `_find_dependents` does `len(matched_ids)` separate queries, so this helper's query count is `O(1 + |matched_ids|)`.

### Error Handling

- **Propagates** any psycopg exception (connection, SQL syntax, type adaptation failure) — there is no try/except. `matched_ids` passed as a `set` could surface as an adaptation error depending on psycopg adaptation.
- **Defensive JSON parsing**: `json.loads` is attempted only when the column returns a string; malformed JSON there raises `json.JSONDecodeError`.
- **Swallows** missing references: IDs not present in `rms_nodes` for this domain simply produce no row and are omitted without error.
- **Swallows** visibility: disabled rows are dropped, not surfaced.
- **Potential latent failure**: if a fetched row's `metadata` is SQL `NULL` and `visible_to is not None`, `_is_visible(None, ...)` calls `None.get(...)` → `AttributeError`. Not guarded.

### Usage Patterns

Only one production caller: `search()`. It chooses matched rows (after applying `include_out` and `visible_to` filtering in Python), builds `matched_ids = [m["id"] for m in matched]`, opens a **new** cursor block, and calls `_expand_neighbors(cur, matched_ids, visible_to)`. The result is either returned as `{"results": matched, "neighbors": neighbors, "count": ...}` for `format="dict"`, or fed to `_format_results` for markdown/json/minimal/compact output. Caller obligations:

- Keep the cursor open and the transaction consistent.
- Pass `matched_ids` as a `list`.
- Assume returned metadata is a dict and visibility has already been applied.

### Dependencies

- **Internal**: `PgApi._find_dependents` (downstream lookup), `PgApi._is_visible` (access-tag AND check), `self.domain_id` (tenant scoping).
- **External**: `json` (JSONB parsing fallback), the caller's psycopg `cursor`, and the schema tables `rms_justifications` (columns `node_id`, `antecedents`, `outlist` — JSONB) and `rms_nodes` (`id`, `text`, `truth_value`, `source`, `metadata`).

### Assumptions not enforced by the type system

- `matched_ids` must be `list`-shaped for `= ANY(%s)`.
- `metadata` is non-null for nodes that survive `visible_to` filtering.
- Neighbor expansion is intentionally asymmetric: anchors' own **outlist** targets are **not** pulled in unless they also reference the anchor — the code only reads `antecedents` for anchors and "who references me" (both antecedents and outlist) for dependents.
- Referential integrity at the JSON level is assumed at insert time via `_validate_refs`, but expansion tolerates dangling refs silently.
- `visible_to` filtering is done in Python *after* fetching — matching the pattern elsewhere in this class, but meaning the DB does not enforce visibility.

## Topics to Explore

- [function] `reasons/pg.py:_find_dependents` — Defines the "downstream" half of the neighborhood; note it's a per-ID loop, not a batched `ANY`, which affects the query count of `_expand_neighbors`.
- [function] `reasons/pg.py:search` — The sole caller; shows how `matched_ids` are selected, filtered by `include_out`/`visible_to`, and how neighbors are formatted.
- [function] `reasons/pg.py:_is_visible` — The AND-semantics access-tag check applied to every neighbor; also the source of the `metadata is None` latent bug.
- [file] `reasons/api.py` — The in-memory counterpart; compare its neighbor-expansion behavior to confirm whether the antecedent-only (not outlist) asymmetry matches the reference implementation.
- [general] `outlist-neighbor-semantics` — Decide whether anchors' `outlist` targets should be included as neighbors; if yes, this function needs an extra branch.

## Beliefs

- `expand-neighbors-is-read-only` — `_expand_neighbors` performs only SELECTs and never commits, rolls back, or logs; it relies on the caller's open transaction.
- `expand-neighbors-excludes-matched-ids` — The returned neighbor list never contains any ID present in `matched_ids` because of the explicit set subtraction.
- `expand-neighbors-follows-antecedents-not-outlist` — Expansion pulls anchors' `antecedents` and all dependents referencing the anchors, but not outlist targets owned by the anchors themselves.
- `expand-neighbors-requires-list-for-any-param` — `matched_ids` is passed directly to `= ANY(%s)`, so callers must supply a list (psycopg-adaptable), not an arbitrary iterable.
- `expand-neighbors-scoped-to-domain` — The fetch filters by `self.domain_id`, so referenced IDs that don't exist in the current domain are silently omitted.
