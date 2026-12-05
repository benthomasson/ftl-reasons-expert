---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Function: Justification in reasons/__init__.py

# Justification

## Purpose

`Justification` is a **dataclass** (declarative data container) that records *why* a node in the belief network should be considered `IN` (believed) or not. It is the core record type of a Doyle-style **Truth Maintenance System (TMS)**: each `Node` in the network carries a list of `Justification` objects, and it is `IN` iff *at least one* of those justifications is currently valid.

The class itself is **purely structural** — it does not evaluate itself, walk the network, or mutate anything. All interpretation of what "valid" means for a given `type` lives in the surrounding reason-maintenance engine (see `tests/test_outlist.py`, `tests/test_add_justification.py`, `tests/test_review_justifications.py`).

The `outlist` field is what makes the system **non-monotonic**: the justification can be defeated later by another belief coming `IN`, which is the whole point of introducing "reasons" instead of a monotonic dependency DAG.

## Contract

**Preconditions**
- Callers who care about semantics must set `type` to `"SL"` or `"CP"` (not enforced — see *Assumptions*).
- Any node ID placed in `antecedents` or `outlist` is assumed to refer to an existing node. The dataclass does **not** validate this; dangling references are tolerated at construction and only matter at evaluation time (see `tests/test_dangling_dependents.py`).

**Postconditions**
- A freshly constructed `Justification` is inert metadata; it does not alter any `Node`.
- `antecedents` and `outlist` are **freshly allocated lists** per instance (thanks to `default_factory=list`), so mutating one instance cannot leak into another.

**Invariants**
- A justification is meaningful only as an element of exactly one `Node.justifications` list.
- For `type == "SL"`, the node it supports is valid iff *all* `antecedents` are `IN` *and* *all* `outlist` members are `OUT`.
- For `type == "CP"`, the node is valid iff the assumptions (taken from `antecedents`) are consistent; the `outlist` is not the operative mechanism for CP justifications, though the field still exists on the record for uniformity.
- `Node.supporting_justification` indexes into `Node.justifications`; a `Justification` reaching `IN` state via that pointer must still be present at that index.

## Parameters

| Field | Type | Default | Meaning | Edge cases |
|---|---|---|---|---|
| `type` | `str` | *(required)* | Justification kind. Should be `"SL"` (Support List) or `"CP"` (Conditional Proof). | Nothing enforces the two values — any string will construct. Downstream code (e.g. the evaluator) is the only guard. |
| `antecedents` | `list[str]` | `[]` (factory) | Node IDs that must be `IN` for an `SL` justification to hold. For `CP`, treated as the assumption set whose consistency is checked. | Empty list means "unconditionally valid" for `SL` (a fabricatable/support-list with no inlist and no outlist is essentially a tautology). Duplicates are not deduplicated. |
| `outlist` | `list[str]` | `[]` (factory) | Node IDs that must be `OUT`. This is the "believe X unless Y" clause enabling non-monotonic retraction. | Empty list = monotonic justification. Should not typically overlap with `antecedents` (would be self-defeating), but that is not rejected. |
| `label` | `str` | `""` | Human-readable tag for debugging / UI. | Not used by evaluation logic. |
| `content_hash` | `str` | `""` | Stable content-addressable identifier of the justification (used by Merkle/export paths — see `tests/test_merkle.py`). | Left empty at construction; callers that care about deduplication or export determinism are expected to populate it. |

## Return Value

None — `Justification` is a `@dataclass`; constructing it returns an instance. It has no methods and therefore returns no computed values. Callers interact with the fields directly.

## Algorithm

No runtime algorithm. The dataclass decorator synthesizes:

1. `__init__(type, antecedents=[], outlist=[], label="", content_hash="")` — using the `field(default_factory=list)` sentinels so each instance gets its own list.
2. `__repr__` and `__eq__` from all fields.
3. `__hash__ = None` (dataclass default), so `Justification` is **unhashable** — it can't be a dict key or set element as-is.

Semantic evaluation is *not* here. Conceptually it is:

- **SL validity**: `all(n.truth_value == "IN" for n in antecedents) and all(n.truth_value == "OUT" for n in outlist)`
- **CP validity**: assumptions consistent ⇔ no contradiction discovered against the assumption set (mechanism lives outside this class, likely tied to `Nogood` in the same module).

## Side Effects

- None at construction beyond allocating two independent lists.
- No I/O, no global registries, no signals.
- Because dataclasses are mutable by default, callers **can** mutate `antecedents`, `outlist`, `label`, `content_hash`, and `type` after construction. Nothing here guards against that; invariants are enforced only by the surrounding code that owns the `Node`.

## Error Handling

- **No exceptions** are raised by the class itself. There is no `__post_init__`, so no validation of `type`, no cross-check that `antecedents ∩ outlist == ∅`, no check that referenced node IDs exist.
- Type mismatches (e.g. passing a string for `antecedents`) are silently accepted — Python does not enforce dataclass annotations at runtime. Downstream failures (iterating a string character-by-character, `AttributeError` on `.id`) are the caller's problem.
- Callers must handle malformed justifications themselves; nothing in this class signals them.

## Usage Patterns

Typical construction inside a prospect node:

```python
j = Justification(
    type="SL",
    antecedents=["premise_a", "premise_b"],
    outlist=["counterexample"],
    label="default rule",
)
node.justifications.append(j)
```

Common patterns:
- **Multiple justifications per node** — resilience against one justification being defeated; the node stays `IN` as long as any one holds.
- **SL + empty outlist** = classic monotonic implication.
- **SL + non-empty outlist** = default logic ("believe the bird flies unless `penguin` is believed").
- **CP** = assumption-based reasoning (conditional proof); the validity check is consistency of assumptions rather than a fixed immediate-support test.
- Used by `tests/test_outlist.py` to verify retraction cascades, by `tests/test_add_justification.py` / `tests/test_remove_justification.py` to exercise the mutation API, and by `tests/test_review_justifications.py` for auditing.

**Caller obligations**:
- Do not rely on this object to keep itself consistent; the network/reasoner must maintain `Node.truth_value` correctness reactively when antecedent or outlist membership changes.
- If constructing a `Justification` for serialization/Merkle purposes, populate `content_hash` deterministically (order-sensitive `antecedents`/`outlist` lists feed into the hash).
- Remember that a `Node` with **no** justifications is by definition a premise and is `IN` by default (see `Node` docstring), so a `Justification` is only needed for derived nodes.

## Dependencies

- **`dataclasses` (stdlib)** — `@dataclass`, `field`. Only dependency in the file.
- **Semantically coupled to**:
  - `Node` (same module) — the consumer that owns a list of these and uses `truth_value` plus `supporting_justification` index.
  - `Nogood` (same module) — records contradictions relevant to CP-style assumption consistency.
  - The reason-maintenance evaluator in the wider package (invoked from tests like `test_any_mode.py`, `test_backtracking.py`, `test_outlist.py`), which is what actually interprets `type` and traverses `outlist`.

## Assumptions Not Enforced by the Type System

These are real assumptions the surrounding engine makes that `Justification` itself cannot check:

1. **`type ∈ {"SL", "CP"}`** — the annotation is just `str`.
2. **Node IDs referenced in `antecedents`/`outlist` exist** — no referential integrity is enforced on construction.
3. **`outlist` semantics depend on `Node.truth_value == "OUT"`** — if a caller writes `"FALSE"` or `0` into a node's truth value, outlist matching silently breaks.
4. **`content_hash` is unique** across distinct justifications for the same node — nothing enforces uniqueness.
5. **`label` is stable** — deduplication code that keys on `label` will misfire if labels are re-used or edited.
6. **Lists are not shared** between instances — true today thanks to `default_factory`, but callers who override `antecedents=[...]` with a shared list re-introduce the risk.
7. **A CP justification's assumption set equals `antecedents`** — implicit in the docstring, not visible in the field names.

## Topics to Explore

- [file] `reasons/__init__.py` — Shows `Node` and `Nogood` alongside `Justification`; the docstrings there spell out how the truth-value state machine is coupled to justification lists.
- [function] `reasons/__init__.py:Node` — `truth_value`, `supporting_justification`, and `dependents` are the fields that consume `Justification`; understanding them clarifies the data contract.
- [file] `tests/test_outlist.py` — Concretely exercises the non-monotonic behavior: `outlist` invalidation, cascading retraction, and re-entry when the defeater goes `OUT`.
- [file] `tests/test_merkle.py` — Reveals how `content_hash` on `Justification` participates in content-addressable export; critical if you intend to populate it.
- [general] `doyle-1979-tms` — The original Doyle paper on Truth Maintenance Systems; explains why `SL`/`CP` are the two canonical justification types and how `outlist` implements non-monotonicity.

## Beliefs

- `justification-is-dataclass-without-validation` — `Justification` is a plain `@dataclass` with no `__post_init__`; it accepts any `type` string and any lists without raising.
- `node-is-in-iff-any-justification-valid` — Per the `Node` docstring, a derived node's `truth_value` is `IN` iff at least one entry in `justifications` currently holds.
- `sl-justification-requires-all-antecedents-in-and-outlist-out` — For `type == "SL"`, validity is the conjunction of all `antecedents` being `IN` and all `outlist` members being `OUT`.
- `justification-outlist-enables-nonmonotonic-retraction` — Populating `outlist` lets a currently-supported node be retracted when a defeater later becomes `IN`, which is the only mechanism for non-monotonic behavior in this data model.
- `justification-uses-field-default-factory-for-list-safety` — Both mutable list fields use `field(default_factory=list)`, guaranteeing per-instance list identity so mutations cannot leak between justifications.
