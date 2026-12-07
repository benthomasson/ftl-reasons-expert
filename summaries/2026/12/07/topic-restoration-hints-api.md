---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: How `api.retract_node` decides which multi-premise SL nodes get flagged and constructs `all_premises` vs `surviving_premises`.

## How `retract_node` appears to build the hint

The observations give only part of `reasons/api.py:retract_node` (defined at `reasons/api.py:473`). The function body around the hint construction is not included, but the visible lines show the key output fields:

- `reasons/api.py:504` sets `"all_premises": j.antecedents`
- `reasons/api.py:505` sets `"surviving_premises": still_in`

So the function does **not** appear to invent `all_premises` at this point. It copies the antecedent set from a justification object `j`. In other words, `all_premises` is the full premise set of the justification being considered.

`surviving_premises`, by contrast, is the local variable `still_in`. The line assigning `still_in` is outside the observed snippet, so the exact filtering code is not visible. However, `tests/test_any_mode.py:160-163` shows a hint where:

- `"a"` is in `all_premises`
- `"a"` is **not** in `surviving_premises`
- `"b"` and `"c"` are in `surviving_premises`

And `tests/test_any_mode.py:207-208` states that only premises that are still **IN** appear in `surviving_premises`. That strongly suggests `still_in` is computed earlier by filtering `j.antecedents` to those premises whose truth value remains IN after the retraction.

The exact “which multi-premise SL nodes get flagged” predicate is not visible. Based on the surrounding names and tests, the likely shape is:

- examine justifications affected by the retracted node
- focus on multi-premise justifications (`j.antecedents` has more than one premise)
- compute which premises remain IN after retraction
- emit a hint containing the full antecedent set and the surviving subset
- likely suppress the hint when no premises survive, consistent with `tests/test_any_mode.py:165` named `test_no_hint_when_all_premises_out`

That last point is inference, not proven by the observed lines. The actual condition lives in the missing `retract_node` body before `reasons/api.py:504`.

There is also separate `all_premises` logic in `reasons/network.py:349-362` and `reasons/pg.py:3298-3310`, where an `all_premises` set is initialized, updated from `assumptions`/`premises`, and iterated. The observations do not show whether `api.retract_node` delegates to that logic or whether those are independent code paths.

## What is missing

To fully answer the question, we would need:

- the full body of `reasons/api.py:retract_node` around lines 473-506
- where `still_in` is assigned
- the condition that decides which justifications/nodes are added to the hint list
- the definition of `Justification.antecedents`
- whether “multi-premise SL” means `len(j.antecedents) > 1`, a node mode such as ANY, or something else

## Topics to Explore

- [function] `reasons/api.py:retract_node` — Full function body will show the exact predicate and construction of `still_in`.
- [file] `reasons/network.py` — Lines 349-362 contain another `all_premises` computation; check whether retraction delegates here.
- [file] `reasons/pg.py` — Lines 3298-3310 mirror the PostgreSQL backend’s premise computation.
- [file] `tests/test_any_mode.py` — Lines 160-220 encode expected `all_premises` and `surviving_premises` behavior.
- [general] `justification-antecedents-and-truth-values` — Needed to understand what `j.antecedents` contains and what “still IN” means.

## Beliefs

- `retract-node-reports-all-premises-as-justification-antecedents` — In `reasons/api.py:504`, `all_premises` is assigned directly from `j.antecedents`.
- `retract-node-reports-surviving-premises-as-still-in` — In `reasons/api.py:505`, `surviving_premises` is assigned directly from the local variable `still_in`.
- `surviving-premises-contain-only-still-in-nodes` — `tests/test_any_mode.py:208` states that only premises still IN appear in `surviving_premises`.
- `retracted-premise-appears-in-all-premises-not-surviving-premises` — `tests/test_any_mode.py:160-163` asserts `a` is in `all_premises` but absent from `surviving_premises`, while `b` and `c` appear in `surviving_premises`.
- `cli-exposes-retract-hint-premise-sets` — `reasons/cli.py:131` and `reasons/cli.py:133` print `surviving_premises` and `all_premises` from a retraction hint.
