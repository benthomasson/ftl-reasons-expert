---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: The original Doyle paper on Truth Maintenance Systems; explains why `SL`/`CP` are the two canonical justification types and how `outlist` implements non-monotonicity.

# Doyle's TMS: Justifications, `SL`/`CP`, and Non-Monotonicity via `outlist`

## Background: what a TMS is (and what Doyle introduced)

A **Truth Maintenance System** (TMS), also called a **Reason Maintenance System** (RMS — this codebase uses that name at `reasons/__init__.py:1`), is not a logic engine. It is a *bookkeeping* layer that records **why** a proposition is believed so that when a premise changes, the system can automatically flip all downstream conclusions without recomputing from scratch.

Doyle's 1979 paper, *A Truth Maintenance System* (the sole citation in `reasons/__init__.py:1` and `reasons/network.py:3`), made three core contributions that the code here reproduces:

1. Every derived node carries **justifications** — records of the antecedents that support it.
2. Justifications come in two canonical forms: **`SL`** (support-list) and **`CP`** (conditional proof).
3. An `SL` justification can include an **outlist** — a set of nodes that must be *disbelieved* for the justification to hold. This is what makes the system **non-monotonic**: adding information can remove beliefs, not only add them.

---

## Why `SL` and `CP` are the two canonical types

Look at the data class docstring in `reasons/__init__.py:11-15`:

- **`SL` (Support List)**: *node is IN iff ALL antecedents (inlist) are IN AND ALL outlist nodes are OUT.*
- **`CP` (Conditional Proof)**: *node is IN iff assumptions are consistent.*

These two are the primitives because they cover the two ways a belief can be justified in a non-monotonic reasoner:

- **`SL` handles the "current world" case** — belief in light of what is *currently* asserted. Every justification that says "X because A, B, unless C" is an `SL` justification. This is the workhorse; almost every constructed justification in the codebase is `SL`:
  - default gates: `reasons/derive.py:35`
  - premise-derived nodes: `reasons/import_beliefs.py:239`
  - agent-`active` gates: `reasons/import_agent.py:62`
  - summary nodes (see below): `reasons/network.py:795`
  - "unless X" defeasible defaults: `reasons/network.py:588`

- **`CP` handles the "hypothetical world" case** — belief in the context of an assumption that may not be true in the current state. Doyle's original motivation was to record **conditional proofs**: if you derived `Q` under the hypothesis `P`, you could add a node standing for `P → Q` even though `P` itself is not believed. That justification is neither a list of all-antecendents-IN nor outlist-based; it is a different *kind* of support.

The codebase is honest about a simplification here: at `reasons/network.py:982` both types are evaluated by the same rule:

```python
if j.type in ("SL", "CP"):
    # antecedents must be IN and outlist must be OUT
```

So **`CP` in this implementation is a semantic label** — intended for "assumptions-are-consistent" reasoning (per `__init__.py:13`) — but propagation treats it identically to `SL`. The only observable difference is in the type string stored on the justification (e.g., `tests/test_add_justification.py:154` asserts `justifications[1]["type"] == "CP"`). Doyle's full CP mechanism — creating a conditional node while an assumption holds, retracting the assumption but keeping the implication — is **not** modeled here.

Doyle's paper also introduces `SUM` (summary) and `GF` (general formula) justifications for abstraction. Those appear in `tests/test_summarize.py:3` but are implemented by lowering down to `SL`: `reasons/network.py:777` literally says *"The summary is IN when ALL summarized nodes are IN (SL justification)"*, then constructs a `Justification(type="SL", ...)` at line 795. So `SUM`/`GF` are considered *derived* tricks on top of `SL`, not primitives — which is why `SL` and `CP` are called the two *canonical* types.

---

## How `outlist` implements non-monotonicity

Monotonic logic has the property *"more premises → more conclusions."* Doyle's insight was to allow justifications to be **conditional on absence of belief**, which breaks that property. The `test_outlist.py` module literally says so at `tests/test_outlist.py:3-4`:

> *Doyle's key innovation: SL justifications have both an inlist (must be IN) and an outlist (must be OUT). "Believe X unless Y is believed."*

The semantics are stated unambiguously at `reasons/network.py:979`:

```
SL: all antecedents (inlist) must be IN AND all outlist must be OUT.
```

Concretely, for a default `X unless Y` (`tests/test_outlist.py:22-32`):

- `Y` is **OUT** → the justification is **satisfied** → `X` is **IN**.
- `Y` is **IN** → the justification is **violated** → `X` is **OUT** (or falls back to another justification, if any — see `tests/test_outlist.py:161-176`).

That single flip is exactly the non-monotonicity: adding the belief `Y` removes the belief `X`. And because `Y` is registered as a *dependent source* (`tests/test_add_justification.py:169-181` asserts both antecedents and outlist nodes get registered as dependents), asserting `Y` fires propagation that walks forward and turns every downstream node OUT:

- `tests/test_outlist.py:92-103` — asserting `Y` flips `X` to OUT and reports `x` in the changed set.
- `tests/test_outlist.py:119-140` — the OUT status cascades to `Z`, which was supported by `X`.
- `tests/test_outlist.py:106-116` — retracting `Y` restores `X` back to IN. Non-monotonic retraction is *reversible*; the justification is not destroyed, just re-evaluated.

A few implementation details worth noting:

- **Missing nodes count as OUT** (`tests/test_outlist.py:69-76`): an outlist entry naming a non-existent node is treated as OUT, so "unless ghost" is trivially satisfied. This matches the "absence of belief = unbelief" reading of Doyle's outlist.
- **Multiple outlist entries are conjunctive** (`tests/test_outlist.py:147-158`): `unless Y, Z` requires both to be OUT, and asserting either one kills the justification.
- **Multiple justifications are disjunctive** (`tests/test_outlist.py:161-176`): if a node has `SL([], [Y])` and `SL([A])`, asserting `Y` only kills the first; `A` keeps the node IN. This mirrors the TMS rule "a node is IN iff *some* justification holds."

Default-with-outlist is the main location where non-monotonicity enters real workloads in this codebase: agent-specific gates in `reasons/import_agent.py:5-11` (a belief is IN unless its owning agent's `active` premise is in the outlist), derived "GATE" beliefs in `reasons/derive.py:35` (positive claim held *unless* a bug/gap premise is IN), and user-supplied `unless=` args in `reasons/api.py:300-301`.

---

## How the storage layer reflects Doyle's model

`reasons/storage.py` defines the persistent shape directly:

```
CREATE TABLE IF NOT EXISTS justifications (
    rowid INTEGER PRIMARY KEY AUTOINCREMENT,
    node_id TEXT NOT NULL REFERENCES nodes(id),
    type TEXT NOT NULL,
    antecedents_json TEXT NOT NULL DEFAULT '[]',
    outlist_json TEXT NOT NULL DEFAULT '[]',
    label TEXT DEFAULT '',
    content_hash TEXT DEFAULT ''
);
```

Three columns mirror Doyle exactly: a **type** string (`"SL"` / `"CP"` — see `reasons/__init__.py:19`), an **inlist** serialized as `antecedents_json`, and the **outlist** as `outlist_json`. Non-monotonic state survives a SQLite round-trip (`tests/test_outlist.py:194-200` exercises this). The `supported_justification` field on `nodes` (also from `storage.py`) records *which* justification currently keeps the node IN — Doyle's "current support" concept.

---

## What the observations do not contain

Two honest gaps:

1. **The paper itself is not in the repo.** The observations only cite `Doyle (1979)` as a docstring reference (`reasons/__init__.py:1`, `reasons/network.py:3`) and quote paraphrases (`__init__.py:11-15`, `network.py:979`, `tests/test_outlist.py:3-4`). The actual argument structure — why CP is a *distinct* primitive from SL — must be reconstructed from the paper, not the code, because this codebase collapses them.
2. **The full propagation algorithm** (`assert_node`, `retract`, `explain`, and how `violated_outlist` is computed and surfaced at `tests/test_outlist.py:180-192`) is referenced by tests but not shown verbatim in the observations. That is where the "cascade" details live.

## Topics to Explore

- [file] `tests/test_summarize.py` — Doyle's `SUM` / `GF` justifications; how this codebase lowers them to `SL` at `reasons/network.py:795` instead of implementing them natively.
- [function] `reasons/network.py:explain` — produces the `violated_outlist` diagnostics used in `tests/test_outlist.py:180-192`, which is the closest the code gets to a paper-faithful trace of a rejected SL justification.
- [file] `reasons/network.py` — the propagation core (`assert_node` / `retract` / `add_justification`) that turns outlist flips into cascading retractions across the graph.
- [file] `tests/test_outlist.py` — the executable specification of Doyle's outlist semantics; read it alongside `network.py:979` for the "believe unless" contract.
- [general] `doyle-1979-paper` — *A Truth Maintenance System* (Artificial Intelligence 12:3) for the CP-as-conditional-proof argument that this implementation does not model.

## Beliefs

- `justification-type-is-sl-or-cp` — `Justification.type` is documented as `"SL"` or `"CP"` and both values route to the same evaluation branch (`reasons/__init__.py:19`, `reasons/network.py:982`).
- `sl-justification-requires-inlist-in-and-outlist-out` — A node is IN under an SL/CP justification only when every antecedent is IN and every outlist node is OUT (`reasons/network.py:979-982`; `tests/test_outlist.py:38-51`).
- `outlist-implements-non-monotonicity` — Adding an IN belief that appears in a justification's outlist retracts the dependent node and cascades its dependents OUT (`tests/test_outlist.py:95-103, 119-140`).
- `absent-outlist-node-is-treated-as-out` — An outlist entry whose node does not exist in the network satisfies the "must be OUT" condition (`tests/test_outlist.py:69-76`).
- `multiple-justifications-yield-disjunctive-support` — A node with more than one justification stays IN as long as at least one justification's inlist is IN and outlist is OUT (`tests/test_outlist.py:161-176`).
- `doyle-keeps-outlist-on-disk` — Non-monotonic justification state persists across process restarts via the `outlist_json` column on the `justifications` table (`reasons/storage.py:38-46`; `tests/test_outlist.py:194-200`).
