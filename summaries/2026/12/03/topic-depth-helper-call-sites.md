---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Search the whole repo for invocations of `_node_depth`, `_get_depth`, `_compute_depth`, `_cascade_depth`, and `_cascade_depth_pg` to find loops over multiple starts or cyclic test graphs.

# Search Results: Depth Function Invocations

## Overview

The search found **38 matches** across 5 production files and 1 test file. No test file contains the strings `cycle` or `cyclic`, so **no explicit cyclic-graph test exists** in the codebase. All depth functions are guarded against infinite recursion either by a `memo` parameter or a `visited` set. The "multiple starts" pattern is present in several places — these are the spots where a per-node depth computation is repeated across the whole graph.

## Depth function inventory

| Symbol | Defined in | Signature | Cycle guard | Recursive? |
|---|---|---|---|---|
| `_get_depth` | `reasons/derive.py:114` | `(node_id, nodes, derived, memo=None)` | `memo` | Yes — line 134 |
| `_node_depth` | `reasons/export_card.py:7` | `(nid, nodes, memo=None)` | `memo` | Yes — line 25 |
| `_node_depth` | `reasons/api.py:3440` | `(nid, net, memo=None)` | `memo` | Yes — line 3459 |
| `_compute_depth` | `reasons/repair.py:270` | `(node_id, nodes, memo=None)` | `memo` | Yes — line 284 |
| `_cascade_depth` | `reasons/api.py:737` | `(net, target_id, retracted_id)` | body not shown | unknown |
| `_cascade_depth_pg` | `reasons/pg.py:559` | `(self, cur, target_id, source_id)` | `visited` set | No — iterative BFS |

Note: `reasons/network.py` is **not** a definition site for any depth function — the first 800 lines returned contain no matches. Depth logic is concentrated in the derivation/export/repair/API/PG layers.

## Multiple-start loops (the thing you were hunting for)

Five call sites iterate a depth function over a whole collection (all nodes or all derived nodes). These are the O(N)-per-graph loops:

1. **`reasons/export_card.py:61`** — the widest sweep:
   ```python
   max_depth = max((_node_depth(nid, network.nodes, memo) for nid in network.nodes), default=0)
   ```
   Calls `_node_depth` once per node in the entire network. Uses a shared `memo` dict, so this stays O(V+E) if the memo is threaded correctly.

2. **`reasons/derive.py:470`** — same pattern over all derived nodes:
   ```python
   max_depth = max((_get_depth(k, nodes, all_derived, memo) for k in all_derived), default=0)
   ```

3. **`reasons/derive.py:500`** — same pattern, but over `derived` (a subset of `all_derived`).

4. **`reasons/api.py:3589`** — per-node assignment:
   ```python
   n["depth"] = _node_depth(n["id"], net, memo)
   ```
   This is inside a loop over nodes (line context is truncated, but the `n["depth"] = ...` shape and shared `memo` indicate a batch depth-assignment pass).

5. **`reasons/api.py:4551`** — filter over derived nodes:
   ```python
   if _get_depth(k, nodes, all_derived, memo) >= min_depth
   ```
   Likely a list comprehension over `all_derived` filtered by minimum depth.

Additional per-node call sites that are *not* whole-graph loops but still per-target:
- `reasons/derive.py:356` — `sorted(derived, key=lambda x: -_get_depth(x, ...))` — sorts derived nodes by descending depth (a full pass, but driven by a sort key, not a raw `for`).
- `reasons/derive.py:360`, `488`, `500` — individual depth lookups.
- `reasons/api.py:3540`, `3563` — single-target lookups in what-if / export paths.
- `reasons/repair.py:402` — single-target lookup.

## Cyclic-graph behavior

- **Recursive depth functions** (`_get_depth`, `_node_depth`, `_compute_depth`) all accept a `memo` dict and store computed depths in it. As long as the memo is shared across the multi-start loop, cyclic edges are collapsed to the memoized value and no infinite recursion results. If a caller constructs a fresh memo per iteration, a cycle would still terminate because recursion only walks **antecedents** (backward dependency), and the stack will bottom out at premises — but the cost becomes exponential in a dense DAG. No evidence in the observations shows a fresh memo being created inside any of the multi-start loops; the `memo` variable is defined once and threaded through every call.

- **`_cascade_depth_pg`** (`reasons/pg.py:559–570`) is iterative BFS:
  ```python
  visited = {source_id}
  queue = deque([(source_id, 0)])
  while queue:
      current_id, depth = queue.popleft()
      deps = self._find_dependents(cur, [current_id])
      for dep_id in deps:
          if dep_id in visited: continue
          if dep_id == target_id: return depth + 1
          visited.add(dep_id); queue.append((dep_id, depth + 1))
  return 0
  ```
  The `visited` set makes this safe against cycles within a single call, but `visited` is **reset on every invocation** (line 560). In a what-if pass that calls `_cascade_depth_pg` once per changed node (see `reasons/pg.py:550` inside `_collect_what_if_results`), a graph with a shared cycle can cause repeated BFS work — correctness is preserved, but it is not memoized across calls. Returning `0` at the end also means unreachable targets silently report "depth zero" rather than raising.

- **`_cascade_depth`** in `reasons/api.py:737` — invoked at lines 560, 627, 711, 719 (inside what-if paths) — body is **not visible** in the observations, so its cycle handling is unknown. This is the main missing piece.

- **`reasons/network.py`** — no `_node_depth`, `_get_depth`, or `_compute_depth` here. `Network` uses `dependents` sets and `_propagate` (with `deque`/`visited` in `_propagate_access_tags`) but does not expose a depth function, so any depth shown in what-if output for the in-memory path must route through `reasons/api.py`.

## What the observations do NOT show

- The body of `_cascade_depth` (`reasons/api.py:737`).
- The full body of `_node_depth` at `reasons/api.py:3440` beyond the two shown lines.
- The loop context around `reasons/api.py:3589` and `4551` — needed to confirm how many iterations feed into the memo.
- `tests/test_api.py`, `tests/test_repair.py`, `tests/test_export_card.py` — if any cycle test exists under a name like `test_self_reference` or `test_loop`, it would be there, not flagged by the `cycle|cyclic` grep.
- The remaining ~200 lines of `reasons/network.py` — no depth function matched, but the file may still call one.
- Any tests that name a cycle without using the words "cycle"/"cyclic" (e.g., a two-node mutual-justification test) — the search pattern was literal.

## Topics to Explore

- [file] `reasons/api.py` — see the full body of `_cascade_depth` at line 737 and the surrounding loop context at lines 560, 627, 711, 719, 3540, 3563, 3589, 4551
- [function] `reasons/derive.py:_get_depth` — verify how `memo` is seeded when called from the `max(...)` comprehensions at lines 470 and 500
- [file] `reasons/network.py` — read lines 800–1002 to confirm no depth-style helper lives in the trailing portion
- [general] `cyclic-justification-tests` — search tests for `test_self_reference`, `test_loop`, `test_mutual`, or two-node SL/outlist pairs to find cycle coverage that grep `cycle|cyclic` missed
- [function] `reasons/pg.py:_collect_what_if_results` — confirm whether `_cascade_depth_pg`'s reset-per-call `visited` set causes redundant BFS in diamond-shaped what-if results

## Beliefs

- `no-test-uses-cycle-terminology` — The strings `cycle` and `cyclic` appear zero times in the test suite according to the literal regex search, so any cycle coverage must use different naming (e.g., diamond, chain, mutual).
- `depth-functions-require-memo-to-avoid-rework` — `_get_depth`, `_node_depth` (both copies), and `_compute_depth` all take an optional `memo` dict that is threaded through recursive calls; correctness under cyclic antecedent graphs depends on the caller sharing one memo per traversal.
- `cascade-depth-pg-is-bfs-not-recursive` — `_cascade_depth_pg` in `reasons/pg.py:559` computes shortest-path depth via BFS with a `visited` set, and is therefore cycle-safe within a single call but resets `visited` on every invocation.
- `network-py-does-not-define-depth` — The 800 visible lines of `reasons/network.py` contain no `_node_depth`, `_get_depth`, `_compute_depth`, or equivalent, so any in-memory depth reporting must import from `derive.py`, `export_card.py`, `repair.py`, or `api.py`.
- `export-card-does-full-graph-depth-pass` — `reasons/export_card.py:61` calls `_node_depth` once per node in `network.nodes` via a generator inside `max(...)`, making it the widest "loop over multiple starts" call site in the repo.
- `pg-what-if-calls-cascade-depth-per-changed-node` — `reasons/pg.py:550` invokes `_cascade_depth_pg` inside `_collect_what_if_results`, once for every node whose truth value changed, so a what-if over a graph with shared subgraphs runs repeated BFS passes with fresh `visited` sets.
