---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The `_update_node_justifications` path calls `_rebuild_dependents` on every changed node; profile or reason about whether this scales for large agents (hundreds/thousands of claims).

The `_update_node_justifications` path does look like a full-index rebuild per mutation, so it scales poorly for bulk edits to large agents.

`_update_node_justifications` is defined at `reasons/import_agent.py:81` and immediately calls `network._rebuild_dependents()` at `reasons/import_agent.py:84`. `_rebuild_dependents` is defined at `reasons/network.py:27`, and the observed lines show it resets every node’s reverse index (`node.dependents = set()` at `reasons/network.py:34`) and then re-adds edges by scanning justifications (`reasons/network.py:39` and `:42`). That means each `_update_node_justifications` call recomputes the entire dependents index instead of applying only the delta for `node_id`.

The important consequence is scaling:

- A single update is roughly `O(N + E)`, where `N` is the number of nodes and `E` is the number of justification/antecedent links.
- If `k` nodes are updated one at a time through `_update_node_justifications`, the total work is roughly `O(k * (N + E))`.
- In a bulk import or many-claim edit where `k` approaches `N`, this becomes effectively quadratic or worse, e.g. `O(N^2)` when `E` is proportional to `N`, and worse if justifications are dense.
- For hundreds of claims this may be acceptable for occasional single-node edits, but for thousands of claims and many changed nodes it is a likely performance hotspot.
- There is also redundant rebuild opportunity: `_fixup_dependents` calls `_rebuild_dependents()` at `reasons/import_agent.py:37` and is invoked at batch points such as `reasons/import_agent.py:316` and `:481`. Combined with rebuilds inside `_update_node_justifications`, a batch may rebuild the same full index repeatedly and then rebuild again during fixup.

The core design issue is that `_rebuild_dependents()` takes no `node_id` argument, so the update path cannot maintain only the changed node’s reverse edges. A scalable implementation would update the old and new antecedent/out-node sets incrementally: remove `node_id` from the `dependents` sets of removed premises, add it to the sets of added premises, and reserve `_rebuild_dependents()` for repair, migration, or explicit batch finalization.

The observations do not include runtime profiling data or the full bodies of the update callers, so we cannot quantify actual milliseconds or call counts. But the code shape is sufficient to identify the risk: full rebuild per changed node does not scale well for large bulk updates.

## Topics to Explore

- [function] `reasons/import_agent.py:_update_node_justifications` — Inspect the exact mutation logic and determine whether it can be replaced with an incremental dependents-index update.
- [function] `reasons/network.py:_rebuild_dependents` — Confirm the full implementation and exact complexity, especially how justifications and antecedents/out-nodes are scanned.
- [file] `reasons/import_agent.py` — Trace call sites at lines 397, 409, and 422 to see whether they run inside loops or batch imports.
- [file] `tests/test_dependents_integrity.py` — Understand the invariants that any incremental update must preserve.
- [general] `incremental-dependents-index` — Design a batch/deferred rebuild strategy that avoids repeated full index rebuilds during large imports.

## Beliefs

- `update-node-justifications-rebuilds-all-dependents` — `_update_node_justifications` unconditionally calls `network._rebuild_dependents()` at `reasons/import_agent.py:84` on each invocation.
- `rebuild-dependents-is-full-index-rebuild` — `_rebuild_dependents` resets every node’s `dependents` set and re-adds reverse edges from justifications at `reasons/network.py:34`, `:39`, and `:42`.
- `rebuild-dependents-ignores-changed-node` — `_rebuild_dependents` accepts no node id, so it cannot update only the changed node’s reverse edges.
- `batch-import-calls-fixup-dependents` — `_fixup_dependents` calls `_rebuild_dependents()` at `reasons/import_agent.py:37` and is invoked at batch points `reasons/import_agent.py:316` and `:481`.
- `bulk-updates-scale-multiplicatively` — Updating `k` nodes one at a time through this path costs approximately `O(k * (N + E))`, where `N` is node count and `E` is justification-edge count.
