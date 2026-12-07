---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Behavior to verify: whether adding a valid justification can restore a node that was directly retracted.

## Behavior to verify: adding a valid justification can restore a directly retracted node

### What is already verified

The observations show that `add_justification` exists at:

- `reasons/mcp_server.py:204` — `def add_justification(...)`
- `reasons/api.py:406` — `def add_justification(...)`

There are tests demonstrating that adding a valid justification can restore a node that is currently `OUT` **when the node became `OUT` because one of its supporting antecedents was retracted**:

- `tests/test_add_justification.py::TestNetworkAddJustification::test_add_justification_restores_out_node`
  - Builds `b` with an `SL` justification on `a`.
  - Retracts `a`, making `b` `OUT`.
  - Adds a new valid `SL` justification on `c`.
  - Asserts `old_truth_value == "OUT"`, `new_truth_value == "IN"`, and `"b" in result["changed"]`.

- `tests/test_add_justification.py::TestNetworkAddJustification::test_add_justification_cascades`
  - Same restoration pattern for `b`, and verifies that dependent `d` also returns to `IN` and appears in `result["changed"]`.

- `tests/test_add_justification.py::TestAPIAddJustification::test_add_justification_restores_out_node`
  - API-level equivalent: retracts antecedent `a`, verifies `b` is `OUT`, then calls `api.add_justification("b", sl="c", ...)`.

So the tested behavior is: **adding a valid justification restores a node whose `OUT` status was caused by a failed justification/antecedent.**

### What is not verified

The observations do **not** establish that adding a valid justification restores a node that was **directly retracted**, i.e. a call like:

```python
net.retract("b")
net.add_justification("b", Justification(type="SL", antecedents=["c"]))
```

The search for restore-related tests returned:

```json
{
  "pattern": "restore|directly retracted|retracted node",
  "matches": [],
  "total_count": 0
}
```

That means there is no test named or matching “restore directly retracted node.” The existing restoration tests retract an antecedent, not the target node itself.

There are also signs that direct retraction may carry explicit state separate from justification validity:

- `reasons/__init__.py:49` defines `retracted_at: str = ""`.
- `reasons/import_agent.py:311` sets `metadata["_retracted"] = True`.
- `reasons/compact.py:100` reads `retract_reason` from node metadata.
- `reasons/export_markdown.py:103-105` reads `retract_reason` for `OUT` nodes.

These observations suggest retraction may be recorded as explicit metadata/state. Whether `Network.add_justification` clears that state or simply recomputes truth value from justifications is **not visible** in the provided observations.

### Conclusion

Based on the available observations:

- **Verified:** adding a valid justification can restore a node that became `OUT` indirectly because an antecedent was retracted.
- **Not verified:** adding a valid justification can restore a node that was directly retracted via `retract(node_id)`.

To confirm the direct-retraction case, inspect the actual implementation of:

- `reasons/network.py:add_justification`
- `reasons/network.py:retract`

and add a focused test that directly retracts the target node, adds a valid justification, and checks `truth_value`, `retracted_at`, and any retraction metadata.

## Topics to Explore

- [function] `reasons/network.py:add_justification` — The core implementation that determines whether a node is recomputed to `IN` after a new justification is added.
- [function] `reasons/network.py:retract` — Shows whether direct retraction sets persistent state such as `retracted_at` or metadata that `add_justification` may or may not clear.
- [file] `reasons/__init__.py` — Defines the node model, including `retracted_at` at line 49, which is relevant to explicit retraction state.
- [file] `tests/test_add_justification.py` — Existing restoration tests cover antecedent retraction, but not direct retraction of the target node.
- [general] `direct-retraction-restoration` — Write a test for `net.retract("b")` followed by `net.add_justification("b", valid_justification)` and verify whether `b` returns to `IN`.

## Beliefs

- `add-justification-restores-indirect-out-nodes` — `Network.add_justification` can change a node from `OUT` to `IN` when the node was `OUT` because a supporting antecedent was retracted.
- `direct-retraction-restoration-is-untested` — No observed test or search result covers adding a valid justification to a node that was itself passed directly to `retract`.
- `add-justification-cascades-restoration` — `test_add_justification_cascades` asserts that restoring `b` also restores dependent `d` and includes `d` in `result["changed"]`.
- `retracted-at-field-exists` — The node model includes a `retracted_at` field at `reasons/__init__.py:49`, suggesting retraction may be stored as explicit state.
- `add-justification-exposed-via-api-and-mcp` — `add_justification` is exposed in both `reasons/api.py:406` and `reasons/mcp_server.py:204`.
