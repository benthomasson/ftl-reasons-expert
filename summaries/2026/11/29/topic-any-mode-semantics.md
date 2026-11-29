---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: how `--any` expands an SL into one justification per premise in `api.add_node` / `api.add_justification`, and why that changes AND to OR.

## Explanation

The observations do **not** include the implementation body of `api.add_node` (`reasons/api.py:277`) or `api.add_justification` (`reasons/api.py:406`), and the literal `--any` string was not found. However, the tests establish the behavioral contract using `any_mode=True`.

### Without `any_mode`: one conjunctive justification

`tests/test_any_mode.py::TestAnyModeAdd.test_without_any_single_justification` shows:

```python
api.add_node("x", "Conclusion", sl="a,b,c", db_path=db)
```

produces **one** justification whose antecedents are all three premises:

```text
J1: antecedents = ["a", "b", "c"]
```

So the node’s support condition is conjunctive:

```text
x is supported if a AND b AND c are IN, and the outlist is satisfied.
```

That is why retracting any one premise invalidates that single justification.

### With `any_mode=True`: one justification per premise

`tests/test_any_mode.py::TestAnyModeAdd.test_any_creates_separate_justifications` shows:

```python
api.add_node("x", "Conclusion", sl="a,b,c", any_mode=True, db_path=db)
```

produces **three** justifications, each with one antecedent:

```text
J1: antecedents = ["a"]
J2: antecedents = ["b"]
J3: antecedents = ["c"]
```

Additional tests confirm the consequences:

- `test_any_survives_single_retraction`: retracting `a` leaves `x` IN because `b` or `c` still supports it.
- `test_any_goes_out_when_all_retracted`: retracting all premises makes `x` OUT.
- `test_any_with_single_premise_no_expansion`: `sl="a"` with `any_mode=True` still gives one justification.
- `test_any_preserves_outlist`: each expanded justification gets the same outlist / `unless` condition.
- `test_add_any_returns_low_premise_count`: `api.add_node` returns `premise_count == 1` for the `a,b,c` any-mode expansion.

For `api.add_justification` (`reasons/api.py:406`), `tests/test_any_mode.py::TestAnyModeAddJustification.test_any_expands_add_justification` shows that if `x` already has `SL(a)`, then:

```python
api.add_justification("x", sl="b,c", any_mode=True, db_path=db)
```

adds one justification for `b` and one for `c`, preserving the original:

```text
existing J: ["a"]
new J:      ["b"]
new J:      ["c"]
total:      3 justifications
```

`test_any_add_justification_restores_out_node` shows this can restore an OUT node because the newly added alternative justifications become valid.

### Why this changes AND to OR

A justification is a set of antecedents that must all hold together. A node is supported if **any** of its justifications is valid.

Without `any_mode`:

```text
J1 = [a, b, c]
support = a AND b AND c
```

With `any_mode`:

```text
J1 = [a]
J2 = [b]
J3 = [c]
support = a OR b OR c
```

More precisely, if each expanded justification also carries the same outlist condition:

```text
(J1: a AND outlist_ok)
OR
(J2: b AND outlist_ok)
OR
(J3: c AND outlist_ok)
```

So the comma-separated SL was originally one multi-premise conjunction. `any_mode` splits it into multiple single-premise justifications, and because multiple justifications are disjunctive alternatives, the effective premise relationship becomes OR.

This is also consistent with `tests/test_add_justification.py`, where adding a second justification keeps a node IN after one antecedent is retracted, and can restore an OUT node.

### What is missing

The exact implementation lines that split the SL are not in the observations. The searches for `--any` and bare `any` returned no matches in the API, but the actual identifier is `any_mode`, which would not match `\bany\b` because `_` is a word character. Also, `reasons/mcp_server.py:204` shows an `add_justification` signature without `any_mode`, so the MCP/CLI forwarding path for `--any` is not shown here.

## Topics to Explore

- [file] `reasons/api.py` — Read `add_node` at line 277 and `add_justification` at line 406 to see the exact `any_mode` parameter handling and SL splitting logic.
- [general] `any-flag-cli-plumbing` — Trace how the CLI `--any` flag maps to `any_mode=True`; that mapping is absent from the observations.
- [file] `tests/test_any_mode.py` — Contract tests for per-premise expansion, outlist preservation, retraction behavior, and `premise_count`.
- [file] `tests/test_add_justification.py` — Demonstrates that multiple justifications behave as alternative support paths and can restore OUT nodes.
- [function] `reasons/mcp_server.py:add_justification` — Check whether the MCP wrapper exposes or forwards `any_mode`; the observed signature at line 204 does not include it.

## Beliefs

- `any-mode-add-node-produces-per-premise-justifications` — With `api.add_node(..., sl="a,b,c", any_mode=True)`, the observed tests expect three justifications each with one antecedent.
- `any-mode-add-justification-appends-per-premise-alternatives` — With existing `SL(a)`, `api.add_justification("x", sl="b,c", any_mode=True)` produces three total justifications: the original `a`, plus `b`, plus `c`.
- `multiple-justifications-are-disjunctive-alternatives` — A node with multiple justifications stays IN when one justification’s antecedent is retracted but another valid justification remains.
- `any-mode-preserves-outlist-per-expanded-justification` — Each expanded justification includes the original outlist / `unless` condition.
- `any-mode-premise-count-is-one` — `api.add_node` returns `premise_count == 1` for an any-mode expansion of `a,b,c`, while non-any mode returns 3.
