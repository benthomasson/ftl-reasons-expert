---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Whether nogoods are assertions applied at add-time, constraints re-checked during propagation, or both; this determines which of the two proposed tests is the "correct behavior" baseline.

# Are nogoods add-time assertions, propagation-time constraints, or both?

**Short answer: Both — but only the "add-time" half is directly evidenced by the observations. Nogoods are stored persistently *and* applying one can synchronously change truth values at add-time. The "re-checked during propagation" half is architecturally implied by the persistence model but is not directly observable in the gathered snippets.**

## What the observations actually show

### 1. Add-time application is confirmed

- `reasons/api.py:1850` — `changed = net.add_nogood(node_ids)`. The return value is captured in a variable literally called `changed`. A pure-storage `add_nogood` would return `None` or a stored ID; the name and capture strongly signal that calling `add_nogood` can flip node truth values synchronously.
- `reasons/api.py:6277` — the docstring/comment for `propose_nogood` says: *"On accept, calls add_nogood() which triggers dependency-directed …"* (truncated). That is the classic RMS retraction cascade being triggered at add time.
- `reasons/api.py:6583` — `nogood_result = add_nogood(nogood_node_ids, db_path=db_path)` — the propose/accept flow captures the result of the propagation that `add_nogood` produces.
- `reasons/mcp_server.py:223–232` — `nogood()` is a thin wrapper that returns `api.add_nogood(...)` directly, implying the returned dict is meaningful (contains propagation outcome), not just an ID.

This rules out a "pure assertion that raises if nodes are IN" model (the design is retraction-based, not fail-fast), and it also rules out a "silently store, do nothing" model.

### 2. Persistence is confirmed

`Network.nogoods` is a first-class, persisted collection:

- `reasons/compact.py:50, 83` iterate `network.nogoods`
- `reasons/export_card.py:58` reads `len(network.nogoods)`
- `reasons/export_markdown.py:116–119` iterates `network.nogoods`
- `reasons/import_agent.py:242–243` dedupes via `{n.id for n in network.nogoods}`

The `Nogood` class lives at `reasons/__init__.py:53`. The test JSON at `tests/test_nogood_id.py` shows its shape: `{"id", "nodes", "discovered", "resolution"}`. The `resolution` field in particular implies nogoods carry *lifecycle state* — they don't just fire once and disappear.

### 3. What's missing (the actual propagation code)

The most important gap: `search_constraint_propagation_terms` returned **0 matches** for a pattern covering `propagat|constraint|assert|check.*nogood|nogood.*check`. We do **not** see:

- The body of `Network.add_nogood` (`reasons/network.py:380`) — the single most important function to disambiguate the model.
- Any propagation/recompute loop (likely in `reasons/network.py` under a name like `recompute`, `cascade`, `settle`, or `update` — the "retract" call at `reasons/api.py:411` shows a `net.retract(...)` mechanism exists, but the trigger loop around it wasn't captured).
- The `Nogood` class definition itself (`reasons/__init__.py:53`).

So the "re-checked during propagation" claim is inferred from the *data model* (persisted + stateful + used in `find_culprits` at `reasons/network.py:333`), not directly proven.

## Which proposed test is the "correct" baseline?

Given the evidence, the test that encodes **add-time propagation** (i.e., `add_nogood([a, b])` when both are IN produces a non-empty `changed` set and one of them goes OUT) is the behaviorally-correct baseline. A test asserting that `add_nogood` is a pure no-op on truth values (storage only) contradicts `api.py:1850` and `api.py:6277`.

The "constraint re-checked at every propagation" behavior is very likely also true (it's how the TMS/RMS architecture is supposed to work, and the `resolution` field implies nogoods persist to be re-evaluated), but a proposed test that asserts *only* that half should be treated with caution until `Network.add_nogood` (`reasons/network.py:380`) and the underlying recompute loop are read.

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — The body of the function at line 380; this single function disambiguates the add-time vs. pure-store question by showing whether it calls `retract`, `find_culprits`, or an internal `propagate`/`recompute`.
- [file] `reasons/__init__.py` — Contains `class Nogood` at line 53; its fields (`nodes`, `resolution`, …) reveal whether nogoods carry state across propagation cycles.
- [general] `network-recompute-loop` — Since `search_constraint_propagation_terms` returned 0 matches, hunt for alternates in `reasons/network.py`: `recompute`, `cascade`, `settle`, `update_truth_values`. This is the missing half of the semantics.
- [function] `reasons/api.py:propose_nogood` — The full flow from proposal to `add_nogood` at line 6583 shows how the "dependency-directed" cascade is sequenced (and whether proposals are stored without propagation until accepted).
- [file] `tests/test_nogood_id.py` — Existing tests only cover ID generation and persistence; they do **not** pin the add-time-vs-propagate semantics, which is why the two proposed tests are both plausible baselines today.

## Beliefs

- `add-nogood-produces-changed-nodes` — `api.add_nogood` captures a `changed` list returned by `Network.add_nogood`, so adding a nogood can synchronously alter node truth values (`reasons/api.py:1850`).
- `nogoods-are-persisted-in-network` — Nogoods are stored as a persistent collection `Network.nogoods` consumed by exporters and importers (`reasons/compact.py:50`, `reasons/export_card.py:58`, `reasons/import_agent.py:242`).
- `nogood-ids-are-content-derived` — A nogood's ID is the sorted concatenation of its node IDs (e.g., `["b","a"]` → `"nogood-a-b"`), with numeric suffixes (`-2`) for duplicate content (`tests/test_nogood_id.py`).
- `propose-nogood-defers-enforcement-to-add-nogood` — `propose_nogood` only records a candidate; the "dependency-directed" retraction runs when `add_nogood` is called on acceptance (`reasons/api.py:6264,6277,6583`).
- `nogood-add-triggers-dependency-directed-retraction` — The documented behavior at `reasons/api.py:6277` states that `add_nogood` "triggers dependency-directed" processing, which is the add-time side of the nogood semantics.
