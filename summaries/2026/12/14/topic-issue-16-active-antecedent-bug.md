---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: The regression documented in `tests/test_import_agent.py::test_retracted_belief_survives_propagate` explains *why* `agent:inactive` lives in `outlist` and not `agent:active` in `antecedents`.

# The Regression in `test_retracted_belief_survives_propagate`

## What the test does

The test lives in `tests/test_import_agent.py` (approx. lines 366–405) even though the symbol search returned `0` matches — the tool evidently scanned the wrong scope; the file content in the bundle clearly contains the function.

It exercises this sequence:

1. `api.import_agent("fix-agent", ...)` on a markdown belief set containing:
   - `premise-a` `[IN] OBSERVATION` — no dependencies
   - `derived-b` `[IN] DERIVED` — `Depends on: premise-a`
2. Assert both are `IN` after import.
3. `api.retract_node("fix-agent:premise-a", ...)` — retracts a *single* belief.
4. Load the network directly (`Storage(db).load()`) and call `net.recompute_all()` — the "propagate" step.
5. Assert both `fix-agent:premise-a` and `fix-agent:derived-b` are still `OUT`.

If issue #16 is not fixed, step 5 fails: both nodes come back `IN`.

## The agent scaffold

`reasons/import_agent.py::_ensure_agent_nodes` (approx. lines 42–73) creates two infrastructure nodes per agent:

- `agent:active` — `network.add_node(id=active_id, text=..., metadata={"role": "agent_premise"})` with **no `justifications`**. In this codebase a node with no justifications is a bare premise that is `IN` until explicitly retracted.
- `agent:inactive` — constructed with `Justification(type="SL", antecedents=[], outlist=[active_id])`. Because the outlist contains `agent:active`, this node's truth value is the negation of `agent:active`:
  - `agent:active == IN` ⇒ `agent:inactive == OUT`
  - `agent:active == OUT` ⇒ `agent:inactive == IN` (kill switch fires)

Then `_build_justifications` (approx. lines 245–265) **prepends `inactive_id` to every imported belief's `outlist`**:

```python
antecedents = [f"{prefix}{a}" for a in rj["antecedents"]]      # unchanged
outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
```

It does **not** add `active_id` to antecedents.

Consequence for the test's two claims:

| Node | Justification |
|---|---|
| `fix-agent:premise-a` | `SL, antecedents=[], outlist=[fix-agent:inactive]` |
| `fix-agent:derived-b` | `SL, antecedents=[fix-agent:premise-a], outlist=[fix-agent:inactive]` |

## Why `agent:active` in antecedents is the wrong shape

The module docstring states the rule literally:

> The agent:active premise is NOT placed in antecedents (which would provide an always-valid fallback defeating per-belief retraction). Instead, agent:inactive is placed in the outlist of each imported belief.

The test docstring restates the same conclusion from issue #16: *"active premise as antecedent provided an always-valid fallback that defeated per-belief retraction."*

The mechanism is a truth-algebraic one, not a semantic preference:

- `agent:active` is a bare premise, so it is **always `IN`** in steady state.
- `SL` justifications require *all* antecedents `IN` and *all* outlist nodes `OUT`.
- If `premise-a`'s justification were `SL, antecedents=[fix-agent:active], outlist=[...]`, then after retracting `premise-a`, propagation would still find a fully satisfied antecedent set (`{fix-agent:active}` is `IN`), and `recompute_all()` would move `premise-a` back to `IN`.
- Once `premise-a` is `IN` again, `derived-b`'s antecedents are satisfied, so it also comes back `IN`.

That's the "always-valid fallback": a retraction on a *single* belief cannot survive recompute, because the agent premise is perpetually `IN`.

## Why `agent:inactive` in the outlist is the right shape

An outlist entry is a **negative** condition — it can only *block* a justification; it can never *satisfy* one on its own.

- While the agent is active (`agent:active == IN`), `agent:inactive == OUT`. So `agent:inactive` in a belief's outlist is inert: the "all outlist nodes must be `OUT`" check passes trivially and does not promote the node.
- When the master switch fires (`agent:active` retracted ⇒ `agent:inactive == IN`), every belief that carries `agent:inactive` in its outlist has its outlist violated, and the whole agent's belief set cascades `OUT`.

Crucially, the shape of a plain imported `premise-a` justification becomes `SL, antecedents=[], outlist=[fix-agent:inactive]` — **no positive antecedent exists** for the propagation algorithm to satisfy. Retracting the node leaves nothing for `recompute_all()` to hang a re-promotion on, and `derived-b` (whose only antecedent is `premise-a`) stays `OUT` through normal antecedent failure.

That's the exact shape the test is pinning down: `agent:inactive` lives in `outlist` because it must act as a *brake*, not as a *proof*. Putting `agent:active` in `antecedents` moved it from the brake line to the proof line, which is what resurrected retracted beliefs.

## A caveat: `_retracted` and `recompute_all` are not in the observation bundle

The sync path (`_sync_claims`, in `reasons/import_agent.py`) documents another cooperating mechanism:

> `_retracted` is set so both `_propagate()` and `recompute_all()` skip the node — it stays OUT until the remote explicitly sends IN.

That flag is what preserves *imported* `OUT`-in-source beliefs across recompute (`_import_claims` sets `node.metadata["_retracted"] = True; node.truth_value = "OUT"` for `claim["is_out"] and claim["raw_justifications"]`).

Which of the two mechanisms actually saves `premise-a` in this test depends on how `Network.recompute_all()` treats a justification whose only satisfier is an empty outlist. Two viable readings:

1. `recompute_all()` does **not** promote nodes with empty antecedents. Then the design change from antecedents → outlist alone is the fix, matching the docstring.
2. `recompute_all()` would promote, but `retract_node` sets `_retracted` and the skip fires first.

The observations include neither `reasons/network.py` nor the body of `api.retract_node`, so we can't fully settle this — but the test and both docstrings anchor the design intent unambiguously: `agent:active` must not be an antecedent, and `agent:inactive` must be in the outlist.

Also note: the symbol searches `locate_regression_test`, `find_outlist_usage_in_import_agent`, and `find_active_inactive_agent_refs` all returned `0` matches despite the referenced code being visible in the raw file dumps. That's a search-scope bug, not absence of code.

## Topics to Explore

- [function] `reasons/network.py:Network.recompute_all` — Verify whether it will promote a node whose justification has empty antecedents; this decides which of the two cooperating mechanisms actually keeps `premise-a` OUT.
- [function] `reasons/network.py:Network._propagate` — Compare with `recompute_all` to see whether the incremental path treats `_retracted` and empty-antecedent justifications identically.
- [function] `reasons/api.py:retract_node` — Confirm whether the API retraction path sets `metadata["_retracted"]` or relies purely on truth-value mutation.
- [file] `reasons/import_agent.py` — The observation cut off at line 500 of 600; the remainder of `_sync_claims` and any public wrappers still need to be read.
- [general] `issue-16-history` — The fixing commit/PR would reveal whether the antecedents→outlist reshape and the `_retracted` flag were introduced together or sequentially.

## Beliefs

- `agent-active-is-a-bare-premise` — `_ensure_agent_nodes` adds `agent:active` with no `justifications`, so it is `IN` by default and goes `OUT` only when explicitly retracted.
- `agent-inactive-is-a-sl-negation-of-active` — `agent:inactive` has `Justification(type="SL", antecedents=[], outlist=[agent:active])`, making its truth value the logical negation of `agent:active`.
- `build-justifications-prepends-inactive-to-outlist` — `_build_justifications` inserts `inactive_id` at the front of every imported claim's outlist and never inserts `active_id` into antecedents.
- `agent-active-in-antecedents-causes-resurrection` — Placing `agent:active` in antecedents gives every belief a perpetually satisfied antecedent set, so `recompute_all()` re-promotes retracted beliefs; that is the issue-#16 bug.
- `retracted-metadata-prevents-recompute-promotion` — The sync code sets `_retracted = True` and both `_propagate()` and `recompute_all()` skip nodes that carry this flag, which is how imported-`OUT` beliefs survive propagation.
