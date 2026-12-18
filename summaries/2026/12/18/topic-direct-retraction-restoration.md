---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Write a test for `net.retract("b")` followed by `net.add_justification("b", valid_justification)` and verify whether `b` returns to `IN`.

# Writing the Test: `net.retract("b")` → `net.add_justification("b", valid_justification)`

## What the code tells us

### Which API is actually being tested

The tests in `tests/test_add_justification.py` import `Network` from `reasons.network` and use `net.add_node`, `net.retract`, and `net.add_justification` as **methods on the `Network` object**. The two `add_justification` definitions observed are wrappers:

- `reasons/mcp_server.py:204` — the MCP tool wrapper
- `reasons/api.py:406` — the SQLite-backed API wrapper

The underlying `Network.add_justification` (used directly in tests) is not shown in the observations, but its behavior is inferred from the tests.

### `valid_justification` is not a real symbol

`find_valid_justification_usage` returns **0 matches** — nothing named `valid_justification` exists in the codebase. That's a placeholder; in this repo you build it explicitly with `Justification(type="SL", antecedents=[...])` (and optionally `outlist=[...]` and `label="..."`). "Valid" here means: all antecedents are `IN` **and** every `outlist` node is `OUT`.

### The closest existing test already covers (a variant of) this

`tests/test_add_justification.py:TestNetworkAddJustification.test_add_justification_restores_out_node` does exactly the shape you're asking for — **except it retracts `a` (b's antecedent), not `b` itself**:

```python
net.add_node("a", "Premise A")
net.add_node("c", "Premise C")
net.add_node("b", "Derived B",
             justifications=[Justification(type="SL", antecedents=["a"])])
net.retract("a")
assert net.nodes["b"].truth_value == "OUT"     # b went OUT because a went OUT
result = net.add_justification("b", Justification(type="SL", antecedents=["c"]))
assert result["old_truth_value"] == "OUT"
assert result["new_truth_value"] == "IN"
assert "b" in result["changed"]
```

Also relevant: `test_added_justification_keeps_node_in_after_retract` shows that a node with **two** justifications stays `IN` when one supporting antecedent is retracted.

### There is an ambiguity in the literal wording

`net.retract("b")` retracts the **node `b` itself**, whereas the existing test retracts `b`'s **antecedent**. In this RMS/ATMS-style network:

- `retract(X)` is conventionally called on a **premise/assumption**; derived nodes cascade to `OUT` when their justifications become invalid (`test_remove_causes_out`, `tests/test_backtracking.py`).
- If `b` is a **derived** node, retracting it directly is semantically odd — there's no "assumption" to retract.
- If `b` **is a premise**, `test_add_justification_to_premise` shows that adding a justification to a premise "gives it a backup route" and leaves it `IN`, but **it does not test the retracted-premise case** — so we cannot confirm from observations whether a retracted premise can be flipped back to `IN` by a subsequent `add_justification`.

## The test to write

The provable, matching-the-existing-pattern version (this is the one you should add next to the existing tests):

```python
def test_retract_b_then_add_valid_justification_restores_b(self):
    """After b's only support is retracted, a new valid justification should bring b back IN."""
    net = Network()
    net.add_node("a", "Premise A")
    net.add_node("c", "Premise C")
    net.add_node(
        "b", "Derived B",
        justifications=[Justification(type="SL", antecedents=["a"])],
    )
    # Retract whatever b depended on so b goes OUT
    net.retract("a")
    assert net.nodes["b"].truth_value == "OUT"

    # A "valid_justification": antecedents=[c], c is IN, no outlist
    valid_justification = Justification(type="SL", antecedents=["c"])
    result = net.add_justification("b", valid_justification)

    assert result["node_id"] == "b"
    assert result["old_truth_value"] == "OUT"
    assert result["new_truth_value"] == "IN"
    assert "b" in result["changed"]
    assert net.nodes["b"].truth_value == "IN"
    assert len(net.nodes["b"].justifications) == 2
```

If you truly want the **literal** reading — retract node `b` itself:

```python
def test_retract_premise_b_then_add_justification_restores_b(self):
    net = Network()
    net.add_node("c", "Premise C")
    net.add_node("b", "Premise B")          # b is a premise
    net.retract("b")
    assert net.nodes["b"].truth_value == "OUT"

    result = net.add_justification(
        "b", Justification(type="SL", antecedents=["c"])
    )
    # This assertion is the *unverified* part — check it before committing:
    assert result["new_truth_value"] == "IN"
    assert net.nodes["b"].truth_value == "IN"
```

⚠️ The `assert ... == "IN"` in this second variant is **not guaranteed by the observations**. No test shows a *retracted premise* being restored by `add_justification`. Run it first; if it fails, the test documents the actual limit of the RMS implementation (perhaps a retracted premise cannot be un-retracted by adding support — only conclusions can be *re-derived*, and a premise is a leaf).

## Key implementation details a reader must know to write this correctly

1. **`Justification` is a class from `reasons`**, imported as `from reasons import Justification, api`. SL justifications use `antecedents=[...]`; `outlist=[...]` gates on those nodes being `OUT` (`test_add_justification_with_outlist`).
2. **`Network.add_justification` returns a dict** with at least `node_id`, `old_truth_value`, `new_truth_value`, and `changed` (see `test_add_justification_restores_out_node` and `test_add_justification_cascades`).
3. **Cascade is observable**: when `b` flips `OUT → IN`, nodes that depend on `b` also flip, and their ids appear in `result["changed"]` (`test_add_justification_cascades`).
4. **The `IN`/`OUT` truth value is read via `net.nodes["b"].truth_value`** — that's the attribute the whole test suite asserts on.

## Topics to Explore

- [function] `reasons/network.py:add_justification` — Source of the `Network.add_justification` method the tests actually call (the `api.py`/`mcp_server.py` entries at lines 406/204 are wrappers); confirm whether the "restore a retracted premise" case is supported.
- [function] `reasons/network.py:retract` — The `Network.retract` implementation to see whether premises and derived nodes are treated differently, which determines whether `net.retract("b")` is meaningful for a derived `b`.
- [file] `tests/test_add_justification.py` — Contains the closest analog `test_add_justification_restores_out_node` and the `test_add_justification_with_outlist` case that shows the validity rules an `outlist` imposes.
- [file] `reasons/api.py` — The API-level `add_justification` at line 406; the SQLite-backed path is the one exercised by `TestAPIAddJustification`, including `test_add_justification_restores_out_node`.
- [general] `ATMS-vs-RMS-semantics` — Whether this is a pure ATMS (retract = remove assumption, no propagation of truth to premises) or RMS (retract = delete a formula, all dependents must be re-derived); this decides whether the literal test is even well-posed.

## Beliefs

- `network-add-justification-enables-node-restoration` — `Network.add_justification` on an `OUT` node with a valid `Justification` changes its `truth_value` from `OUT` to `IN`, as demonstrated by `test_add_justification_restores_out_node`.
- `retract-produces-out-cascade` — Retracting a node causes rely nodes whose justifications depend on it to become `OUT` (see `test_remove_causes_out` and `test_remove_propagates_cascade`).
- `add-justification-returns-diagnostics` — `Network.add_justification` returns a dict containing `node_id`, `old_truth_value`, `new_truth_value`, and `changed`, not a bare boolean.
- `valid-justification-requires-in-antecedents-and-out-outlist` — A `Justification` is valid only when all `antecedents` are `IN` and every node in `outlist` is `OUT` (`test_add_justification_with_outlist`).
- `premise-vs-derived-is-a-distinction` — `remove_justification` raises `ValueError` matching `"premise"` on premises (`test_error_on_premise`), so premises and derived nodes are treated as distinct node kinds — this is what makes the "retract `b` where `b` is derived" reading of the prompt semantically ambiguous.
