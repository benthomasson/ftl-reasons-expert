---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: The core domain vocabulary (IN/OUT, premise vs derived, SL/CP, inlist/outlist) as actually implemented, not as described in the README.

# Core Domain Vocabulary: As Implemented

The README vocabulary maps onto a small set of concrete mechanisms. Below is what the code actually does, keyed to file/line references in the observations.

## 1. IN / OUT — the truth value on every node

**IN** and **OUT** are the only two values of a node's `truth_value` field.

- **Storage**: `reasons/storage.py` SCHEMA (line ~40) declares `truth_value TEXT NOT NULL DEFAULT 'IN'` on the `nodes` table, plus a separate `retracted_at TEXT DEFAULT ''` timestamp column. Columns like `reviewed_at`, `verified_at` sit alongside, but only `truth_value` drives reasoning.
- **Propagation log**: `reasons/storage.py` (the `propagation_log` table) records `(timestamp, action, target, value)` — every `assert_node` / `retract` that changes status writes here.
- **Cascades**: `reasons/network.py` (near line 979) and `tests/test_outlist.py` show that flipping a node's truth_value propagates through downstream justifications. `Network.assert_node("y")` returns a `changed` set (see `tests/test_outlist.py::test_assert_outlist_node_retracts_dependent`).
- **Getter/setter**: `api.assert_node` / `api.retract_node` (used in `tests/test_outlist.py::test_add_with_unless`) are the CLI/API surface for flipping IN/OUT.

There is no `locate_in_out_status` hit in the observations (the regex `\b(IN|OUT)\b` returned nothing — likely obscured by regex/escape handling), but the storage schema and test file confirm the exact literal values are `'IN'` and `'OUT'`.

## 2. Premise vs. Derived — a computed classification, not a stored flag

**Neither "premise" nor "derived" is a column or field.** It is inferred at reasoning time:

- **Derived** = node appears in the `derived` dict (i.e., has at least one row in the `justifications` table). In `reasons/derive.py`, `_get_depth` (lines ~103–125) returns `0` when `node_id not in derived`, and `max(antecedent depths) + 1` otherwise.
- **Premise** = depth-0: a node with no justifications. This matches the comment at `reasons/derive.py` lines ~33–36: "Base premises (depth-0): Observable facts with no justifications".
- **Storage**: `reasons/storage.py` keeps the split in two tables — `nodes` (facts *and* conclusions) and `justifications` (only the *derived* ones). The `nodes.supporting_justification` column is a rowid pointer into `justifications`, tracking *which* justification currently justifies the node.
- **Implication for the reader**: A "premise" is not permanently categorised. A node with no justifications and a node whose only justification is currently invalid are both depth-0 in appearance, but the premise has *no* row in `justifications` while the derived node has one.

## 3. SL / CP — the two justification types

The `Justification` dataclass lives in `reasons/__init__.py` (lines ~19–21):

```python
type: str  # "SL" or "CP"
antecedents: list[str] = field(default_factory=list)  # inlist: must be IN
outlist: list[str] = field(default_factory=list)      # must be OUT
```

- **SL (Support List)** — *fully implemented*. The comment at `reasons/__init__.py` line ~11: "node is IN iff ALL antecedents (inlist) are IN AND ALL outlist nodes are OUT." Evaluated at `reasons/network.py` line ~979.
- **CP (Conditional Proof)** — *only partially visible in the observations*. The comment at `reasons/__init__.py` line ~13 says "node is IN iff assumptions are consistent," and `reasons/network.py` line ~982 groups them: `if j.type in ("SL", "CP"):`. But the observation window cuts off before the CP-specific branch. **This is the biggest gap in the current observations.**
- **Storage**: The `justifications` table stores `type`, `antecedents_json`, `outlist_json`, `label`, and `content_hash` (used for change detection). CP and SL share the *same* row shape — the only differentiator is the `type` string.

Practically: SL is the workhorse (every importer emits `type="SL"` — see `reasons/import_agent.py` lines 62, 115, 147; `reasons/import_beliefs.py` line 239). CP is exposed in the API (`reasons/api.py` lines 300–301) but the codebase prefers SL for everything derived.

## 4. Inlist / Outlist — the two lists on an SL justification

**Inlist ≡ `antecedents`; Outlist ≡ `outlist`.** They are serialised as `antecedents_json` / `outlist_json` in `reasons/storage.py`.

Semantics, ordered from the tests to the implementation:

| Rule | Where |
|---|---|
| Node is IN iff every antecedent is IN **and** every outlist member is OUT | `reasons/network.py:979`, `reasons/__init__.py:11` |
| A missing outlist node counts as OUT (so it doesn't block the belief) | `tests/test_outlist.py::test_outlist_node_not_in_network` |
| Multiple outlist nodes must **all** be OUT (i.e. it's AND, not OR) | `tests/test_outlist.py::test_multiple_outlist_nodes` — "both must be OUT" |
| Asserting an outlist node cascades the dependent node OUT, and cascades further | `tests/test_outlist.py::test_outlist_cascade_through_chain` |
| Retracting the outlist node restores the dependent node | `tests/test_outlist.py::test_retract_outlist_node_restores_dependent` |
| A node stays IN if **any** one of its justifications is valid | `tests/test_outlist.py::test_alternate_justification_survives_outlist` — "backup" justification |

**This is Doyle's non-monotonic addition.** A plain SL justification is monotonic: asserting more input nodes only makes the conclusion *more* justified. Adding an outlist makes it non-monotonic: asserting `y` can *retract* `x`. This is why `derive.py` (lines 57, 80) describes `GATE` proposals as "positive claim unless a negative claim (bug/gap/issue)".

## 5. DERIVE vs. GATE — how the vocabulary surfaces in the LLM protocol

`reasons/derive.py:parse_proposals` supports both:

- `### DERIVE <id>` → SL justification with antecedents only
- `### GATE <id>` → SL justification with antecedents **plus** an `Unless:` outlist (lines ~412–414 acknowledge the older `### GATE (outlist):` syntax)

So "GATE" is not a different justification type — it's sugar for "SL justification whose outlist is non-empty." Confirming this: `reasons/import_agent.py` line 223 adds `[inactive_id]` to the outlist of every imported belief so it acts as a gate keyed on `agent:inactive`.

## 6. Where SL beats the README

Three behaviours are *only* visible in code/tests, not in comments:

1. **`supporting_justification` pointer** — `nodes.supporting_justification` (storage.py schema) and `derive.py:_get_depth` (lines ~113–117: `si = node_data.get("supporting_justification")`) — the network tracks *which* justification is currently keeping the node IN. Explains why you don't need to invalidate the whole node on cascade when only one justification changed.
2. **`content_hash` on justifications** — used to detect changes between saves (storage.py, `justifications.content_hash`). Not part of the domain model per se, but it means renaming alone won't invalidate a justification.
3. **Outlist nodes that don't exist are silently OUT** — no error, no validation. `tests/test_outlist.py::test_outlist_node_not_in_network` enforces this. This is intentional laxity; it lets you write "unless Y" before Y exists.

## What's missing from the observations

- **The `Network` recompute function** around line 979 of `network.py` — the observation shows the *comment* and the `if j.type in ("SL", "CP"):` dispatch, but not the SL/CP validity bodies. That is the actual, authoritative implementation of `inlist`/`outlist` evaluation.
- **CP branch body** — line ~982 dispatches CP alongside SL, but we don't see whether the computation differs or is aliased. The README wording ("assumptions consistent") suggests a different predicate that we cannot verify.
- **`Network.explain` trace shape** — `tests/test_outlist.py::test_explain_shows_outlist_on_valid` asserts a `steps[0]["outlist"]` key and a `"violated_outlist"` key for the failing case, but the construction is in network.py, unseen.
- **`the api.get_status` output** — used in `test_add_with_unless` to read `x_node["truth_value"]`, but the projection (which other fields survive) is in `api.py`, unseen.

## Topics to Explore

- [function] `reasons/network.py:_recompute` (around line 979) — The authoritative SL/CP validity computation and cascade engine; everything above is calling it
- [file] `reasons/__init__.py` — The `Justification` dataclass: the single source of truth for the SL/CP/inlist/outlist contract
- [function] `reasons/network.py:assert_node` — Entry point for IN propagation; returns the `changed` set callers observe
- [general] `CP-justification-evaluation` — Compare the CP branch in network.py against SL; the README's "assumptions are consistent" is not evidenced in the observations
- [file] `tests/test_outlist.py` — Behavioral specification for non-monotonic semantics; catches the "absent outlist node = OUT" and "multiple outlist = AND" rules the comments miss

## Beliefs

- `IN-maps-to-truth-value-asserted` — A node's IN status is stored in the `nodes.truth_value` column with default `'IN'`; asserting or retracting flips it and writes a row to `propagation_log`.
- `premise-is-node-without-justifications` — Premise vs. derived is not a stored flag; `derive.py:_get_depth` classifies a node as depth-0 (premise) iff it is absent from the `derived` dict, i.e., has no row in the `justifications` table.
- `SL-requires-all-inlist-IN-and-all-outlist-OUT` — An SL justification is valid only when every antecedent is IN and every outlist node is OUT (`reasons/network.py:979`).
- `outlist-enables-non-monotonic-reasoning` — Asserting an outlist node cascades dependent nodes OUT and retracting restores them, so SL justifications with a non-empty outlist are non-monotonic.
- `node-holds-if-any-justification-valid` — A node is IN if at least one of its justifications is valid; `nodes.supporting_justification` records which one, and `tests/test_outlist.py::test_alternate_justification_survives_outlist` relies on this redundancy.
