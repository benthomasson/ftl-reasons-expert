---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explains how `neighbor_ids` is computed and why matched/neighbor disjointness matters.

## How `neighbor_ids` Is Computed

There are two parallel implementations of the same algorithm — one inside the PostgreSQL backend (`reasons/pg.py`) and one inside the in-memory / API layer (`reasons/api.py`). Both follow the same recipe.

### Step-by-step (PG version)

`reasons/pg.py:3542` defines `_expand_neighbors(self, cur, matched_ids, visible_to)`, whose docstring at line 3543 is literally *"Expand matched nodes to include 1-hop neighbors."* Inside:

1. **Initialize an empty set** — `neighbor_ids = set()` (`pg.py:3545`).
2. **Add antecedents** (nodes a matched node *depends on*) — the comment at `pg.py:3547` says *"Get justifications for matched nodes (dependencies)"*. The query bound to `(pid, matched_ids)` at `pg.py:3552` fans out to `neighbor_ids.update(ants)` at `pg.py:3558`.
3. **Add dependents** (nodes that *reference* a matched node) — `dep_ids = self._find_dependents(cur, matched_ids)` (`pg.py:3561`), then `neighbor_ids.update(dep_ids)` (`pg.py:3562`). Comment at `pg.py:3560`: *"Get dependents (nodes that reference matched nodes)"*.
4. **Subtract the matched set** — the pivotal line: `neighbor_ids -= set(matched_ids)` (`pg.py:3565`), under the comment *"Remove already-matched"* (`pg.py:3564`).
5. **Bail out early if there is nothing to expand** — `if not neighbor_ids:` (`pg.py:3567`).
6. **Fetch full neighbor nodes** — final query bound to `(pid, list(neighbor_ids))` at `pg.py:3574`, then materialized into the `neighbors = []` list (`pg.py:3576`, `pg.py:3583`) and returned at `pg.py:3587`.

These `neighbors` are then returned alongside `matched` in `search()` — `pg.py:791` calls `_expand_neighbors(...)`, and `pg.py:794` returns `{"results": matched, "neighbors": neighbors, "count": len(matched)}`.

### Step-by-step (API version, `reasons/api.py`)

Same shape, slightly different plumbing:

- `neighbor_ids = set()` — `api.py:3195`
- `neighbor_ids.add(ant_id)` — `api.py:3207` (adds each matched node's antecedents)
- `neighbor_ids.add(dep_id)` — `api.py:3211` (adds each dependent)
- `neighbor_ids -= set(matched_ids)` — `api.py:3217` (the disjointness step)
- A **post-filter** runs at `api.py:3221` and `api.py:3226-3227` using set comprehensions (`{nid for nid in neighbor_ids ...}`) — likely a visibility / permission filter, though the exact predicate is not in the observation snippet.
- The set is then handed to every formatter: `_format_json` (`api.py:3232`), `_format_minimal` (`api.py:3234`), `_format_compact` (`api.py:3236`), `_format_markdown` (`api.py:3238`).

So: **`neighbor_ids` = (antecedents ∪ dependents of matched nodes) − matched nodes**, optionally filtered for visibility.

## Why Matched / Neighbor Disjointness Matters

The set-difference at `pg.py:3565` and `api.py:3217` is not cosmetic. It's a load-bearing contract:

1. **Output IDs must be unique.**
   `_format_names_only` at `api.py:3434` does `all_ids = list(matched_ids) + sorted(neighbor_ids)` (`api.py:3436`). This is a plain list concatenation — if `neighbor_ids ⊆ matched_ids` were allowed, the same node ID would appear twice in the names output. The `-=` step is the guarantee that keeps this correct.

2. **"Matched" and "neighbor" mean different things semantically.**
   Matched nodes are the *query hits* — the things the user actually searched for. Neighbors are *context* — 1-hop nodes fetched to help the caller reason about the matched nodes. Co-mingling them would (a) double-count, and (b) let a context node masquerade as a real hit in `_format_json` (`api.py:3385`) / `_format_compact` (`api.py:3422`), where each set is rendered under its own heading (`api.py:3374` / `api.py:3415` show `if neighbor_ids:` gates for the neighbor section).

3. **`count` is defined as the length of matched, not of matched+neighbors.**
   `pg.py:794` returns `"count": len(matched)`. If neighbors overlapped with matched, downstream callers that assume `results` have `count` unique items would be subtly wrong; if the implementation ever *added* neighbors to results, the count would inflate. The `-=` keeps `count == len(results) == len(unique matched)`.

4. **Formatter invariants.**
   Every formatter (`_format_markdown` @ `api.py:3354`, `_format_json` @ `api.py:3385`, `_format_minimal` @ `api.py:3410`, `_format_compact` @ `api.py:3422`) iterates `sorted(neighbor_ids)` separately from `matched_ids` and prints them as two distinct sections. Disjointness is what makes "section A + section B == full payload" true without de-dup logic at every call site.

## What's Not Visible in the Observations

- The exact predicate in the `api.py:3221` / `api.py:3226-3227` set comprehensions (a `visible_to` filter, presumably, mirroring `_expand_neighbors`'s third argument).
- The body of `_find_dependents` (`pg.py:3561` call site — definition not shown).
- Whether `/search` callers (outside these modules) rely on the disjointness invariant downstream, e.g. when merging results with neighbors into a graph.

## Topics to Explore

- [function] `reasons/pg.py:_expand_neighbors` — Read the full body including the two SQL queries so you can see the antecedent and dependent joins
- [function] `reasons/api.py:_format_names_only` — The concatenation at `api.py:3436` is the clearest example of why disjointness is required
- [function] `reasons/pg.py:search` — The 760–796 range shows how `matched_ids` are produced and then expanded
- [file] `reasons/api.py` — Lines 3195–3238 contain the in-memory twin of the PG logic plus a visibility filter that isn't documented here
- [general] `visibility-filtering-in-neighbor-expansion` — Determine what the `visible_to` argument threads through and whether it can accidentally re-introduce matched IDs

## Beliefs

- `matched-and-neighbors-are-disjoint-by-construction` — Both backends enforce disjointness with an explicit set difference (`pg.py:3565`, `api.py:3217`)
- `neighbor-expansion-is-bidirectional` — Neighbors are the union of antecedents (dependencies) and dependents (things that reference the match), per `pg.py:3561-3562` and `api.py:3207-3211`
- `neighbor-expansion-is-one-hop` — The docstring at `pg.py:3543` explicitly scopes expansion to "1-hop neighbors"
- `search-count-excludes-neighbors` — `pg.py:794` returns `"count": len(matched)`, so neighbor nodes never inflate the reported result count
- `neighbor-ids-feed-all-formatters` — All five output formatters in `reasons/api.py` (`_format_json`, `_format_minimal`, `_format_compact`, `_format_markdown`, `_format_names_only`) consume `neighbor_ids`, so the disjointness invariant is load-bearing for every output format
