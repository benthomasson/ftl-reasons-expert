---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Understand how `"SL"` and `"CP"` justifications are evaluated using `antecedents` and `outlist`.

## How `"SL"` and `"CP"` justifications are evaluated

### 1. Core data model

`reasons/__init__.py:11-21` defines the semantics:

- `SL` means **Support List**.
- `antecedents` are the justification’s **inlist**: they must all be `IN`.
- `outlist` are nodes that must all be `OUT`.
- The comment explicitly summarizes SL as:

> node is IN iff ALL antecedents (inlist) are IN AND ALL outlist nodes are OUT

So the core satisfaction rule for an `SL` justification is:

```text
justification is satisfied
  iff every antecedent is IN
  and every outlist node is OUT
```

`reasons/__init__.py:15` describes the outlist as enabling non-monotonic reasoning: “believe X unless Y is believed.” This is the “unless” gate.

### 2. Node-level evaluation

The tests in `tests/test_outlist.py` establish the behavioral contract:

- If all antecedents are `IN` and all outlist nodes are `OUT`, the justification succeeds, so the justified node is `IN` (`test_outlist_valid_when_out`).
- If any outlist node is `IN`, the justification fails, so the dependent node is `OUT` (`test_outlist_invalid_when_in`).
- If a node has multiple justifications, it is `IN` when **at least one** justification succeeds. If one justification is defeated by its outlist but another remains valid, the node stays `IN` (`test_alternate_justification_survives_outlist`).
- If an outlist node does not exist in the network, it is treated as `OUT`, so the justification can still succeed (`test_outlist_node_not_in_network`).

In practical terms:

```text
node is IN iff at least one of its justifications is satisfied
```

For each justification:

```text
satisfied(j) =
    all(truth(a) == "IN"  for a in j.antecedents)
    and
    all(truth(o) == "OUT" for o in j.outlist)
```

### 3. Outlist cascades

`tests/test_outlist.py` also shows that changing an outlist node propagates through the network:

- Asserting an outlist node can make a dependent node go from `IN` to `OUT` (`test_assert_outlist_node_retracts_dependent`).
- Retracting that outlist node can restore the dependent node to `IN` (`test_retract_outlist_node_restores_dependent`).
- The cascade continues through downstream dependents (`test_outlist_cascade_through_chain`).
- Multiple outlist nodes are conjunctive: all must be `OUT` for the justification to remain valid (`test_multiple_outlist_nodes`).

Explain traces expose this too:

- `test_explain_shows_outlist_on_valid` checks `steps[0]["outlist"]`.
- `test_explain_shows_violated_outlist` checks `steps[0]["violated_outlist"]`.

### 4. `SL` vs `CP`

The observations show `CP` is an allowed justification type:

- `reasons/__init__.py:19` comments that `type` is `"SL"` or `"CP"`.
- `reasons/pg.py:45` enforces the DB constraint: `CHECK (type IN ('SL', 'CP'))`.
- `reasons/network.py:982` branches with `if j.type in ("SL", "CP"):`, which strongly suggests the evaluator treats `SL` and `CP` through the same shared path.
- `reasons/api.py:331` can create `Justification(type="CP", antecedents=antecedents, outlist=outlist, label=label)`.
- `reasons/api.py:441-447` selects between `SL` and `CP` when constructing justifications.

However, the provided observations do **not** show a separate `CP`-only evaluation rule. The only visible evaluation branch treats `SL` and `CP` together. Therefore, based on the observed code, `CP` justifications appear to use the same `antecedents` / `outlist` gating semantics as `SL`. The exact purpose and creation conditions for `CP` require reading the full `reasons/api.py` construction path around lines 430-465 and the full evaluator around `reasons/network.py:982`.

One important distinction is that `reasons/review_justifications.py:189` filters specifically on `"SL"`:

```python
if j.get("type") == "SL" and len(j.get("antecedents", [])) >= min_antecedents:
```

So that review-specific rule does not appear to apply to `CP`.

### 5. Creation and persistence

`reasons/api.py:326-334` shows how API inputs map to justification structure:

- `SL` with a single antecedent is created at line 326.
- `SL` / `CP` with multiple antecedents is created around lines 328-331.
- `SL` with no antecedents but with an outlist is created for “unless-only” defaults at line 334.

`reasons/import_agent.py` also uses outlist sentinels to gate imported beliefs, for example:

- `reasons/import_agent.py:62`
- `reasons/import_agent.py:223`
- `reasons/import_agent.py:232`

Finally, `reasons/pg.py:45` enforces that persisted justification types are only `SL` or `CP`.

### Summary

For both observed `SL` and `CP` paths:

```text
A justification is satisfied when:
  every antecedent is IN
  and every outlist node is OUT.

A node is IN when at least one of its justifications is satisfied.
```

`outlist` makes the logic non-monotonic: believing an outlist node can defeat a justification and cascade dependent nodes to `OUT`; retracting it can restore them.

## Topics to Explore

- [file] `reasons/network.py` — Read the full evaluator around line 982 to confirm whether `SL` and `CP` share all evaluation logic.
- [function] `reasons/api.py:add_node` — Understand exactly when the API emits `SL` vs `CP` justifications and how `--sl`, `--unless`, and multi-antecedent mode interact.
- [file] `reasons/__init__.py` — Review the `Justification` dataclass documentation and field semantics.
- [file] `tests/test_outlist.py` — Use the tests as the executable specification for outlist behavior and cascade semantics.
- [general] `cp-vs-sl-semantics` — Determine whether `CP` is intended to have distinct logical meaning or is currently only a stored type alias for the same evaluation path.

## Beliefs

- `sl-justification-requires-all-antecedents-in` — An `SL` justification is satisfied only when every node in `antecedents` is `IN`.
- `sl-justification-requires-all-outlist-nodes-out` — An `SL` justification is satisfied only when every `outlist` node is `OUT`; a missing outlist node is treated as `OUT`.
- `node-is-in-if-any-justification-is-satisfied` — A node remains `IN` when at least one justification is satisfied, even if another justification is defeated.
- `outlist-enables-non-monotonic-retraction` — Asserting an outlist node can change dependent nodes from `IN` to `OUT`, and retracting it can restore them.
- `justification-type-is-constrained-to-sl-or-cp` — The DB schema restricts justification `type` to `SL` or `CP`, and `reasons/network.py:982` handles both in the same type check.
