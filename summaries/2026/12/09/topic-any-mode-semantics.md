---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Truth-value propagation difference between ANDed premises and the OR-style "separate justifications" mode.

## Truth-value propagation: ANDed premises vs separate justifications

The key distinction is **where the AND/OR sits**:

- **Antecedents inside one SL justification are ANDed.** A justification is valid only when every antecedent is `IN` and every outlist node is `OUT`.
- **Multiple justifications on a node are ORed.** A node is `IN` if at least one of its justifications is valid.
- `any_mode=True` does not change the evaluator; it changes **how the API constructs justifications**. A multi-premise SL is stored either as one conjunctive justification or as several singleton justifications.

### Without `any_mode`: one ANDed SL justification

With a call like:

```python
api.add_node("x", "Conclusion", sl="a,b,c", db_path=db)
```

the node gets **one** SL justification whose antecedents are `["a", "b", "c"]`. This is asserted by `test_without_any_single_justification` in `tests/test_any_mode.py`: it expects `len(node["justifications"]) == 1` and `len(node["justifications"][0]["antecedents"]) == 3`.

The logical form is roughly:

```text
x is IN iff
  justification J1 is valid
J1 valid iff
  a IN and b IN and c IN and all outlist nodes OUT
```

So retracting any one antecedent invalidates that sole justification. If there is no other justification, `x` cascades `OUT`.

This is also the scenario the CLI warns about. In `reasons/cli.py:35-39`, `_warn_multi_premise(premise_count, any_mode)` emits:

```text
premise is sufficient, use --any to create separate justifications.
```

when `premise_count >= 3` and `any_mode` is false. That warning reflects the fragility of a large ANDed premise set under retraction.

The derive prompt makes the same distinction explicitly: proposals labeled `ALL` are supposed to require all antecedents together, so retracting any single antecedent should retract the conclusion. In `reasons/derive.py:664`, a proposal whose mode is `"any"` is passed through as:

```python
any_mode=p.get("mode") == "any",
```

### With `any_mode=True`: separate OR-style justifications

When `any_mode=True` and the SL has more than one antecedent, the API expands the SL into one justification per antecedent. The condition is visible at `reasons/api.py:324`:

```python
if any_mode and len(antecedents) > 1:
```

and for `add_justification` at `reasons/api.py:457`:

```python
if any_mode and jtype == "SL" and len(antecedents) > 1:
```

The docstring at `reasons/api.py:306` and `reasons/api.py:426` describes this as:

```text
any_mode: If True, expand SL into one justification per antecedent (OR)
```

So:

```python
api.add_node("x", "Conclusion", sl="a,b,c", any_mode=True, db_path=db)
```

produces three justifications:

```text
J1: antecedents ["a"]
J2: antecedents ["b"]
J3: antecedents ["c"]
```

Each is a separate OR alternative. The logical form becomes:

```text
x is IN iff
  (a IN and outlist OUT)
  or (b IN and outlist OUT)
  or (c IN and outlist OUT)
```

The tests confirm this behavior:

- `tests/test_any_mode.py:22` asserts three justifications are created, each with one antecedent.
- `tests/test_any_mode.py:34` asserts retracting one premise leaves the node `IN` via the others.
- `tests/test_any_mode.py:43` asserts the node goes `OUT` only when all premises are retracted.
- `tests/test_any_mode.py:53` asserts a single-premise SL is not expanded.
- `tests/test_any_mode.py:63` asserts every expanded justification preserves the original outlist.

So with `unless="enemy"`, the expanded logical form is effectively:

```text
(a IN and enemy OUT)
or (b IN and enemy OUT)
or (c IN and enemy OUT)
```

which is equivalent to:

```text
(a IN or b IN or c IN) and enemy OUT
```

if the outlist is identical across all expanded justifications.

### Practical propagation consequences

The difference shows up in three places:

1. **Retraction robustness**
   - ANDed SL: retracting `a` kills the whole justification and may cascade `x` `OUT`.
   - `any_mode` SL: retracting `a` leaves `x` `IN` if `b` or `c` still supports it.

2. **Restoration hints**
   - For a multi-premise ANDed SL, retracting one premise can trigger a restoration hint listing the surviving premises, because the node went `OUT` and could potentially be restored by adding alternative justifications. This is tested by `test_hint_when_multi_premise_cascades`.
   - For an `any_mode` node, retracting one premise does not normally produce a false alarm because the node stays `IN` via other singleton justifications. This is tested by `test_hint_with_any_flag_no_false_alarm`, which creates the node at `tests/test_any_mode.py:198`.

3. **`premise_count` and CLI warnings**
   - Without `any_mode`, `sl="a,b,c"` returns `premise_count == 3`, enabling the CLI warning.
   - With `any_mode=True`, each justification has one premise, so `premise_count == 1`, as asserted by `test_add_any_returns_low_premise_count` at `tests/test_any_mode.py:127`.

`add_justification` follows the same rule. `tests/test_any_mode.py:91` expects an existing `SL(a)` node plus `add_justification(..., sl="b,c", any_mode=True)` to produce `SL(a) + SL(b) + SL(c)`, i.e. three separate justifications. `tests/test_any_mode.py:107` expects such an addition to restore an `OUT` node to `IN`.

One additional constraint: `any_mode` is explicitly unsupported with PostgreSQL. See `reasons/api.py:313-314` and `reasons/api.py:432-433`, where the API raises `NotImplementedError("any_mode is not supported with PostgreSQL")`.

The exact truth-value recomputation function is not included in the supplied snippets, but the behavioral contract is clear from the tests and API docstrings: the engine already treats justifications disjunctively; `any_mode` simply expands one conjunctive SL into multiple singleton SLs so that the existing disjunctive justification semantics produce OR-style propagation.

## Topics to Explore

- [function] `reasons/api.py:add_node` — Inspect the full implementation around `any_mode` expansion, especially the branch at `reasons/api.py:324`.
- [function] `reasons/api.py:add_justification` — See how adding OR-style justifications can restore an `OUT` node and cascade changes.
- [file] `reasons/network.py` — Contains the underlying truth-value recomputation logic that evaluates justifications disjunctively and antecedents conjunctively.
- [file] `tests/test_any_mode.py` — Executable specification for AND vs OR propagation, outlist preservation, and restoration hints.
- [general] `derive-ALL-ANY-proposal-flow` — Trace how `Mode: ANY` in derive proposals maps to `any_mode=True` at `reasons/derive.py:664`.

## Beliefs

- `any-mode-expands-multi-premise-sl-into-singleton-justifications` — When `any_mode=True` and an SL has more than one antecedent, `reasons/api.py` creates one justification per antecedent instead of one conjunctive justification.
- `single-sl-justification-requires-all-antecedents` — Without `any_mode`, a multi-premise SL is stored as one justification whose antecedents must all be `IN` for that justification to be valid.
- `node-truth-is-disjunction-of-justification-validity` — A node is `IN` if at least one of its justifications is valid, so separate justifications behave as OR alternatives.
- `any-mode-preserves-outlist-per-expanded-justification` — Each per-antecedent justification created by `any_mode` inherits the original outlist, as asserted by `test_any_preserves_outlist` at `tests/test_any_mode.py:63`.
- `derive-any-mode-maps-to-any-mode-flag` — In `reasons/derive.py:664`, a derive proposal with `mode == "any"` is passed to the API as `any_mode=True`.
