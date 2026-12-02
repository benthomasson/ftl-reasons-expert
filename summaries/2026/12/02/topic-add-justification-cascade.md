---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explains cascade/re-evaluation behavior when adding a justification changes node truth values.

## Cascade/re-evaluation on `add_justification`

The network is a dependency graph whose nodes have truth values (`"IN"`/`"OUT"`). Adding a justification is not just a data append: it can provide a new support route, causing the target node to be re-evaluated and, if its truth value changes, causing a propagation cascade through its dependents.

### Flow from public entry points to network propagation

1. **Public wrappers invoke justification addition**
   - `reasons/api.py:406` defines `add_justification(...)`.
   - `reasons/mcp_server.py:204` defines `add_justification(node_id, sl="", unless="", label="")`.

2. **`Network.add_justification` mutates the justification graph**
   - `reasons/network.py:497` documents this as: “Add a justification to an existing node and propagate.”
   - The tests in `tests/test_add_justification.py` show that adding a justification also registers the target as a dependent of each antecedent and each `outlist` node. For example, `test_add_justification_registers_dependents` asserts that after adding a justification on `b` with antecedent `a` and outlist `e`, both `net.nodes["a"].dependents` and `net.nodes["e"].dependents` contain `"b"`.
   - This registration matters because future truth changes to those supporting/blocking nodes must trigger re-evaluation of `b`.

3. **Truth-value propagation is explicitly triggered**
   - `reasons/network.py:521` calls `self._propagate_access_tags(node_id)`.
   - `reasons/network.py:529` calls `changed.extend(self._propagate(node_id))`.
   - The network module documentation says truth values propagate automatically through the dependency graph and that retraction cascades cause dependents to be recomputed (`reasons/network.py:1-6`).

4. **The target and its dependents are re-evaluated**
   - If the new justification is valid, an `OUT` node can become `IN`.
   - That transition propagates to nodes that depend on it, potentially restoring downstream nodes from `OUT` to `IN`.
   - The add operation returns a result containing the target `node_id`, `old_truth_value`, `new_truth_value`, and a `changed` list of affected node IDs.

### Truth-transition examples from tests

- **`OUT` → `IN` restore for the target**
  - `test_add_justification_restores_out_node` creates `b` supported by `a`, retracts `a` so `b` becomes `OUT`, then adds a new justification from `c`.
  - The result has `old_truth_value == "OUT"`, `new_truth_value == "IN"`, and `"b"` in `result["changed"]`.

- **Cascade to dependents**
  - `test_add_justification_cascades` creates `d` with `b` as its SL antecedent.
  - After retracting `a`, both `b` and `d` are `OUT`.
  - Adding a valid justification to `b` makes `b` `IN`; then `d` is re-evaluated and also becomes `IN`.
  - The test asserts `"d" in result["changed"]`.

- **No change when the new justification is invalid**
  - `test_add_justification_with_outlist` adds an SL justification with no antecedents but an active outlist node `enemy`.
  - Because `enemy` is `IN`, the justification is invalid and `b` stays `OUT`.
  - After `enemy` is retracted, the existing dependency registration causes `b` to be re-evaluated and become `IN`.

- **Already-`IN` nodes remain `IN`**
  - `test_add_justification_to_derived_node` adds a second justification to an already-`IN` node. The result reports `old_truth_value == "IN"` and `new_truth_value == "IN"`, with two justifications on the node.

### What is not visible in the observations

The exact body of `Network._propagate` and the truth-evaluation function are not included in the gathered snippets. Therefore, the precise traversal order, cycle handling, and detailed `SL`/`CP`/`outlist` evaluation rules cannot be stated from these observations alone. However, the line anchors and tests clearly establish that `add_justification` triggers propagation and that truth changes can cascade from the target to its dependents.

## Topics to Explore

- [function] `reasons/network.py:add_justification` — Inspect the exact ordering of appending the justification, registering dependents, propagating access tags, and calling `_propagate`.
- [function] `reasons/network.py:_propagate` — Understand how dependents are traversed and how the `changed` list is accumulated.
- [general] `truth-evaluation-rules` — Locate the actual evaluator that decides whether SL/CP/outlist justifications make a node `IN` or `OUT`.
- [file] `reasons/api.py` — Trace how the API wrapper loads the network, calls `Network.add_justification`, and persists the result.
- [file] `tests/test_add_justification.py` — Use these tests as the executable specification for restore, cascade, outlist, and dependent-registration behavior.

## Beliefs

- `add-justification-produces-changed-set` — `Network.add_justification` returns a result containing `node_id`, `old_truth_value`, `new_truth_value`, and a `changed` list of affected nodes.
- `add-justification-registers-dependents` — Adding a justification registers the target node in each antecedent and outlist node’s `dependents` collection.
- `outlist-condition-blocks-justification` — An SL justification with no antecedents and an `IN` outlist node is invalid, so the target remains `OUT` until that outlist node is retracted.
- `valid-add-justification-restores-dependents` — When adding a valid justification flips a node from `OUT` to `IN`, dependents whose justifications reference that node can also flip to `IN` and appear in `changed`.
- `retract-cascades-out-and-add-justification-can-restore` — Retraction cascades `OUT` truth values through dependents (`reasons/network.py:149`/`178`; `reasons/derive.py:37`), while adding an alternative justification can restore the target and downstream nodes to `IN` (`reasons/network.py:497`/`529`).
