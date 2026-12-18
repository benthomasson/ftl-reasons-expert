---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Needed to understand what `j.antecedents` contains and what “still IN” means.

# Understanding `j.antecedents` and "Still IN"

## What `j.antecedents` contains

`j.antecedents` is a field on the `Justification` dataclass defined at `reasons/__init__.py:7-20`:

```python
antecedents: list[str] = field(default_factory=list)  # inlist: must be IN
```

It is a **list of node IDs** (strings) — the "inlist" or *support list* of a justification. Per `reasons/__init__.py:11`:

> `- SL (Support List): node is IN iff ALL antecedents (inlist) are IN`

So `j.antecedents` holds the **logical prerequisites** that a node's justification rests on:

- Each entry is an existing belief ID. In `reasons/derive.py:52-57`, proposed conclusions must reference real node IDs, and rules say *"Only include load-bearing antecedents"* and *"must have at least 2 antecedents"*.
- They are comma-joined into an SL declaration in the derive output at `reasons/derive.py:655`: `sl = ",".join(p["antecedents"])`, and serialized as `"antecedents"` in the justification dicts at `reasons/derive.py:401` and `reasons/derive.py:428`.
- The reverse index is built from them: `Network._rebuild_dependents` (`reasons/network.py`) iterates each `j.antecedents` to register `dep_id ∈ dependents[ant_id]`. This is how retraction propagation knows which nodes to revisit.
- They appear in derived markdown/card exports (`reasons/export_card.py:24`, `reasons/export_markdown.py:81`) as `depends_on`.
- They are the inlist counterpart to `j.outlist` — the "unless" list. In `reasons/derive.py:33-34`:
  > *Derived conclusions (depth-1+): Justified by antecedents via SL (support-list) rules*
  > *Outlist-gated conclusions: Justified by antecedents UNLESS certain nodes are IN*

So conceptually: `antecedents` = "must all be IN for this SL to support the node"; `outlist` = "must all be OUT for this SL to support the node."

### ALL vs ANY semantics

`reasons/derive.py:63` documents that each derivation is classified as **ALL** (every antecedent needed — retracting any one retracts the conclusion) or **ANY** (convergent evidence — survives while at least one is IN). The mode is encoded in the Justification (via type / label — see `reasons/__init__.py`, and exercised in `tests/test_any_mode.py`). This affects how `_compute_truth` evaluates `antecedents` when propagating.

## What "still IN" means

A `Node` has a boolean-ish truth state stored in `node.truth_value` with values `"IN"` or `"OUT"`. The TMS algorithm in `reasons/network.py` maintains this automatically:

1. **Premises (no justifications)** are `"IN"` by default — see `Network.add_node`:
   > `# Premise — IN by default` → `node.truth_value = "IN"`
2. **Derived nodes** compute truth from their justifications via `_compute_truth(node)`.
3. **Retraction cascades**: `Network.retract` sets a node to `"OUT"` and calls `_propagate(node_id)` to recompute `dependents` — any node whose antecedents are no longer all IN (under ALL mode) or whose outlist gate flipped (under outlist semantics) also becomes OUT.
4. **Restoration**: `Network.assert_node` flips a node back to `"IN"` and re-propagates, so nodes that depend on it may come back IN without re-derivation ("Retracted nodes stay in the network (enables restoration without rederivation)" — module docstring).

Therefore **"still IN"** means: after the propagation cascade triggered by some retraction, this node's `truth_value` is still `"IN"` — it survived. It is not necessarily a premise, just a belief whose justifications still hold.

Where it appears:

- **CLI reporting** — `reasons/cli.py:134`: `print(f"    Surviving premises still IN: {surviving}")` — after retraction, list the premises not killed.
- **Tests as assertions of propagation**:
  - `tests/test_any_mode.py:208` — *"Only premises that are still IN appear in surviving_premises."*
  - `tests/test_derive.py:744` — *"Verify only one is still IN"* (checks retraction cascade).
  - `tests/test_derive.py:893` — *"The user's chosen belief is still IN"* (checks restoration/assert).
  - `tests/test_summarize.py:129` — *"b should appear in IN section (it's still IN)."*
  - `tests/test_sync_agent.py:179` — *"Sync with unchanged remote (alpha-fact still IN)"* (idempotency check).

In short, "still IN" is the observable outcome of the Doyle TMS propagation: a node whose truth is not flipped OUT after a retraction/assertion event.

## What the observations do **not** show

- The body of `Network._compute_truth` is referenced (`reasons/network.py`) but not included. It is the exact function that evaluates `SL`/`ANY`/`ALL`/`outlist` against `node.truth_value` of the antecedents.
- The full `Justification` dataclass in `reasons/__init__.py` (only lines 7–20 shown) — the `type` field (SL vs CP), `outlist` field, and any `mode`/`label` semantics need confirmation.
- The `Node` dataclass (referenced in `network.py` `__init__`) — where `dependents`, `truth_value`, and `justifications` live.
- `Network._propagate` (called from `retract`/`assert_node`) — the BFS/DFS that actually cascades "still IN" state.

## Topics to Explore

- [function] `reasons/network.py:Network._compute_truth` — Core TMS evaluator that decides a node's IN/OUT from `justifications`, including ANY vs ALL and outlist gating.
- [function] `reasons/network.py:Network._propagate` — Cascade logic that recomputes dependents after retract/assert; this is what produces the "still IN" set.
- [file] `reasons/__init__.py` — Full `Node` and `Justification` dataclasses (`type`, `outlist`, `content_hash`, `antecedents`), plus public helpers.
- [file] `tests/test_any_mode.py` — Concrete behavior of ANY vs ALL modes and how surviving premises are computed.
- [file] `reasons/derive.py` — How antecedent lists are proposed, filtered (`_build_beliefs_section`, `_validate`), and written into SL justifications; also outlist derivation via `GATE`.

## Beliefs

- `antecedents-is-a-list-of-node-ids` — `Justification.antecedents` is a `list[str]` of existing node IDs that form the inlist (support list) enforced by SL semantics.
- `sl-requires-all-antecedents-IN` — Under an SL justification, the node is IN iff all antecedents (inlist) are IN (per `reasons/__init__.py:11`).
- `antecedents-populate-dependents-index` — `Network._rebuild_dependents` and `add_node` add every `ant_id ∈ j.antecedents` to `dependents[ant_id]`, driving retraction propagation.
- `derived-beliefs-require-two-or-more-antecedents` — `reasons/derive.py:635-636` skips proposals with fewer than 2 antecedents.
- `outlist-gates-inverse-of-antecedents` — A justification's `outlist` is the inverse gate: the conclusion is OUT while outlist nodes are IN (`reasons/derive.py:33-34`, `reasons/__init__.py:11`).
- `premise-truth-value-defaults-to-IN` — In `Network.add_node`, nodes without justifications are forced to `truth_value = "IN"`.
- `truth-value-is-a-string-with-IN-or-OUT` — Propagated truth state is stored as strings `"IN"`/`"OUT"` on `Node.truth_value`; "still IN" is simply `node.truth_value == "IN"` after propagation.
