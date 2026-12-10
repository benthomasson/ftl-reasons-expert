---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: The `test_retracted_belief_survives_propagate` pair is the concrete bug that motivated the outlist switch; reconstructing the pre-fix bug helps internalize the invariant.

# The `test_retracted_belief_survives_propagate` Pair and the Bug It Guards

## What the test pair protects

`tests/test_import_agent.py:355` declares `test_retracted_belief_survives_propagate(db, tmp_path)`. The name encodes a specific invariant:

> **An imported agent belief that has been explicitly retracted must remain OUT after `propagate()` runs — even though its justification could otherwise be "satisfied."**

The "pair" refers to a companion test (most likely the non-retracted case, or the "assert then propagate" mirror) — together they pin down the invariant in both directions: retained beliefs stay IN after propagate, retracted beliefs stay OUT.

This is not a hypothetical edge case. It is the concrete bug that drove the antecedent → outlist switch documented in `CHANGELOG.md:33` (issue **#16**, PR **#1**).

> **Caveat on evidence:** The observations give me the signature at line 355 but *not* the body of the test, nor the implementation of `reasons/api.py:propagate` (line 773) or `Network.propagate`. The reconstruction below is inferred from the CHANGELOG entries, the `reasons/import_agent.py` docstrings, and the `test_outlist.py` semantics.

## The pre-fix design (reconstructed)

Post-fix, look at the shape of an imported belief's justification in `reasons/import_agent.py`:

```python
# import_agent.py:223
outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
# import_agent.py:232
Justification(type="SL", antecedents=[], outlist=[inactive_id], ...)
```

The post-fix design places the "agent is active" gate in the **outlist** as `agent:inactive`. Pre-fix, per `CHANGELOG.md:33` —

> "Import-agent: **moved active premise from antecedent to outlist** so per-belief retraction works independently (#16, PR #1)"

— the active premise `agent:active` was placed in **`antecedents`**. Each imported belief's justification looked conceptually like:

```python
Justification(type="SL", antecedents=["agent:active"], outlist=[...])
```

i.e. *"agent:X is IN **because** agent:active is IN."*

## The bug: monotonic support defeats retraction

The active premise is a default premise — it is IN by default (`agent:inactive` is OUT). That means the justification `SL([agent:active])` on **every imported belief is always valid** during propagation.

When a user (or the importer) tries to retract a *single* belief:

1. `network.retract("agent:X")` sets `truth_value = OUT` and records `retracted_at`.
2. `propagate()` walks each node's justifications and re-asserts any node that has a valid justification.
3. For `agent:X`, `SL([agent:active])` is still valid because `agent:active` is IN — so propagate flips `agent:X` back to IN.

**The retraction is silently undone.** This is exactly the "always-valid fallback defeating per-belief retraction" the module docstring calls out (`reasons/import_agent.py:10-11`):

> "an always-valid fallback **defeating per-belief retraction**. Instead, `agent:inactive` is placed in the outlist of each imported belief."

The `CHANGELOG.md:34` entry — *"`_retracted` flag now set even when node is already OUT"* — indicates the second half of the problem: on import, if a node was already OUT (e.g. through a cascade), the pre-fix code never recorded that it had been *deliberately* retracted, so a later propagation had nothing to consult to keep it OUT.

## The fix — two coordinated changes

The fix ships as one PR (#16), because neither half works alone:

**1. Structural: antecedent → outlist** (`CHANGELOG.md:33`, `import_agent.py:223`, `232`)

The "kill switch" moves from the *positive* antecedent list to the *negative* outlist. In Doyle-style Reason Maintenance (see `tests/test_outlist.py` header), the two have opposite logical character:

| Form | Meaning | Defeasible? |
|---|---|---|
| `SL([agent:active])` | "agent:active **forces** X IN" | **No** — positive support still holds after retraction |
| `SL([], [agent:inactive])` | "X is IN **unless** agent:inactive" | **Yes** — a default can be overridden by an explicit retraction |

That is the core of the switch: **`outlist` expresses a defeasible default, `antecedents` express a monotonic support.** Retraction of a default-supported belief is coherent; retraction of a monotonic-support belief is logically contradicted by the support and loses to propagation.

The outlist design also makes the "kill switch" clean: `import_agent.py:535` documents *"retracting active cascades everything OUT"* — asserting `agent:inactive` puts every imported belief's outlist node IN, cascading all of them OUT in one shot.

**2. Metadata: `_retracted=True` is always set** (`CHANGELOG.md:34`, `import_agent.py:311`)

```python
# reasons/import_agent.py:311
network.nodes[node_id].metadata["_retracted"] = True
```

Setting this even when the node is *already OUT* lets downstream code distinguish "the user/import explicitly retracted this" from "this is OUT right now because a cascade swept it." Combined with the outlist shape, the propagation logic can now honor the retraction.

## The invariant, stated precisely

After the fix, this must hold:

> **If `network.nodes[id].metadata["_retracted"] is True`, then `network.nodes[id].truth_value == "OUT"` across every subsequent `propagate()`, regardless of what any justification's antecedents or outlists evaluate to.**

`test_retracted_belief_survives_propagate` is the concrete encoding: import an agent, retract one belief, propagate, assert that belief is still OUT and its siblings are still IN. Reconstructing the pre-fix failure helps because it explains *why* the invariant needed a structural change, not a locally patched propagate — the antecedent-based justification *forced* IN, and no amount of `_retracted` bookkeeping fixes an incoherent support.

## Topics to Explore

- [file] `tests/test_import_agent.py` — Read the *body* of `test_retracted_belief_survives_propagate` (line 355) and its companion test to see exact fixtures, retraction target, and assertions.
- [function] `reasons/api.py:propagate` — Trace what `propagate()` does to `_retracted` nodes vs. default-IN branches; confirm whether it consults metadata or only justifications.
- [file] `reasons/__init__.py` — The `Justification` dataclass: `outlist` field at line 21 and its "must be OUT" docstring at line 12.
- [file] `reasons/import_agent.py` — Specifically lines 62, 223, 232, 277–321 (the `retract_after` loop and `_retracted=True` tagging) and line 535 docstring.
- [general] `tms-outlist-semantics` — Doyle's TMS inlists/outlists, and why "default-IN unless blocked" is defeasible while "supported by antecedent" is monotonic.

## Beliefs

- `agent-imports-use-outlist-not-antecedent-for-active-gate` — Imported agent beliefs express "agent active" as `outlist=[agent:inactive]`, not as `antecedents=[agent:active]` (`import_agent.py:223`, `232`).
- `outlist-enables-per-belief-retraction` — Moving the active premise from antecedent to outlist is what makes individual retraction of an imported belief stick across `propagate`.
- `_retracted-flag-is-set-even-when-node-already-out` — The import loop tags `_retracted=True` unconditionally, so a node already OUT for structural reasons still records an explicit retraction (`import_agent.py:311`, `CHANGELOG.md:34`).
- `antecedent-based-justification-defeats-per-belief-retraction` — A `SL([agent:active])` justification is always valid while `agent:active` is IN, so propagation re-derives the node IN after an explicit retract (the pre-fix bug).
- `justification-outlist-has-must-be-out-semantics` — `Justification.outlist` lists nodes that must be OUT for the justification to hold (`reasons/__init__.py:12`, `21`).
