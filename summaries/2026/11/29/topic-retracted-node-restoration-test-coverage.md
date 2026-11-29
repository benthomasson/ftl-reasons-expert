---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Check whether tests cover adding a justification directly to a node that already has `_retracted=True`.

## Coverage Check

**No.** The observed tests do not cover adding a justification directly to a node whose own `_retracted` flag is `True`.

Evidence:

- `find_retracted_coverage_in_tests` reports **0 matches** for `_retracted` in tests, and `find_retracted_handling_in_source` reports **0 matches** for `_retracted` in source.
- The `add_justification` entry points are in `reasons/api.py:406` and `reasons/mcp_server.py:204`, but the tests in `tests/test_add_justification.py` never set `_retracted=True` on the target node before calling `add_justification`.
- The closest coverage is for nodes that become `OUT` because an **antecedent** was retracted:
  - `TestNetworkAddJustification.test_add_justification_restores_out_node` calls `net.retract("a")`, making `b` `OUT` by propagation, then adds a justification to `b`.
  - `TestAPIAddJustification.test_add_justification_restores_out_node` does the same via `api.retract_node("a")`.
- No test calls something like `net.retract("b")` or `api.retract_node("b")` and then `add_justification("b", ...)`. No test directly assigns `_retracted=True` to the target node.
- `reasons/storage.py` uses a `retracted_at` column on `nodes`, not `_retracted`. The observations do not include `reasons/network.py`, so the actual `Network.add_justification` and `retract` implementations are missing; that is needed to know how `_retracted` or `retracted_at` affects adding justifications.

So the current tests cover restoring `OUT` nodes caused by retracted antecedents, but not adding a justification directly to a node that is itself retracted.

## Topics to Explore

- [file] `reasons/network.py` — Inspect the core `Network.add_justification` and retraction logic to see how a node’s own retracted state affects adding justifications.
- [function] `reasons/network.py:Network.add_justification` — The implementation behind the tests; check whether it handles `_retracted` or `retracted_at`.
- [function] `reasons/network.py:Network.retract` — Determines whether retraction sets `_retracted`, `retracted_at`, or only `truth_value`.
- [file] `tests/test_add_justification.py` — Add a regression test that retracts the target node before adding a justification.
- [general] `retracted-target-add-justification` — Behavior to verify: whether adding a valid justification can restore a node that was directly retracted.

## Beliefs

- `_retracted-has-no-observed-source-or-test-matches` — The pattern `_retracted` has zero matches in the observed source and tests.
- `add-justification-tests-do-not-retract-target-nodes` — No test in `tests/test_add_justification.py` retracts the target node before calling `add_justification`.
- `add-justification-tests-cover-out-restoration-via-antecedent-retraction` — The tests cover restoring an `OUT` node after an antecedent is retracted, not after the node itself is retracted.
- `retracted-state-is-persisted-as-retracted-at` — `reasons/storage.py` uses a `retracted_at` column on the `nodes` table rather than `_retracted`.
- `add-justification-is-defined-in-api-and-mcp` — `add_justification` appears in `reasons/api.py:406` and `reasons/mcp_server.py:204`.
