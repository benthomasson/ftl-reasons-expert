---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Line 1590 in reasons/api.py

# `type="SL"` in `defeat_with_scope` (`reasons/api.py:1590`)

This line is the discriminant keyword inside the `Justification(...)` constructor that backs the newly created *derived defeater* node. While the literal symbol is the string `"SL"`, its meaning only makes sense in the context of the whole construction:

```python
defeater = net.add_node(
    id=defeater_id,
    text=defeater_text,
    justifications=[
        Justification(              # ← line 1589
            type="SL",              # ← line 1590
            antecedents=scope_belief_ids,
            label=f"scope-defeat of {node_id} j{justification_index}",
        ),
    ],
    metadata=defeater_meta,
)
```

## 1. Purpose

`type="SL"` tells the `Justification` object — and the network's truth-maintenance propagation logic — that this is a **standard support-list justification**: a conjunctive in-list of antecedents that (optionally) has an out-list.

In plain terms, it declares: *"this defeater is IN only if **every** scope belief is IN."* That conjunctive semantics is the whole point of `defeat_with_scope`: it makes the defeater **reversible**. If any single scope belief is later challenged to OUT, the defeater's SL justification no longer holds, the defeater goes OUT, its removal from the original justification's `outlist` (line 1598) allows the original belief to be restored. A direct, outlist-only defeater (`defeat_justification`) would be irreversible — this is the reason `defeat_with_scope` exists at all.

## 2. Contract

**Preconditions**
- `scope_belief_ids` has already been populated (line 1571) from a non-empty `scope_findings`; the function raises `ValueError` earlier (line ~1531) if the list is empty, so at line 1589 it is guaranteed to be a list of one or more node IDs.
- `node_id`, `justification_index`, and `defeater_id` are all defined earlier in scope.
- The `Justification` class accepts `type`, `antecedents`, and `label`; `outlist` and `content_hash` must have defaults in the constructor (they are used with defaults across the file — see `add_node` where `outlist` is sometimes passed, and elsewhere where it is omitted).
- `"SL"` must be one of the type values recognised by `Network`'s recompute logic. There is no local validation — the string is passed straight through.

**Postconditions**
- A `Justification` instance exists with `type == "SL"`, `antecedents == scope_belief_ids`, `label == f"scope-defeat of {node_id} j{justification_index}"`, and `outlist` defaulting to `[]` (empty).
- `net.add_node` attaches it to the new defeater node, registers the reciprocal `dependents` edges from each scope belief to the defeater, and the defeater's truth value is recomputed.

**Invariants**
- At construction time, every element of `scope_belief_ids` is a fresh premise (added a few lines earlier with no justifications), so they are all IN and the defeater becomes IN.
- The defeater is *not* given an out-list here, so nothing can suppress the defeater's justification other than the antecedents.

## 3. Parameters (of the `Justification(...)` call)

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `type` | `str` | Discriminant that picks the justification's semantics. In this file it is always `"SL"` or `"CP"`. | No case-normalisation, no validation at this call site. Hardcoded to `"SL"`. |
| `antecedents` | `list[str]` | Node IDs that must all be IN for this justification to hold (conjunctive in-list). | Empty list is legal in general (see `add_node`), but never empty here because of the earlier `ValueError`. |
| `label` | `str` | Human-readable provenance tag, surfaced verbatim in `show_node`, `export_network`, and `export_markdown`. | Formatted with the *original* `node_id` and `justification_index`, not with `defeater_id` — useful for debugging which weakness the defeater is attacking. |

`outlist` is **not** passed. It must default to empty; otherwise the defeater's justification would depend on something outside the scope beliefs, breaking the "any scope belief can flip it OUT" mechanism.

## 4. Return Value

The `Justification(...)` expression returns a `Justification` instance. That instance is placed into the `justifications=[...]` list of `net.add_node`, which returns the freshly-created `defeater` node (line 1585). No caller receives the `Justification` directly — it is captured inside the defeater node.

Callers of `defeat_with_scope` don't see the `Justification`; they see the returned dict (lines 1610-1618) containing `defeater_id`, `scope_belief_ids`, `changed`, etc.

## 5. Algorithm (within `defeat_with_scope`)

1. Validate `node_id` and `justification_index`; resolve `justification` (lines 1515–1531).
2. If no `defeater_id` is supplied, default to `f"{defeater_type}-{node_id}-j{justification_index}"` (same naming scheme as `defeat_justification`).
3. If `scope_findings` is empty, raise `ValueError`.
4. Snapshot truth values (`before`).
5. For each `scope_finding`, create a scope-belief premise with a unique auto-suffixed ID and metadata (`scope_of`, `for_defeater`). Collect IDs into `scope_belief_ids`.
6. Build `defeater_text` and `defeater_meta`.
7. **Construct the defeater with a single SL justification whose antecedents are all the scope beliefs** (lines 1585–1596). Because scope beliefs are premises, this justification evaluates IN; the defeater becomes IN.
8. Append `defeater_id` to `justification.outlist` (line 1598). Now the original belief's supporting justification is defeated as soon as an IN node sits in its out-list, and `recompute_all()` ripples the change.
9. Manually register `defeater.dependents.add(node_id)` (reverse edge) and bump `node.updated_at`.
10. Call `net.recompute_all()` and diff against `before` to compute `actually_changed`.

## 6. Side Effects

- **Immediate**: The `Justification` object itself is inert; effects happen when `net.add_node` processes it:
  - Registers reverse `dependents` edges from every scope belief to the defeater.
  - Triggers truth-value recomputation for the defeater and downstream nodes.
- **Database**: Mutations inside `_with_network(..., write=True)` are committed on context exit; `recompute_all()` inside the block recomputes and logs, and the `__exit__` persists the new network and publishes change events (see `_with_network.__exit__`).
- **Metadata**: `defeater_meta` on the defeater carries `defeater_type`, `defeats_node`, `defeats_justification`, optional `defeat_reason_type` — no `type` field is stored in metadata, so the `"SL"` string lives only in the `Justification` object and in its serialization.

## 7. Error Handling

- The `Justification(...)` constructor is not wrapped in a `try` here. If the constructor validates `type` (e.g. rejects unknown values) it will raise directly. Since `"SL"` is used dozens of times across this file, it is de facto valid.
- No deduplication of `scope_belief_ids` on antecedents — if `scope_findings` contains duplicate antecedents, the SL justification will list duplicates. Recompute logic must tolerate that.
- No uniqueness check on `defeater_id` if the caller supplies one (contrast the scope-belief loop, which has an explicit `while scope_id in net.nodes`). Re-running `defeat_with_scope` with the same `(node_id, justification_index)` and no custom `defeater_id` will collide with the previous defeater node.

## 8. Usage Patterns

Typically called by higher-level repair/review flows when a *specific weakness* (e.g. "antecedent A establishes X but not Y") needs to be captured as a first-class belief so it can be independently challenged/defended. Because the defeater is derived from scope beliefs (which are premises), an external review can retract the scope belief and instantly restore the original belief — no metadata scrubbing, no separate restore code path.

**Caller obligations**
- Provide non-empty `scope_findings`, each with an `antecedent` key (KeyError otherwise).
- Provide `defeater_id` if you need idempotency or coexistence with a direct defeater for the same `(node_id, justification_index)`.
- Do not assume the returned `changed` list includes the original node — only nodes whose truth value *actually* changed between `before` and after `recompute_all`.

## 9. Dependencies

- `Justification` — imported at `from . import Justification`, re-exported from `reasons/__init__.py`; classic ATMS-style justification with `type`, `antecedents`, `outlist`, `label`, `content_hash`.
- `Network.add_node` — attaches justifications, wires `dependents` reverse edges, computes truth values.
- `Network.recompute_all` — global truth-value propagation; uses `type` and `outlist` to decide satisfaction.
- `_with_network` — write-transaction wrapper that persists and publishes events.

## Assumptions Not Enforced by Types

- `type` accepts the exact string `"SL"`; the codebase never lowercases or normalises. A typo like `"sl"` would need to be rejected by `Justification`'s constructor (unseen here) or would silently produce an unrecognised-justification node.
- `outlist` has a constructor default. The whole "no outlist ⇒ depends only on antecedents" property depends on it.
- The `Justification` instance is not validated against `scope_belief_ids` existing in the network — that check happens implicitly when `recompute_all` tries to resolve the antecedents. Scope beliefs were added in this same context, so the invariant holds, but a standalone `Justification(...)` with dangling antecedents would silently produce an "unsatisfiable" or erroring node depending on `recompute_all`'s tolerance.
- `defeater_id` uniqueness: nothing at this call site prevents a collision with an existing defeater. The default-naming collision with `defeat_justification` (same `f"{defeater_type}-{node_id}-j{index}"`) is a caller-level concern.
- The defeater's `type="SL"` is intentional — this specific call path never needs `CP`. Mixing `CP` in would change provenance semantics but probably not propagation; the type is cosmetic-but-preserved-forever in exports.

## Topics to Explore

- [file] `reasons/network.py` — Where `Network.add_node` and `recompute_all` live; the actual propagation logic that consumes `type` and `outlist`.
- [function] `reasons/network.py:recompute_all` — Explains exactly how an SL justification is evaluated IN/OUT and how the defeater-in-outlist cascade reaches the defeated node.
- [file] `reasons/__init__.py` — Definition of `Justification` (defaults for `outlist`, `content_hash`, and any `type` validation).
- [function] `reasons/api.py:defeat_justification` — The non-scoped sibling; contrast its irreversible premise defeater against this derived, reversible one.
- [general] `tms-justification-types` — The SL/CP distinction in the wider Truth Maintenance System literature; helps interpret why `"SL"` is hardcoded here rather than `"CP"`.

## Beliefs

- `sl-justification-is-conjunctive` — An `SL` justification with multiple `antecedents` holds only when every antecedent is IN; the defeater therefore requires all scope beliefs simultaneously.
- `defeater-depends-on-scope-beliefs` — The defeater node's truth value is a strict function of the scope beliefs, so challenging any single scope belief flips the defeater OUT and restores the original belief.
- `scope-beliefs-are-premises` — Scope beliefs are created by `net.add_node(...)` with no `justifications=`, making them premises that default to IN; this is what guarantees the defeater starts IN.
- `defeater-id-collides-with-direct-defeater` — With the default ID scheme `f"{defeater_type}-{node_id}-j{index}"`, a scoped defeater and a direct defeater for the same `(node_id, justification_index)` cannot coexist without an explicit caller-supplied `defeater_id`.
- `justification-type-is-not-validated-locally` — The `"SL"` literal is passed to `Justification` without any local check; validation, if it exists, lives in the `Justification` constructor or in `recompute_all`'s dispatch.
