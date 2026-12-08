---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Read de Kleer's ATMS paper alongside Doyle/McAllester JTMS to see the label/environment algebra in concrete terms.

# Reading de Kleer's ATMS alongside Doyle/McAllester JTMS — What This Codebase Actually Lets You See

## The short version

This codebase is **a JTMS-family truth-maintenance system with ATMS-flavored nogood tracking bolted on top**. There is no ATMS implementation with environment/label algebra — the greps for `ATMS|atms` and `JTMS|jtms` both return zero hits. What *is* implemented is:

- Doyle/McAllester-style `Justification` objects with a **positive antecedent list** and a **negative `outlist`**.
- Doyle-style **IN/OUT** truth values per node (non-monotonic, because of the outlist).
- de Kleer-style **nogoods** as first-class entities — but they play the role of *recorded contradictions*, not of *assignments (environments) that must be forbidden*.

So when you read de Kleer against Doyle/McAllester with this code open, you are seeing the *JTMS half* of the correspondence very concretely, and you are seeing nogoods used the way JTMS uses contradiction nodes rather than the way ATMS uses nogood environments.

## Where the concrete correspondences live

### 1. Doyle's "SL justification" is `Justification` in `reasons/__init__.py`

`reasons/__init__.py:7` defines `Justification`. The module docstring at `reasons/__init__.py:12` states the truth rule directly:

> `AND ALL outlist nodes are OUT`

That is Doyle's **SL (support list)** justification with an added **outlist**. The field declaration at `reasons/__init__.py:21` — `outlist: list[str] = field(default_factory=list)  # must be OUT` — is the exact negative premise set. In Doyle/McAllester terms this is the *unless* clause that makes the system non-monotonic; the docstring at `reasons/__init__.py:15` even calls this out: "The outlist enables non-monotonic reasoning: 'believe X unless Y is [IN]'."

This is the JTMS `inlist`/`outlist` pair, not an ATMS environment. Each justification contributes *one* support arrangement, not a set of assumption sets.

### 2. Non-monotonic default gating appears as a working example in the tests

`tests/test_any_mode.py:test_any_preserves_outlist` (around line 55 of that file) sets up `x` with `sl="a,b"` and `unless="enemy"`, `any_mode=True`, then asserts:

> `for j in node["justifications"]: assert "enemy" in j["outlist"]`

That test is a micro-laboratory for the Doyle `SL(a,b ; out={enemy})` justification. `test_any_survives_single_retraction` and `test_any_goes_out_when_all_retracted` in the same file demonstrate the propagation semantics JTMS relies on: multiple SL justifications act as logical OR (any one IN suffices), and a single SL is logical AND over antecedents.

### 3. Non-monotonic gating of an entire external agent via the outlist

`reasons/import_agent.py` uses the outlist to model *"trust this external agent's beliefs unless the agent is retracted."* Line 11 says:

> `agent:inactive is placed in the outlist of each imported belief.`

and `reasons/import_agent.py:62` constructs the sentinel:

```python
justifications=[Justification(type="SL", antecedents=[], outlist=[active_id])]
```

That is exactly the pattern Doyle/McAllester describe: a justification with empty `inlist` and a negative `outlist` — a node is present *by default* only while its "defeater" is OUT. `reasons/import_agent.py:535` names the resulting cascade: *"inactive in their outlist — retracting active cascades everything OUT."* This is direct JTMS **retraction propagation**, not ATMS label refinement.

### 4. `Nogood` is a JTMS-style contradiction node, not an ATMS nogood environment

`reasons/__init__.py:53` defines `class Nogood:` and the code uses it heavily for reporting (`reasons/compact.py:26` puts nogoods at "highest priority," `reasons/compact.py:79-91` renders them into the compact export, `reasons/export_markdown.py:115-119` dumps them into the markdown export). `reasons/contradictions.py:82` even parses a `nogood_id` back out of text.

Here is the load-bearing observation: **nowhere is a `Nogood` consulted to prune an environment.** If this were a real ATMS, a `Nogood` would be a subset of assumptions that must be excluded from every node's label. Instead, in this codebase a `Nogood` is *a reportable contradiction in the current belief set*, equivalent to a Doyle-style `CONTRADICTION` node whose presence the user inspects. `reasons/compact.py:26-30` treats them as a *diagnostic section*, not as a label-pruning rule.

That is the sharpest difference between what the paper's nogood is doing and what this code's `Nogood` is doing — and it is exactly what you want to look for when reading de Kleer: **is the nogood being used as input to label computation, or as a record?**

### 5. The `label` field exists but is *not* an ATMS label

`reasons/import_agent.py:76` contains the only real use of `Justification.label`:

```python
or a.outlist != b.outlist or a.label != b.label
```

That is an identity/equality check between two justifications, not a *set of environments*. There's no arithmetic on labels anywhere in the greps — no union, no minimization over subsumption, no assumption-set filtering. In de Kleer terms, this is a *tag*, not a **label (⊆ P(assumptions))**. ATMS labels are sets of environments; a JTMS justification doesn't have one at all, which strongly suggests the `label` field here is a display/bookkeeping slot (e.g., "how was this derived?") rather than the ATMS concept.

## The gap you should expect when reading the paper side-by-side

de Kleer's algebra is:

| ATMS concept | Environment / Label | Nogood |
|---|---|---|
| Definition | Environment = subset of assumptions; Label(node) = set of environments entailing node | Nogood = subset of assumptions that cannot all hold |
| Operation | Add environment to label on justification firing; prune label by removing supersets of nogoods | After a contradiction, derive the offending environment as a nogood |
| Consequence | Each node keeps *all* consistent assumption sets that support it — multi-context | Same as above, but the nogood is the actual driver |

This codebase has:

- Environments: **absent**. There is no assumption set being tracked per derivation.
- Labels: nominally present as `Justification.label`, but used only for equality.
- Nogoods: **present as a class and as exports**, but used as diagnostic facts, not as a filter over a label.
- Multi-context truth: **absent**. A node is a single `IN`/`OUT` (`tests/test_any_mode.py` reads `node["truth_value"]`), exactly as in JTMS.

So the concrete lesson reading the paper is: *the code shows you the JTMS skeleton on which ATMS would be built*. Every `Justification` here is the "one environment per firing" special case of an ATMS justification; every `Nogood` here is the "one assumption set" special case of an ATMS nogood. To go from this code to ATMS you would need to (a) replace the single `IN`/`OUT` truth value per node with a set of environments, (b) make justification-firing *union* environments into the label, and (c) make `Nogood` *prune* labels rather than merely be reported by `reasons/compact.py`.

## What the observations do not provide

- No file shows the truth-value propagation loop (the function that recomputes `IN`/`OUT` after retraction). `reasons_lib/derive.py` is just a re-export (`from reasons.derive import *`), so I can only see the entry point, not the fixpoint algorithm.
- No file shows what actually populates `Justification.label`, so I cannot confirm whether it is ever assigned a real set, or only leftover from an import format.
- The `import_agent.py` JSON schema at lines 90-116 mentions `label` in the normalized dict, but the surrounding code does not show it being computed from environments, reinforcing the "not an ATMS label" reading — but this should be verified by opening the importer in full.

## Topics to Explore

- [file] `reasons/__init__.py` — Read the whole module: `Justification` (line 7) and `Nogood` (line 53) are the sole carriers of the label/environment/nogood concepts; the docstring at lines 12–15 is the ground truth for the truth rule.
- [function] `reasons/import_agent.py:_normalize_justifications` — Where the `label` field flows through the import pipeline; check whether it is ever set to anything but `None`/identity, which decides the "is this an ATMS label?" question.
- [file] `reasons/contradictions.py` — The one place that *parses* nogoods back out of text (`nogood_id = match.group(1)`, line 82). Confirms whether nogoods are structural or purely descriptive in this system.
- [general] `truth-propagation-fixpoint` — Find the actual `IN`/`OUT` recomputation routine (likely `reasons/derive.py` or a sibling of `api.add_node`/`api.retract_node`); this is where a real ATMS would need to introduce environment-union and label-pruning.
- [file] `reasons/compact.py` — Lines 26–91 show how nogoods are prioritized vs. IN/OUT nodes in export; useful to see the author's own hierarchical model of what a nogood *is* in this system.

## Beliefs

- `justification-has-sl-semantics` — A node is `IN` iff at least one `Justification` has *all* antecedents `IN` and *all* `outlist` entries `OUT` (`reasons/__init__.py:12,21`).
- `outlist-enables-nonmonotonic-reasoning` — `Justification.outlist` is the Doyle/McAllester negative premise set that makes this a JTMS rather than a monotonic derivation system (`reasons/__init__.py:15`, `tests/test_any_mode.py:test_any_preserves_outlist`).
- `nogood-is-diagnostic-not-label-filter` — `Nogood` instances are reported by `reasons/compact.py` and `reasons/export_markdown.py` but are never consulted to prune a node label, unlike an ATMS nogood.
- `label-field-is-not-an-atms-label` — The only real use of `Justification.label` is an equality check at `reasons/import_agent.py:76`; it is not a set of environments.
- `import-agent-uses-sentinel-defeater` — External agent beliefs are gated by `agent:inactive` placed in each justification's `outlist` (`reasons/import_agent.py:11,62,223`), and retracting that sentinel cascades everything to `OUT` (`reasons/import_agent.py:535`).
