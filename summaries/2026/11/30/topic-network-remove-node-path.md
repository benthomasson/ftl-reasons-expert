---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Whether `Network` exposes a `remove_node` / `delete` and, if so, how it retires the node's reverse edges; not covered by the visible tests, but a likely integrity hazard.

## Answer

`Network` does **not** expose a `remove_node`, `delete_node`, or general `delete` method.

Evidence from the observations:

- `find_remove_node_symbol`: `definitions: []`, `count: 0`
- `find_delete_node_symbol`: `definitions: []`, `count: 0`
- `grep_removal_methods_in_reasons_network` for `def (remove|delete)`: `matches: []`, `total_count: 0`
- `grep_removal_methods_in_reasons_lib_network` for `def (remove|delete)`: `matches: []`, `total_count: 0`

The observed portion of `reasons/network.py` covers lines `1–800` of `1002`, and the symbol/grep searches indicate there is no late `remove`/`delete` method elsewhere in that file either. The visible tests in `tests/test_network.py` lines `1–160` cover add/retract/restoration behavior, not node removal.

What `Network` does expose is **retraction**, not deletion:

- `reasons/network.py:retract` marks a node `OUT`, sets retraction metadata, logs it, and propagates to dependents.
- The module docstring in `reasons/network.py` explicitly states that retracted nodes stay in the network to support restoration.
- `reasons/network.py:assert_node` restores a retracted node and propagates restoration.
- `reasons/network.py:remove_justification` removes a justification and cleans reverse edges for that justification only.
- `reasons/network.py:convert_to_premise` strips justifications and discards the node from antecedent/outlist `dependents` sets.
- `reasons/network.py:_rebuild_dependents` is the canonical reverse-index rebuild helper.
- `reasons/network.py:verify_dependents` compares the live `dependents` index against what current justifications imply.

Because there is no node-removal API, there is no method that “retires the node’s reverse edges.” If a caller manually deletes from `Network.nodes`, the following hazards exist:

1. Other nodes’ `dependents` sets may still contain the deleted node ID.
2. Remaining nodes’ justifications may still reference the deleted ID in `antecedents` or `outlist`.
3. `_rebuild_dependents` can repair the reverse `dependents` index for remaining nodes, but it does **not** remove dangling references from justifications.
4. `verify_dependents` may catch some stale extra/missing `dependents` entries for existing nodes, but it does not prune dangling references to missing nodes from justifications.

So the intended lifecycle is retraction, not deletion. A safe node-removal operation would need to scan all remaining justifications, remove references to the deleted ID, discard the deleted ID from all `dependents` sets, rebuild the reverse index, and recompute/restore affected truth values. No such operation exists in the observed code.

One observation caveat: `grep_reverse_edge_terms_in_reasons_network` returned zero matches, but the visible file content clearly contains terms like `dependents`, `justifications`, `antecedents`, and `outlist`. That grep result appears unreliable or misconfigured; the file content and symbol searches are stronger evidence.

## Topics to Explore

- [file] `reasons/network.py` — Inspect lines `801–1002` to confirm there is no late removal-adjacent method and to see the remaining helper methods.
- [function] `reasons/network.py:remove_justification` — Shows the existing pattern for retiring a subset of reverse edges when a justification is removed.
- [function] `reasons/network.py:_rebuild_dependents` — Canonical reverse-index rebuild logic; relevant to any manual repair after node deletion.
- [general] `safe-node-deletion` — Design a deletion routine that scans all justifications, cleans `dependents`, recomputes truth values, and handles `nogoods`/metadata.
- [file] `tests/test_network.py` — Add tests for manual node deletion, dangling justification references, and `verify_dependents` consistency.

## Beliefs

- `remove-node-api-is-absent` — `Network` in `reasons/network.py` has no `remove_node` or `delete_node`; symbol and grep searches count zero.
- `retract-preserves-nodes` — `Network.retract` marks a node `OUT` and propagates but keeps it in `self.nodes`, matching the TMS restoration design in the module docstring.
- `remove-justification-cleans-reverse-edges` — `Network.remove_justification` removes one justification and discards `node_id` from removed antecedents/outlist only when no remaining justification references them.
- `manual-node-deletion-breaks-reverse-index` — Deleting directly from `Network.nodes` leaves stale `dependents` entries on other nodes and dangling antecedent/outlist references in remaining justifications.
- `rebuild-dependents-repairs-index-not-refs` — `_rebuild_dependents` reconstructs `dependents` from existing nodes/justifications but does not remove dangling references to a deleted node from justifications.
