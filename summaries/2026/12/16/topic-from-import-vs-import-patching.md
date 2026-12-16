---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Practice distinguishing the two cases on a scratch module to internalize the rule.

# Practice: distinguishing the two cases on a scratch module

## First, an honesty check on scope

The provided observations **do not contain the phrase** "scratch module", "internalize", "distinguish the two", "two cases", "rule", "case 1/2", or "Case 1/2" — every search returns `total_count: 0`. So there is no existing scratch module in the repo to point at, and no single document that names *which* rule the instruction refers to. The reader is expected to **build** the scratch module themselves.

That said, the code does name two candidate "two cases" rules explicitly, and those are what the practice should target:

| Two-case rule | Source of truth |
|---|---|
| **SL vs. CP** justifications | `reasons/__init__.py` lines 9–19 (Justification docstring and `type: str  # "SL" or "CP"`) |
| **Premise vs. justified** nodes | `reasons/__init__.py` lines 26–35 (`A node is IN if ANY of its justifications is valid. A premise has no justifications and is IN by default.`) |
| **Retraction vs. restoration** | `CLAUDE.md` "Key Concepts" and "Design Decisions" (retracted nodes stay in DB to enable restoration) |

## What the dataclasses actually pin down

`reasons/__init__.py` lines 7–19 define `Justification` with three semantically meaningful fields:

- `type`: the discriminator, documented as `"SL"` or `"CP"`.
- `antecedents` (alias: inlist): "must be IN".
- `outlist`: "must be OUT".
- The docstring scopes the SL rule precisely: *"node is IN iff ALL antecedents (inlist) are IN AND ALL outlist nodes are OUT"* (`reasons/__init__.py` lines 11–12).
- CP is documented as *"node is IN iff assumptions are consistent"* (line 13) — note this is **not** the same predicate as SL. That is exactly the two-case distinction to internalize.

`reasons/__init__.py` lines 26–35 define `Node` with `truth_value: str = "IN"` and `justifications: list[Justification] = field(default_factory=list)`, plus `supporting_justification: int | None` — the index of the justification that currently holds the node IN. A `Node` with an empty `justifications` list is a **premise** and stays IN; any other `Node` must have at least one valid `Justification` for `truth_value == "IN"`.

## What is missing and cannot be verified from the observations

The actual **validity predicate** is not in the provided files. `reasons/__init__.py` only declares structures. The code that decides "is this SL justification satisfied?" and "is this CP justification satisfied?" lives in `reasons/network.py`, which was **not returned** in the observations. Likewise the API surface (`reasons/api.py`), the non-monotonic tests (`tests/test_outlist.py`), the cascade/diamond tests (`tests/test_network.py`), and the Merkle justification hashing (`reasons/merkle.py`) are all absent. So a scratch module can be written against the dataclasses, but running it end-to-end through the propagation engine **requires** those files.

## A concrete scratch module to write

The point of the scratch module is to make the SL/CP distinction *falsifiable* by asserting the two cases against known input. Keep it outside the package, import only what you can see:

```python
# scratch/two_cases.py  -- run with: uv run python scratch/two_cases.py
from reasons import Justification, Node

# ---- Case 1: SL justification (monotonic + non-monotonic mix) ----
# Docstring contract: IN iff ALL antecedents IN and ALL outlist OUT.
sl = Justification(type="SL", antecedents=["a", "b"], outlist=["c"])
assert sl.type == "SL"
assert sl.antecedents == ["a", "b"]
assert sl.outlist == ["c"]

# ---- Case 2: CP justification (assumption consistency) ----
cp = Justification(type="CP", antecedents=["a"], outlist=[])
assert cp.type == "CP"

# ---- Premise: no justifications -> IN by default ----
premise = Node(id="a", text="premise")
assert premise.justifications == [] and premise.truth_value == "IN"

# ---- Justified node: IN only if some justification is valid ----
justified = Node(id="d", text="derived", justifications=[sl, cp])
assert justified.truth_value == "IN"  # default; real validity is computed elsewhere
```

Two assertions are deliberately **not** made: whether `sl` is satisfied when `c` is IN (it must not be — the outlist is violated), and whether `cp` is satisfied when the assumption set is inconsistent. Those belong to `reasons/network.py`, and asserting them here without the engine would be guessing.

## How to internalize the rule

1. **Pin the SL predicate first** from `reasons/__init__.py` lines 11–12. It is a conjunction over two lists with opposite polarities: `all(antecedents IN) AND all(outlist OUT)`. Write both the satisfying and the violating input for each list — four subcases — and label each.
2. **Then treat CP as the contrasting case**, quoting line 13. Its docstring is *about consistency*, not about antecedent membership, so expect the predicate to differ from SL in at least one clause.
3. **Add premise vs. non-premise as a second-axis distinction**, because `Node` lines 26–35 make "empty justifications" a distinct code path from "any justification valid". A premise short-circuits to IN; a justified node must search its `justifications` list and pick the first valid one (the index stored in `supporting_justification`).
4. **Promote the scratch module into a real test once `network.py` is available** — the existing test files in `CLAUDE.md` (`tests/test_outlist.py`, `tests/test_network.py`) are the canonical homes for the two cases; a scratch module that passes only dataclass assertions is a rehearsal, not a regression test.

The `reasons_lib/__init__.py` shim (3 lines) is a useful reminder that importing `reasons` is the supported path; the scratch module should use `from reasons import Justification, Node` so a future rename of the shim does not break the practice artifact.

## Topics to Explore

- [file] `reasons/network.py` — Located by `CLAUDE.md` but absent from observations; contains the actual SL/CP validity predicate and the BFS propagation that the scratch module cannot assert against.
- [function] `reasons/__init__.py:Justification` — The dataclass that encodes the two-case rule in its `type: str  # "SL" or "CP"` field; instantiate it directly in the scratch module.
- [function] `reasons/__init__.py:Node` — The `justifications`, `supporting_justification`, and `truth_value` fields that decide whether the premise/justified distinction holds.
- [file] `tests/test_outlist.py` — Non-monotonic outlist cases; the "unless Y" behavior that distinguishes SL-with-outlist from plain monotonic SL.
- [file] `tests/test_network.py` — Diamond dependency and cascade tests; the retraction-vs-restoration counterpart of the SL/CP distinction.

## Beliefs

- `justification-has-sl-or-cp` — `Justification.type` is documented to accept exactly `"SL"` or `"CP"` (`reasons/__init__.py:16`).
- `sl-requires-all-antecedents-in-and-outlist-out` — An SL justification is valid iff every antecedent is IN and every outlist node is OUT (`reasons/__init__.py:11-12`).
- `node-is-in-if-any-justification-valid` — A `Node` with a non-empty `justifications` list is IN only when at least one entry is valid (`reasons/__init__.py:29-30`).
- `premise-has-empty-justifications-and-defaults-in` — A premise is a `Node` whose `justifications` list is empty and whose `truth_value` default is `"IN"` (`reasons/__init__.py:30,33`).
- `reasons-lib-extends-reasons` — `reasons_lib/__init__.py` is a 3-line backwards-compat shim that star-imports from `reasons` (`reasons_lib/__init__.py:1-3`).
