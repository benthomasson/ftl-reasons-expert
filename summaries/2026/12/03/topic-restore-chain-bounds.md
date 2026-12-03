---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Build a chain of retractions and restorations and verify the `max_passes = len(remaining) + 1` heuristic in `reasons/api.py:2137` never terminates early on a still-changing state.

# Understanding `max_passes = len(remaining) + 1` in `reasons/api.py`

## What the observations actually show

There's a mismatch between the line number in the question and the code. The observations show:

- **`reasons/api.py:2137`** falls inside `sync_agent(...)` (which starts around line 2088 per the 140-line read), not inside the `import_json` function that contains the heuristic.
- **`reasons/api.py:2209`** is where `max_passes = len(remaining) + 1` actually appears — inside `import_json(...)`.
- The same heuristic appears in **6 places**: `reasons/import_agent.py:197`, `reasons/import_beliefs.py:202`, `reasons/pg.py:2267`, `reasons/pg.py:2415`, `reasons/api.py:2209`, and `reasons/api.py:3957`.

The grep for `retract|restore|retraction|restoration` in `reasons/api.py` returned **zero matches**, and the same grep in tests returned **zero matches for `max_passes`/`len(remaining)`**. So the "chain of retractions and restorations" premise does not map onto this code — the heuristic is used for **topological import ordering**, not retraction/restoration state transitions.

The retraction tests that *do* exist (`tests/test_backtracking.py`) exercise `net.retract(...)` and `net.add_nogood([...])` on `Network` objects, which is a completely separate code path.

## What the heuristic actually does

In `import_json` (api.py ~2200), the pattern is a fixed-point topological sort:

```python
remaining = dict(data.get("nodes", {}))       # N nodes to import
added     = set(net.nodes.keys())             # already present
max_passes = len(remaining) + 1
for _ in range(max_passes):
    if not remaining:
        break
    next_remaining = {}
    for nid, ndata in remaining.items():
        if nid in added:
            skipped += 1
            continue
        # add only if all justification/outlist antecedents are in `added`
        ...
```

(This is the same shape used at `reasons/import_agent.py:197`, `reasons/import_beliefs.py:202`, `reasons/pg.py:2267/2415`, and `reasons/api.py:3957`.)

## Why `len(remaining) + 1` is sufficient — and where it can appear to "terminate early"

The safety argument rests on one invariant:

> **Each productive pass must add at least one node**, because the only signal that allows a node to be added is "its antecedents are in `added`," and `added` only grows.

Therefore:

- Let `N = len(remaining)` at the moment `max_passes` is computed.
- Emptying `remaining` requires at most `N` passes that each make progress (one net removal per pass is the worst case — the classic reversed-chain ordering A←B←C←...←Z adds exactly one node per pass).
- `N + 1` therefore leaves one full "spare" pass, covering off-by-one issues if the loop checks `remaining` *before* rebuilding `next_remaining`.

A pass that makes **zero** progress leaves `added` unchanged, which means no future pass could have made progress either (the dependency set didn't change). That is a genuine dead end — a cycle or a missing antecedent — and stopping there is correct, not "terminating early on a still-changing state."

**The only way the loop can exit with `remaining` non-empty after `max_passes` iterations** is:
1. There was at least one non-productive pass (dead end), **or**
2. `remaining` is not being reassigned to `next_remaining` (a bug in the unshown portion of the loop body).

## What the observations do NOT contain (needed to actually verify the heuristic)

The 140-line read cuts off inside the inner loop (right after `for j in ndata.get("justifications", []):`). To truly verify the heuristic, you would need to see:

1. **The tail of `import_json`** (roughly api.py:2219–2240) to confirm `remaining = next_remaining` is applied and whether unresolved nodes are reported.
2. **The `import_json` test coverage** — the grep shows no test referencing `max_passes` or `len(remaining)`, so no test currently pins this behavior.
3. **The retraction/restoration code** if the actual goal is a retract/restore stress test — that lives in `reasons/network.py` (`retract`, `add_nogood`, and whatever `restore` is called), not in `api.py`.

A correct verification test would not use `retract`/`add_nogood` (wrong path); it would build a **reversed dependency chain** in the JSON payload (e.g., `z` depends on `y` depends on `x` …, with dict insertion order reversed) and assert that after `import_json`:
- `nodes_imported == N`
- `skipped == 0`
- no node is left in `remaining` (i.e., the loop did not need a pass beyond `N + 1`).

## Topics to Explore

- [function] `reasons/api.py:import_json` — The actual function containing the `max_passes` heuristic (line 2209); read past line 2219 to confirm `remaining = next_remaining` and how unresolved nodes are surfaced.
- [file] `reasons/import_agent.py` — Contains the same `max_passes = len(remaining) + 1` pattern at line 197; compare to confirm the invariant is duplicated identically.
- [file] `reasons/pg.py` — Two more copies of the pattern at lines 2267 and 2415; check whether the Postgres-side loop differs (batch semantics, connection behavior).
- [function] `reasons/network.py:retract` — The real retraction entry point used by `tests/test_backtracking.py`; verify whether a paired "restore" exists and whether it interacts with `import_json` at all.
- [general] `topological-sort-invariant` — Why "one node per pass" bounds the loop; useful for writing a worst-case reversed-chain regression test.

## Beliefs

- `max-passes-heuristic-is-in-import-not-sync-agent` — The `max_passes = len(remaining) + 1` heuristic is located in `import_json` (`reasons/api.py:2209`) and five other import/pg functions; line 2137 is inside `sync_agent` and has no `max_passes` reference.
- `max-passes-bounds-topological-import` — The loop is a fixed-point topological import; `N + 1` passes suffice because each productive pass removes at least one of the `N` initial `remaining` nodes.
- `zero-progress-pass-is-a-dead-end` — A pass that adds no nodes can never be followed by a productive pass (the `added` set is unchanged), so stopping after `max_passes` with non-empty `remaining` indicates a cycle or missing antecedent rather than premature termination.
- `retraction-restoration-paths-differ-from-import` — `net.retract(...)` and `net.add_nogood(...)` exercised in `tests/test_backtracking.py` operate on the `Network` layer and do not touch the `max_passes` loop.
- `no-tests-cover-max-passes-heuristic` — Grep for `retract|restore|retraction|restoration|max_passes|len(remaining)` in tests returned zero matches, so the heuristic currently has no direct regression test.
