---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: How GATE conclusions flip IN/OUT as their `unless` nodes change; essential for understanding why `find_similar_out` rejects proposals.

# How GATE Conclusions Flip IN/OUT

## The underyling RMS truth-value model

The whole behavior rests on three rules defined in `reasons/__init__.py`:

- Line 11–12: **A node is IN iff ALL antecedents (inlist) are IN AND ALL outlist nodes are OUT.**
- Line 30: **A node is IN if ANY of its justifications is valid.**
- Line 31: **A premise has no justifications and is IN by default.**

A **GATE** proposal (`### GATE id`, parsed at `reasons/derive.py:378–429`) is exactly a justification whose `unless` list becomes the justification's `outlist`. The prompt text at `reasons/derive.py:14–16` states the semantics directly:

> "Outlist-gated conclusions: Justified by antecedents UNLESS certain nodes are IN — the conclusion is OUT while the outlist node is IN, and flips IN when it goes OUT."

So a gate holds this invariant:

```
GATE(node) is IN  ⇔  all antecedents IN  AND  all unless nodes OUT
```

## How the flip happens

1. **Initially**, the `unless` node is OUT. The gate's justification is valid, so the GATE node is **IN** (unless a second justification already supports it, per `__init__.py:30`).
2. **The `unless` node flips to IN.** Its own justification now holds, so it is IN. Because the gate's justification required that node to be OUT, the justification becomes **invalid**. Because validity is per-justification, if the gate has no other valid justification, the GATE node **flips OUT**. This is the non-monotonic retraction described at `reasons/__init__.py:15–17`:
   > "If Y comes IN, the justification becomes invalid and X may go OUT (if no other justification supports it)."
3. **The `unless` node flips back to OUT.** The justification becomes valid again and the gate flips **IN** — *provided* nothing else has invalidated the antecedents.

The `unless` field is only a surface syntax for the underlying `outlist` on a justification:
- `import_beliefs.py:112–113` parses `- Unless:` into `current["unless"]`.
- `import_beliefs.py:235–241` filters those to nodes present in the network and writes them as `outlist=unless_in_network`.
- `mcp_server.py:135` documents: "Comma-separated outlist node IDs (must be OUT for justification to hold)."

Because the flip is driven entirely by the truth-value of the referenced node, the **referenced unless node must exist and be tracked by the engine**. That requirement is what `find_similar_out` enforces.

## Why `find_similar_out` rejects proposals

`find_similar_out` is defined at `reasons/derive.py:605`:

```python
def find_similar_out(proposal_id, nodes, threshold=0.5):
```

The observed validation that rejects proposals is at `reasons/derive.py:628–630`:

```python
missing_unless = [u for u in p["unless"] if u not in nodes]
if missing or missing_unless:
    skipped.append((p, f"missing nodes: {missing + missing_unless}"))
```

Two failure signals are checked:
- `missing` — an antecedent that is not in `nodes`.
- `missing_unless` — an `unless`/outlist ID that is not in `nodes`.

If either set is non-empty, the proposal is skipped/rejected and recorded in `skipped`.

The reasoning behind rejecting *missing unless* proposals specifically:

- A gate is only meaningful if its `unless` target can be tracked. If the ID doesn't exist in the network, the RMS **cannot evaluate the justification** — there is no node to flip IN/OUT, so the gate has no way to retract or regress. A dangling `outlist` reference would either be silently treated as "never IN" (permanently satisfied, gate permanently IN) or blow up during propagation; either outcome violates the model.
- The gate semantics in `__init__.py:15–17` presume the outlist node is a real belief whose truth value can change. Rejecting the proposal keeps the network closed under its own node set.
- Conversely, `missing` antecedents are also rejected for the same reason: a justification that requires a non-existent antecedent can never be validated, so the proposal cannot be meaningfully added.

Note that the check is *conservative on both sides of the implication*: it does not allow a proposal to slip in a "just trust me, it's OUT" implicit node. This is consistent with the import path (`import_beliefs.py:235`) which also filters `unless` to nodes already present in the network.

## What this means for GATE flips in practice

Given a valid gate `(A, B) unless C`:

| Truth of A, B | Truth of C | Gate's justification | Gate state |
|---|---|---|---|
| A,B IN | C OUT | valid | **IN** |
| A,B IN | C IN  | invalid | **OUT** (unless another justification) |
| A,B OUT | C OUT | invalid | **OUT** |
| A,B OUT | C IN  | invalid | **OUT** |

`reasons/report_gated.py` exists specifically to surface this state — the set of beliefs whose outlist is currently blocking them (i.e., whose `unless` node is IN, `report_gated.py:42,161`) — and `api.list_gated` (`reasons/api.py:3798`) / `cli.py:2183` expose it. `export_markdown.py:78–96` aggregates `all_unless` for human-readable reports.

## Caveat: what the observations don't show

The `derive.py` read returned only the first 300 of 697 lines, so the **full body of `find_similar_out` (line 605) is not visible**. We can see that a proposal-rejection path exists at 628–630, but we cannot confirm whether that exact block is *inside* `find_similar_out` or in a sibling validator in the same module. We also can't see what `threshold=0.5` is used for (likely similarity scoring against an existing OUT node, to detect duplicate/conflicting gates), nor who calls `find_similar_out`. To fully explain the rejection behavior, the rest of `reasons/derive.py` (particularly lines 605–697) and its callers would be needed.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The actual truth-value propagation engine that computes IN/OUT flips when a node's value changes; this is where the `unless` flip is realized.
- [function] `reasons/pg.py:_propagate` — The Postgres-backed propagation implementation, useful for comparing semantics with the in-memory engine.
- [function] `reasons/derive.py:find_similar_out` — Full function body is not visible in the observation; needed to confirm what `threshold=0.5` matches against and where the `skipped` check lives.
- [file] `reasons/report_gated.py` — Surfaces which beliefs are currently gated (their `unless` node is IN); good for verifying the flip behavior end-to-end.
- [general] `outlist-semantics` — Trace how `unless`/`outlist` flows from proposal parsing → import → justification → propagation → reporting.

## Beliefs

- `gate-in-requires-all-unless-out` — A GATE conclusion is IN iff all antecedents are IN and all of its `unless`/outlist nodes are OUT.
- `premise-without-justifications-is-in-by-default` — A premise with no justifications is IN by default, per `reasons/__init__.py:31`.
- `unless-node-flip-causes-gate-flip` — When an `unless` node flips from OUT to IN, the gate's justification becomes invalid and the gate flips OUT if no other justification supports it.
- `find-similar-out-rejects-missing-unless` — Proposals whose `unless` IDs are not present in `nodes` are rejected with a "missing nodes" skip reason (`reasons/derive.py:628–630`).
- `unless-maps-to-justification-outlist` — The `unless` field is persisted as the justification's `outlist` (`import_beliefs.py:235–241`), so gate semantics are enforced by the SL rule in `reasons/__init__.py:11–12`.
