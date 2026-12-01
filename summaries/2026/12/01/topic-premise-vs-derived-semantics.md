---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: How the codebase distinguishes premises (no justifications, IN by default) from derived nodes (justifications, IN iff at least one is valid).

## How premises and derived nodes are distinguished

The core distinction is structural: **a node is a premise when `node.justifications` is empty; it is derived when `node.justifications` is non-empty.**

### 1. Data model

- `Justification` is defined at `reasons/__init__.py:7`.
- `Node` is defined at `reasons/__init__.py:27`.
- `Network` is defined at `reasons/network.py:17`.

A `Node` carries a `justifications` list. A premise has `[]`; a derived node has one or more `Justification` objects. Each `Justification` carries `type`, `antecedents`, and `outlist`.

### 2. Creation-time decision in `Network.add_node`

In `reasons/network.py`, `Network.add_node` is the main branch point:

```python
node = Node(
    id=id,
    text=text,
    justifications=justifications or [],
    ...
)
...
if node.justifications:
    node.truth_value = self._compute_truth(node)
else:
    # Premise — IN by default
    node.truth_value = "IN"
```

So:

- **No justifications supplied** → node is stored with `justifications=[]` → `truth_value = "IN"`.
- **Justifications supplied** → node truth is computed from them via `_compute_truth`.

The method docstring states this directly:

> If no justifications are provided, the node is a premise (IN by default).  
> If justifications are provided, truth value is computed from them.

### 3. Derived-node truth rule

Derived nodes use `_compute_truth`, and the codebase exposes the validity check at:

- `Network.recompute_all` — `reasons/network.py:904`
- `Network._justification_valid` — `reasons/network.py:976`

The intended rule, confirmed by tests, is:

- A justification is valid when its antecedents are `IN` and all nodes in its `outlist` are `OUT`.
- A derived node is `IN` iff **at least one** of its justifications is valid.
- If all justifications are invalid, the node is `OUT`.

This is visible in tests such as `tests/test_add_justification.py`:

- `test_added_justification_keeps_node_in_after_retract`: a node with two justifications stays `IN` when one antecedent is retracted.
- `test_add_justification_with_outlist`: adding an `SL` justification with `outlist=["enemy"]` leaves the node `OUT` while `enemy` is `IN`; after retracting `enemy`, the node becomes `IN`.

### 4. Conjunctive vs disjunctive support

Within one `SL` justification, antecedents are conjunctive: all must be `IN`.

Multiple justifications are disjunctive: the node survives if any one justification remains valid.

The `--any` mode in `tests/test_any_mode.py` makes this explicit:

- `test_without_any_single_justification`: `sl="a,b,c"` creates one justification with three antecedents.
- `test_any_creates_separate_justifications`: `any_mode=True` creates three justifications, each with one antecedent.
- `test_any_survives_single_retraction`: with `--any`, retracting one premise leaves the node `IN`.

So “derived node is IN iff at least one justification is valid” is exactly why `--any` works: it turns one conjunctive justification into several alternative justifications.

### 5. Operations that preserve or change the distinction

- `Network.convert_to_premise` at `reasons/network.py:660` strips all justifications and sets `truth_value = "IN"`.
- `Network.add_justification` at `reasons/network.py:496` appends a justification to an existing node, recomputes truth, and can restore an `OUT` node to `IN`.
- `Network.challenge` converts a premise into a justified node when challenged: it adds an `SL` justification with the challenge in the `outlist`.
- `Network.trace_assumptions` identifies premises by checking `if not node.justifications`.
- `Network._entrenchment` gives premises a high score by checking `if not node.justifications`.

### 6. Persistence

`reasons/storage.py` stores `truth_value` on the `nodes` table with default `'IN'`, and stores justifications separately in the `justifications` table.

On load, `Storage.load` reconstructs each `Node` with:

```python
justifications=justifications_by_node.get(nid, [])
```

So the empty-vs-nonempty `justifications` distinction survives save/load. It also preserves the stored `truth_value` rather than recomputing from scratch, then rebuilds the dependent index with `network._rebuild_dependents()`.

### Caveat

The observation includes the match for `Network._justification_valid` at `reasons/network.py:976` but not its full body. The exact `CP`-justification validity rule and the full `_compute_truth` implementation are therefore inferred from call sites, docstrings, and tests rather than shown directly.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — Computes node truth from its justification list; the body is not included in the observation.
- [function] `reasons/network.py:_justification_valid` — Implements the exact SL/CP validity predicate, including `outlist` handling.
- [file] `reasons/__init__.py` — Defines the `Node` and `Justification` data structures that make the premise/derived distinction possible.
- [file] `reasons/storage.py` — Persists `truth_value` and justifications separately and reconstructs the distinction on load.
- [function] `reasons/network.py:recompute_all` — Recomputes truth values after cascades and is central to derived-node status changes.

## Beliefs

- `premise-is-empty-justifications` — A node is treated as a premise exactly when its `justifications` list is empty; `Network.add_node` sets its truth value to `"IN"` without calling `_compute_truth`.
- `derived-requires-valid-justification` — A node with one or more justifications gets its truth value from `_compute_truth`, which keeps it `IN` only if at least one justification is valid.
- `multiple-justifications-are-disjunctive` — Multiple justifications on a node are alternatives; retracting one antecedent does not retract the node if another justification remains valid.
- `any-mode-expands-justifications` — `any_mode=True` turns one `SL` with N antecedents into N single-antecedent justifications, changing conjunctive support into disjunctive support.
- `storage-preserves-premise-derived-distinction` — SQLite stores `truth_value` with default `'IN'` and stores justifications in a separate table; `Storage.load` reconstructs nodes with empty vs non-empty justifications and preserves stored truth values.
