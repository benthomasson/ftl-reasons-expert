---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: No cyclic truth-justification tests were observed; add or inspect tests for self-cycles and two-node cycles.

# Cyclic Truth-Justification Tests

## What was observed

The audit ran three kinds of checks against the codebase and came up empty on cycle coverage:

| Check | Result |
|---|---|
| `grep_cycle_terms_in_tests` (pattern `cycle\|cyclic\|circular\|self[-_]?cycle\|two[-_]?node\|recurs`) | **0 matches** |
| `grep_cycle_terms_in_source` (same pattern) | **0 matches** |
| Manual read of `tests/test_add_justification.py` | 8 `TestNetworkAddJustification` tests + 6+ `TestAPIAddJustification` tests — none exercise a node justified by itself or by a node that depends back on it |

Read the two "no match" lines together, because they tell different stories:

- **No matches in tests** → nobody has written a test that constructs a self-cycle (`b → b`) or a two-node cycle (`b → c → b`) and asserted the resulting `truth_value`.
- **No matches in source** → *also* nobody wrote source code whose names or comments mention cycles. Cycle handling, if present, must be implicit (e.g., a BFS/DFS with a `visited` set inside `Network`'s propagation loop) rather than named logic. That's the more concerning half: a bug fix or feature rename could silently break unlabelled cycle handling.

## Why this matters for a TMS

`reasons` is a Truth Maintenance System. The whole point of a justification like `Justification(type="SL", antecedents=["a"])` on node `b` (see the first test at `tests/test_add_justification.py:12`) is that `b`'s truth value is a *function* of `a`'s. Cycles break that function:

- **Self-cycle**: `b`'s SL antecedent is `b`. Naively, "b is IN iff b is IN" is satisfied by both `IN` and `OUT` — a fixpoint that isn't well-defined.
- **Two-node cycle**: `b` requires `c`, `c` requires `b`. Same problem, one step removed. Depending on whether the propagator uses retraction-first or assertion-first ordering, you can get oscillating or order-dependent results.

Some TMS implementations explicitly **reject** such justifications at `add_justification` time; others allow them but compute truth values using well-founded or stratified semantics; a few (JTMS without cycle guards) will silently accept any cycle and produce whatever value the propagation loop happens to settle on. **The observations do not tell us which design this project chose** — because there is no test and no comment to anchor it.

## What is missing from the observations

To fully answer "are cycles handled correctly?", we'd need:

1. **`reasons/network.py`** — the actual body of `Network.add_justification` and the truth-propagation routine (the audit only found the *symbol definitions* at `reasons/api.py:406` and `reasons/mcp_server.py:204`; neither shows the propagation algorithm).
2. **The `Justification` dataclass** in `reasons/__init__.py` — whether it validates that `antecedents` don't reference the owning node.
3. **Full `tests/test_add_justification.py`** — 212 lines total, only 200 returned. The truncated 12 lines are unlikely to hide a cycle test given the grep, but worth confirming.

## Suggested new tests

Minimal additions to `TestNetworkAddJustification` in `tests/test_add_justification.py`:

```python
def test_add_self_cycle_is_rejected_or_stays_out(self):
    net = Network()
    net.add_node("b", "Derived B")
    # Either raises ValueError, or the resulting truth_value must
    # not be IN — it must not be self-grounding.
    result = net.add_justification(
        "b", Justification(type="SL", antecedents=["b"])
    )
    assert net.nodes["b"].truth_value != "IN"

def test_add_two_node_cycle_does_not_self_ground(self):
    net = Network()
    net.add_node("b", "B", justifications=[
        Justification(type="SL", antecedents=["c"])
    ])
    net.add_node("c", "C", justifications=[
        Justification(type="SL", antecedents=["b"])
    ])
    # Neither node may become IN solely because of the mutual reference.
    assert not (net.nodes["b"].truth_value == "IN"
                and net.nodes["c"].truth_value == "IN")

def test_two_node_cycle_resolved_when_one_side_is_grounded(self):
    net = Network()
    net.add_node("a", "Premise A")
    net.add_node("b", "B", justifications=[
        Justification(type="SL", antecedents=["a"])   # grounded
    ])
    net.add_node("c", "C", justifications=[
        Justification(type="SL", antecedents=["b"])
    ])
    net.add_justification("b", Justification(type="SL", antecedents=["c"]))
    # b is grounded via a, so the b↔c cycle is well-founded
    assert net.nodes["b"].truth_value == "IN"
    assert net.nodes["c"].truth_value == "IN"
```

The third test is the one that distinguishes "correct cycle handling" from "blanket rejection": a well-founded TMS should allow the b↔c cycle *because* `b` has an independent route from `a`, and it must not re-mark `b` as OUT when the cycle is traversed.

## Answer to the original prompt

Required action: **add or inspect tests for self-cycles and two-node cycles** in `tests/test_add_justification.py` (the file with all existing add-justification coverage) and, if the tests reveal gaps, add explicit guards in `Network.add_justification` — the code paths reachable from `reasons/api.py:406` and `reasons/mcp_server.py:204`. Because no `cycle`-named identifier exists anywhere in the source or tests, whichever behavior is intended (rejection, well-founded semantics, or permissive) is currently **implicit and untested**.

## Topics to Explore

- [file] `reasons/network.py` — Home of `Network.add_justification` and the truth-value propagation loop; the only place cycle behavior could be implemented
- [function] `reasons/api.py:add_justification` — API entry point that wraps `Network.add_justification`; check whether it validates antecedent IDs before delegating
- [file] `tests/test_add_justification.py` — Where the new self-cycle and two-node-cycle tests belong, alongside the existing 8 Network-level tests
- [general] `tms-cycle-semantics` — Determine whether this project intends rejection, well-founded models, or stratification; the code currently documents none of these
- [general] `justification-validation` — Whether `Justification` construction rejects self-references, or whether that check happens only in `Network`

## Beliefs

- `cycle-terms-absent-from-source-and-tests` — The grep pattern `(?i)(cycle|cyclic|circular|self[-_]?cycle|two[-_]?node|recurs)` returns 0 matches in both source and tests.
- `add-justification-tests-cover-eight-cases-without-cycles` — `TestNetworkAddJustification` in `tests/test_add_justification.py` contains 8 tests exercising retraction, cascading, outlists, and premises, but none constructing a self- or two-node cycle.
- `add-justification-exposed-at-two-entry-points` — `add_justification` is defined at `reasons/api.py:406` and re-exposed as an MCP tool at `reasons/mcp_server.py:204`.
- `truth-value-propagation-untested-for-cycles` — No test asserts what `truth_value` results when a justification's antecedent transitively depends on the node being justified.
- `cycle-handling-is-implicit-not-named` — Because no identifier or comment in `reasons/` mentions cycles, any existing cycle handling is implemented without an explicit named guard, making it invisible to grep-based audits.
