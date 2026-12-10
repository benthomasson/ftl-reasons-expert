---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: How `--any` expansion interacts with `supporting_justification`, restoration hints, and entrenchment; recommends adding an explicit `mode` field or an invariant test matrix.

## How `--any` expansion interacts with `supporting_justification`, restoration hints, and entrenchment

`--any` is not a separate reasoning engine; it is a **structural expansion** performed at creation time. In `reasons/api.py`, `add_node` and `add_justification` accept `any_mode: bool = False` (`reasons/api.py:287`, `reasons/api.py:413`) and, when true, split a multi-premise SL into one justification per antecedent (`reasons/api.py:313`, `reasons/api.py:432`). The tests make this explicit: `api.add_node("x", ..., sl="a,b,c", any_mode=True)` creates three justifications, each with exactly one antecedent (`tests/test_any_mode.py:21-28`). The same applies to `add_justification` (`tests/test_any_mode.py:103-113`).

That expansion is the root of the interactions below.

### 1. Interaction with `supporting_justification`

`supporting_justification` is stored as an integer index into a node’s `justifications` list:

- `reasons/__init__.py:37` — `supporting_justification: int | None = None  # index into justifications list`
- `reasons/storage.py:29` — persisted as `supporting_justification INTEGER DEFAULT NULL`
- `reasons/network.py:971` — set via `node.supporting_justification = i`
- `reasons/derive.py:126` — used to select a single justification for depth computation:
  ```python
  si = node_data.get("supporting_justification")
  if si is not None and 0 <= si < len(all_justifications):
      justifications = [all_justifications[si]]
  ```

`--any` expansion changes the length and ordering of the `justifications` list. A multi-premise SL that would have been one justification becomes N justifications. If `supporting_justification` is assigned before or during expansion, or if it is later recomputed, the index must remain valid and point to the intended justification.

The test suite does **not** assert `supporting_justification` after any-mode expansion. That is a gap. For example, after:

```python
api.add_node("x", "Conclusion", sl="a,b,c", any_mode=True, db_path=db)
```

we should know whether `supporting_justification` is `None`, or a valid index into the three expanded one-antecedent justifications, and whether that index updates correctly when premises are retracted/asserted. `derive.py:126` will silently fall back to all justifications if the index is `None` or out of range, but that fallback hides stale-index bugs.

### 2. Interaction with restoration hints

Restoration hints are produced by `retract_node` and returned as `restoration_hints` (`reasons/api.py:482-509`). The CLI prints them via `_print_restoration_hints` (`reasons/cli.py:128`, `reasons/cli.py:151-152`). The tests define the expected semantics:

- A retraction that cascades a multi-premise SL node OUT produces a hint with `all_premises`, `surviving_premises`, and `node_id` (`tests/test_any_mode.py:151-166`).
- Single-premise SL nodes produce no hints (`tests/test_any_mode.py:176-183`).
- Nodes created with `--any` produce no false-alarm hints because each expanded justification has one premise (`tests/test_any_mode.py:199-203`).

So pure any-mode nodes are intentionally “hint-free” after expansion: the original OR semantics has been erased into multiple one-premise justifications, and the hint logic—which looks for multi-premise SL nodes with surviving premises—does not fire. That matches `test_hint_with_any_flag_no_false_alarm`.

The risky case is **mixed all/any justifications**. If a node has one multi-premise all-mode justification and several any-mode one-premise justifications, hint generation may inspect only one justification or may use `supporting_justification` to choose which one to inspect. If the supporting justification is one of the expanded one-premise justifications, a multi-premise hint could be missed; if it inspects all justifications, it may produce a hint that is technically true for one justification but potentially confusing given alternative justifications. The existing tests do not cover mixed-mode nodes, and the exact hint-generation body around `reasons/api.py:482-509` is not fully shown in the observations.

### 3. Interaction with entrenchment

Entrenchment is computed in `reasons/network.py:_entrenchment` (`reasons/network.py:291-300`) and used to sort `find_culprits` candidates least-entrenched-first (`reasons/network.py:340-377`; PostgreSQL variant in `reasons/pg.py:3318-3330`). Entrenchment itself does not directly read `supporting_justification`, but it does depend on graph structure such as dependents, premise/derived status, source backing, and belief type.

Any-mode expansion can affect the reasoning around entrenchment in two places:

1. **Dependents count**: Each expanded one-antecedent justification still references its premise, so premises `a`, `b`, and `c` all remain dependencies of `x`. The dependents count likely stays the same as the all-mode conjunctive case, but this should be verified.
2. **`find_culprits` resolution**: With any-mode, retracting a single premise should not resolve `x` if other any-mode justifications remain. A naive `find_culprits` implementation that treats each justification as conjunctive could incorrectly claim that retracting `a` resolves `x`. Entrenchment sorting still applies, but candidate resolution must account for multiple justifications. The observations show the sorting code but not the full resolution logic, so this is a key invariant to test.

### Recommendation: explicit `mode` field and an invariant test matrix

The current design makes `any_mode` a **creation-time boolean** and does not persist a distinct mode on the node or justification. `derive.py` already parses `Mode: ALL|ANY` from LLM proposals (`reasons/derive.py:664`, `reasons/derive.py:687`), but converts it to a boolean for `add_node`. After expansion, an any-mode one-antecedent justification is structurally indistinguishable from a normal single-premise SL justification. That loss of information makes `supporting_justification`, restoration hints, and `find_culprits` harder to reason about.

Add an explicit persisted field such as:

- `node.mode: "all" | "any"` for nodes created via any-mode expansion, or
- `justification.mode: "all" | "any"` / `justification.expansion: "any"` on each justification.

Then add an invariant test matrix covering:

- `add_node` / `add_justification` / derive-created nodes
- `mode = all`, `mode = any`, and mixed all+any justifications on the same node
- `supporting_justification = None`, valid index, stale/out-of-range index
- retract/assert cascades and expected `restoration_hints`
- `find_culprits` resolution with multiple one-antecedent justifications
- export/import round-trip preserving mode and `supporting_justification`

Without that, the most important invariants are currently only implicit in `tests/test_any_mode.py`.

## Topics to Explore

- [file] `reasons/api.py` — Inspect `add_node` / `add_justification` around lines 287–432 and `retract_node` around 482–509 for the exact expansion and hint-generation code.
- [function] `reasons/network.py:_entrenchment` — Verify how dependents and belief type are computed when a node has multiple one-antecedent justifications.
- [function] `reasons/network.py:find_culprits` — Check whether candidate resolution correctly handles any-mode’s multiple justifications instead of treating them as conjunctive.
- [file] `reasons/storage.py` — Confirm there is no persisted mode column and assess where an explicit `mode` field would be added.
- [file] `tests/test_any_mode.py` — Extend with mixed all/any tests and assertions on `supporting_justification` after expansion.

## Beliefs

- `any-mode-expansion-produces-one-antecedent-justifications` — `api.add_node` and `api.add_justification` with `any_mode=True` split a multi-premise SL into one justification per antecedent, each with a single antecedent (`reasons/api.py:313`, `reasons/api.py:432`; `tests/test_any_mode.py:21-28`).
- `supporting-justification-is-a-justification-list-index` — `supporting_justification` is stored as an integer index into the node’s `justifications` list (`reasons/__init__.py:37`, `reasons/storage.py:29`, `reasons/network.py:971`).
- `any-mode-is-not-persisted-as-a-mode-field` — `any_mode` is a creation-time boolean parameter and is not stored as a distinct node or justification field; after expansion it is structurally identical to multiple separately added single-premise justifications (`reasons/api.py:287`, `reasons/api.py:413`; no mode column in `reasons/storage.py:29`).
- `restoration-hints-require-multi-premise-justifications` — Pure any-mode nodes produce no restoration hints because every expanded justification has one antecedent, so the multi-premise hint condition is not met (`tests/test_any_mode.py:199-203`; hint return at `reasons/api.py:482-509`).
- `entrenchment-sorts-find-culprits-candidates` — `_entrenchment` ranks candidates least-entrenched-first for `find_culprits` (`reasons/network.py:291-300`, `reasons/network.py:340-377`), so any-mode’s effect on whether a premise can resolve a node must be handled in candidate resolution rather than entrenchment scoring alone.
