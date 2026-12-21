---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: _merge_ranked in reasons/api.py

# `_merge_ranked`

`_merge_ranked(ranked_lists: list[list[str]]) -> list[str]` is a small, **pure rank-fusion helper**. It merges several ranked lists of node IDs — one per search "alternative" — into a single ranked list. It exists to serve the OR search mode: when `search()` receives a query containing pipes (`"auth|cache"`), each pipe-delimited term is run independently through FTS5 (or the substring fallback), producing one ranked result list per term. This function decides how those lists combine into one ordering.

## 1. Purpose

The `search()` API promises ranked results. For single-term queries, FTS5's `ORDER BY rank` provides the ranking. For OR queries, there are *multiple* rankings that must be reconciled: a node might match one term at position 3, another term at position 0, or several terms at once. `_merge_ranked` implements a deterministic fusion rule:

1. **Best position wins** — a node is ranked by its smallest position in any list.
2. **Consensus breaks position ties** — a node found by more alternatives comes first.
3. **Alternative priority breaks remaining ties** — a node whose best position came from an earlier alternative (earlier term in the user's query) comes first.
4. **ID is the final tiebreaker** — guarantees a total, deterministic order.

## 2. Contract

**Preconditions**
- `ranked_lists` is a list of lists of node-ID strings.
- Each inner list is ordered by relevance (index = rank, 0 = best).
- Each inner list contains **no duplicate IDs** (see Assumptions below — this is *not* enforced).

**Postconditions**
- The output contains exactly the set of *distinct* IDs appearing anywhere in the input — deduplication is implicit, since results are keyed into the `best` dict.
- Ordering follows the four-level key described above.
- Inputs are not mutated; no external state is touched.

**Invariants**
- Determinism: identical input always yields identical output. Because the ID itself is the last sort-key component and IDs are unique, no two sort keys are ever equal — the result is a strict total order.
- Empty in, empty out: `[]` (or all-empty inner lists) yields `[]` with no special-casing.

**Assumptions not enforced by the type system**
- `hits` counts *occurrences*, not *distinct alternatives*. A duplicated ID within one inner list would inflate that node's consensus count, silently breaking the "found by more alternatives" semantics.
- The caller's lists actually encode relevance. This holds for the FTS path (`ORDER BY rank`), but only *weakly* for the substring fallback (`_substring_search` returns IDs in alphabetical order — those "positions" are alphabetical, not relevance).
- All elements are mutually comparable strings; mixed types would raise `TypeError` inside the sort.
- Outer-list index is meaningful (alternative priority = term order in the user's OR query).

## 3. Parameters

| Parameter | Type | Meaning |
|---|---|---|
| `ranked_lists` | `list[list[str]]` | One ranked ID list per search alternative. Index in the outer list = alternative priority; index in the inner list = rank position. |

Edge cases:
- Empty outer list → `[]`.
- Empty inner lists → contribute nothing.
- A single list → the function acts as a deduplicating identity (output = input order, first occurrence kept).
- In practice each list is capped at 200 IDs by `_fts_query`'s default `limit=200` — but only on the FTS path; the substring fallback is uncapped.

## 4. Return Value

A flat `list[str]` of unique node IDs in merged rank order. Never `None`, never raises on well-formed input. The caller (`search()` via `_or_search`) treats `[]` as "no results" and returns the string `"No results found."` — this function itself has no error sentinel.

## 5. Algorithm

**Phase 1 — accumulate (O(N), N = total IDs across all lists):**

```python
for alt, ids in enumerate(ranked_lists):
    for pos, nid in enumerate(ids):
        hits[nid] = hits.get(nid, 0) + 1
        if nid not in best or (pos, alt) < best[nid]:
            best[nid] = (pos, alt)
```

- `hits[nid]` — how many times `nid` appeared (assumed = number of alternatives that matched it).
- `best[nid]` — the lexicographically minimal `(pos, alt)` tuple seen: the node's best position, and the earliest alternative achieving it.

Subtle point: because `alt` only increases during iteration, the tuple comparison `(pos, alt) < best[nid]` reduces in practice to `pos < best[nid][0]` — a later alternative can never win an equal-position tie. The tuple form makes the priority (position first, alternative second) explicit and defensive.

**Phase 2 — sort (O(K log K), K = distinct IDs):**

```python
sorted(best, key=lambda nid: (best[nid][0], -hits[nid], best[nid][1], nid))
```

The key packs four ordering levels into one ascending sort. Note the `-hits[nid]` trick: since the tuple mixes ascending and descending desires, the count is negated to embed "more hits first" into an ascending comparison. `best[nid][1]` is the alternative *where the best position occurred*, not the first alternative that found the node at all.

**Worked example:**

```python
_merge_ranked([
    ["auth-a", "auth-b", "auth-c"],    # alt 0: results for "auth"
    ["auth-b", "cache-a", "auth-a"],   # alt 1: results for "cache"
])
```

Accumulated state:

| ID | `best` | `hits` | Sort key |
|---|---|---|---|
| auth-a | (0, 0) | 2 | (0, -2, 0, "auth-a") |
| auth-b | (0, 1) — pos 0 in alt 1 beats pos 1 in alt 0 | 2 | (0, -2, 1, "auth-b") |
| cache-a | (1, 1) | 1 | (1, -1, 1, "cache-a") |
| auth-c | (2, 0) | 1 | (2, -1, 0, "auth-c") |

Result: `["auth-a", "auth-b", "cache-a", "auth-c"]`. The two-term matches lead; `auth-a` beats `auth-b` only via the alternative-index tiebreak (both at position 0 with 2 hits). Note what this example also shows: a node matched by *every* term at position 2 would still rank *below* a node matched once at position 0 — consensus never overrides rank, it only breaks rank ties.

## 6. Side Effects

**None.** The function is pure: no I/O, no database access, no global or argument mutation. This is notable in a module where nearly every public function opens a SQLite database or a cached `Network` via `_with_network`.

## 7. Error Handling

No exceptions are raised deliberately and no error values are returned. The only possible failure is an incidental `TypeError` from malformed input (non-comparable elements), which would surface from the tuple comparisons. Type hints are not checked at runtime.

## 8. Usage Patterns

There is exactly one caller, `_or_search`, reachable only from `search()` when the query contains `|`, `regex=False`, and the PostgreSQL backend is not in use (the `pg_conninfo` path dispatches before the OR branch):

```
search("auth|cache", ...)
  → _or_search(query, db_path, net)
      → _fts_search("auth", db_path)   # FTS5, ≤200 rows, ORDER BY rank
        (fallback: _substring_search)  # alphabetical order, uncapped
      → _fts_search("cache", db_path)
      → _merge_ranked(ranked_lists)
  → matched_ids
      → namespace/visibility/tag filtering
      → OUT-node filtering (with out_hidden bookkeeping)
      → optional re-sort, offset/limit pagination
      → neighbor BFS expansion
      → formatting (markdown/json/minimal/compact/names-only)
```

Caller obligations:
- Supply relevance-ordered, duplicate-free lists.
- Interpret the output as *ranked*, and preserve that order downstream — which `search()` does only when `sort="relevance"` (the default); `sort="newest"/"oldest"` re-sorts by `created_at` and **discards** the fusion ranking.
- Handle membership validation downstream: `_merge_ranked` never checks that IDs exist in `net.nodes`. `search()`'s OUT-filter drops unknown IDs when `include_out=False`, but with `include_out=True` and `visible_to=None` a stale FTS-index ID could in principle reach the formatters (which index `net.nodes[nid]` directly) — a latent `search()`-level concern, not this function's.

## 9. Dependencies

- **Runtime:** none — pure built-ins (`dict`, `sorted`, `enumerate`). No module imports.
- **Implicit:** the semantics of the data produced by `_fts_search` / `_substring_search` via `_or_search` (relevance ordering, uniqueness, the 200-row FTS cap).
- **Tests:** `tests/test_api.py` is the related test file for this API surface.

## Topics to Explore

- [function] `reasons/api.py:_or_search` — The sole caller; shows how pipe-delimited terms become per-alternative lists and when the substring fallback engages.
- [function] `reasons/api.py:_fts_search` — Produces the rankings (FTS5 `ORDER BY rank`, 200-row cap, stop-word filtering, progressive relaxation) whose position semantics the merge interprets.
- [function] `reasons/api.py:search` — The downstream consumer; where merged order meets filtering, `sort="newest"/"oldest"` re-sorting, pagination, and neighbor expansion.
- [file] `tests/test_api.py` — The test suite covering the search API, including OR-query behavior.
- [general] `rank-fusion` — The information-retrieval technique this mirrors (compare reciprocal rank fusion and Borda-count variants) to evaluate whether "best position first" is the right fusion rule for this use case.

## Beliefs

- `_merge_ranked-is-pure` — Performs no I/O and mutates neither its arguments nor global state; output depends solely on the input lists.
- `_merge_ranked-contains-deduplication` — Every distinct node ID in the input appears exactly once in the output, at its best-accumulated position.
- `_merge_ranked-implements-consensus-tiebreak` — Hit count orders nodes only when their best positions are equal; a better position always outranks a higher hit count.
- `_merge_ranked-requires-unique-inner-lists` — `hits` counts occurrences, so duplicate IDs within a single input list would inflate that node's consensus score; this precondition is assumed, not enforced.
- `_or_search-requires-_merge_ranked` — `_or_search` is the only caller, so the function is reachable solely through pipe-syntax OR search on the SQLite backend with regex mode disabled.
