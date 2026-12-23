---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: `test_alternate_justification_survives_outlist` (L148–170) shows one justification can bypassed by another; exploring `Network` state would clarify how the engine picks a `supporting_justification` when several SLs fire.

# `test_alternate_justification_survives_outlist`: disjunctive support and the hidden `supporting_justification` switch

## What the test proves — and what it doesn't

The test (`tests/test_outlist.py`, L148–170) gives node `x` **two independent SL justifications**:

```python
net.add_node("x", "X with backup", justifications=[
    Justification(type="SL", antecedents=[], outlist=["y"]),   # "x by default, unless y"
    Justification(type="SL", antecedents=["a"]),               # "x if a"
])
```

An SL justification is valid iff every antecedent is IN **and** every outlist node is OUT (corroborated by the sibling tests: `test_multiple_outlist_nodes` requires *both* `y` and `z` OUT; `test_explain_shows_violated_outlist` shows an IN outlist node kills the justification). A node is IN iff *any* of its justifications is valid — the justifications are OR-ed.

State trace through the test:

| Step | y | a | J0 = SL(∅, [y]) | J1 = SL([a], ∅) | `x.truth_value` | `x.supporting_justification` (inferred) |
|---|---|---|---|---|---|---|
| add y, add a, retract y, add x | OUT | IN | valid (y is OUT) | valid (a is IN) | IN | `0` |
| `assert_node("y")` | IN | IN | **invalid** (y violates outlist) | valid | IN | switches to `1` |
| `retract("a")` | IN | OUT | invalid | **invalid** (a not IN) | OUT | `None` |

The middle row is the whole point: the failure of justification 0 is *bypassed* (masked) by justification 1, so `x` survives with a different reason. But note what the test **never asserts**: `supporting_justification` itself. It proves the node survives; it says nothing about which justification the engine records as the survivor. That's the state change happening off-screen.

## Where the engine picks the index

`Node.supporting_justification` is declared at `reasons/__init__.py:37` as `int | None` with the comment *"index into justifications list"* — so "how does the engine pick?" reduces to "what writes this index." The grep shows exactly three writes inside `Network` (`reasons/network.py:17`):

- **`reasons/network.py:685`** — `node.supporting_justification = None`, a reset (presumably when a node's support is renegotiated)
- **`reasons/network.py:971`** — `node.supporting_justification = i`, the actual selection: `i` is a loop variable, so this sits inside a loop over `enumerate(node.justifications)` that tests each one's validity
- **`reasons/network.py:973`** — `node.supporting_justification = None`, the "nothing valid" case — exactly where `x` lands after `net.retract("a")`

So the selection is: iterate justifications in list order, record the index of a valid one, fall back to `None`. The code shape and classic Doyle TMS semantics strongly suggest **first-valid-wins in list order** — but here I have to flag an insufficiency: the greps for `outlist` and `def ` against the engine both returned **zero matches**, so the loop body around L971 was never retrieved. Whether the loop `break`s at the first valid justification or overwrites through the last one is unverified from these observations; reading `reasons/network.py` around L960–980 settles it in one look.

## Why the choice matters beyond truth values

`supporting_justification` is not bookkeeping — it's load-bearing state consumed everywhere:

- **Explain**: `reasons/network.py:853` reads it, and the sibling explain tests show `explain` emits `outlist` (valid) or `violated_outlist` (OUT) per step. Consequence for this test: after `assert_node("y")`, `explain("x")` would report justification 1's *empty* outlist — the "unless Y" caveat silently vanishes from the explanation because justification 0 is no longer supporting, even though it's still attached to the node.
- **Merkle hashing**: `reasons/merkle.py:28–31` hashes `node.justifications[node.supporting_justification]` into the node's identity. So the middle step of this test changes `x`'s hash contribution while its truth value stays IN. Equal truth values, unequal hashes.
- **Rendering**: `reasons/derive.py:126`, `reasons/export_card.py:17`, and `reasons/build_wiki.py:220/318` all read the index to answer "why is this IN?"
- **Persistence**: `reasons/storage.py:29` stores it as a nullable INTEGER (insert at L269–277, restore at L451, migration at L172–173), and `reasons/api.py:4418–4486` round-trips it through import/export. The *choice* survives restarts.

Note also `merkle.py:28`'s guard — `if not node.justifications or node.supporting_justification is None` — which handles premises like `a` in this test: IN via `add_node`, no justifications, index `None`.

## Pinning the mechanism down

A three-line extension to the test would turn the inferred selection rule into a verified one:

```python
assert net.nodes["x"].supporting_justification == 0   # both valid → list order wins?
net.assert_node("y")
assert net.nodes["x"].supporting_justification == 1   # support switched to the backup
net.retract("a")
assert net.nodes["x"].supporting_justification is None
```

If those pass, first-valid-wins-in-list-order is confirmed, and justification list order becomes a documented, semantically meaningful property (it determines what explain says, what gets hashed, and what gets persisted).

## Topics to Explore

- [file] `reasons/network.py` — The evaluation loop near L960–975 (plus the reset at L685) is where `supporting_justification` is written; read it to confirm first-valid-wins vs. last-valid-wins and whether justification type (the `type="SL"` string hints at others, e.g., CP) affects priority.
- [function] `reasons/network.py:explain` — Reads `supporting_justification` (L853) to emit `outlist`/`violated_outlist`; run it on this test's network after each step to watch the explanation change as support switches from justification 0 to 1.
- [file] `reasons/merkle.py` — L28–31 fold the selected justification into each node's hash; this test's middle step changes `x`'s hash while its truth value stays IN.
- [file] `reasons/__init__.py` — The Node/Justification models: `supporting_justification` is declared at L37 as an index, and the `Justification` model defines the antecedents/outlist fields the evaluator checks.
- [general] `justification-order-semantics` — Whether the order of a node's justifications list is semantically meaningful (it determines which one becomes supporting), and what that implies for hash stability, explain output, and persisted state after justification edits.

## Beliefs

- `supporting-justification-maps-to-justifications-index` — `Node.supporting_justification` (`reasons/__init__.py:37`) is an integer index into that node's `justifications` list, or `None` when no justification currently supports the node (premises and OUT nodes).
- `any-valid-justification-causes-node-in` — A node is IN exactly when at least one of its justifications is valid; multiple SLs act as disjunctive backups, which is why `x` stays IN after `y` is asserted in `tests/test_outlist.py` L148–170.
- `outlist-node-in-prevents-justification-validity` — An SL justification is invalid whenever any node in its outlist is IN (the "unless" mechanism), as shown by `test_explain_shows_violated_outlist` reporting `violated_outlist: ["y"]`.
- `supporting-justification-switch-causes-merkle-hash-change` — `reasons/merkle.py:28–31` hashes `justifications[supporting_justification]` into each node's identity, so switching which justification supports a node changes its hash even when `truth_value` stays IN.
- `storage-persists-supporting-justification` — `reasons/storage.py` persists the index as a nullable INTEGER column (schema L29, insert L269–277, restore L451) with an `ALTER TABLE` migration at L172–173, so the engine's selection survives restarts.
