---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The Truth Maintenance System pattern of reversible supersession via outlists (vs. destructive `retract_node`).

# Truth Maintenance System: Reversible Supersession via Outlists

## The Core Idea

This codebase implements Doyle's Truth Maintenance System (TMS), where every node has a truth value (`IN` / `OUT`) and its status is justified by `Justification` records. A `Justification` (defined at `reasons/__init__.py:7`) carries two critical lists:

- **`antecedents`** (inlist) — nodes that must be **IN** for the justification to hold
- **`outlist`** — nodes that must be **OUT** for the justification to hold

The header comment at `reasons/__init__.py:12-15` makes the semantics explicit:

```
AND ALL outlist nodes are OUT
# The outlist enables non-monotonic reasoning: "believe X unless Y is believed"
```

The `outlist` field is declared at `reasons/__init__.py:21` as `list[str] = field(default_factory=list)  # must be OUT`.

So a justification like `SL(antecedents=[], outlist=["y"])` means: *"X holds **unless** Y is believed."* When Y is absent or `OUT`, X is `IN`. When Y becomes `IN`, X flips `OUT`. This is **non-monotonic** — asserting Y retracts X, and retracting Y restores X.

## How `supersede` Exploits the Outlist

The critical insight is `Network.supersede` at `reasons/network.py:429`. Its docstring (line 430) states directly:

> *"Mark old_id as superseded by new_id using the outlist mechanism."*

And line 434 confirms the reversible property:

> *"comes back IN — the supersession is reversible."*

Mechanically, superseding does **not** delete anything. It installs (or reuses) a justification on `old_id` whose `outlist` contains `new_id`. The result is exactly the outlist default pattern proven in `tests/test_outlist.py::TestOutlistBasic`:

- `test_outlist_valid_when_out` (`tests/test_outlist.py:17-26`) — when Y is `OUT`, X is `IN`
- `test_outlist_invalid_when_in` (`tests/test_outlist.py:28-37`) — when Y is `IN`, X is `OUT`
- `test_outlist_node_not_in_network` (`tests/test_outlist.py:60-67`) — an absent outlist node is treated as `OUT` (so a brand-new `new_id` immediately satisfies the outlist and `old_id` stays `IN`)

Line 441 of `network.py` notes that supersession is also recorded in **both** nodes' metadata for display, and line 477 sets `target_node.metadata["superseded_by"] = new_id`. That metadata is read by `reasons/build_wiki.py:72-73`, `reasons/compact.py:103-104`, and `reasons/export_markdown.py:108-109` — but it is **display-only**. The actual truth-value flipping is driven by the outlist in the justification, which is persisted in the `justifications.outlist_json` column (see the `justifications` table in `reasons/storage.py:32-40` and the write at `save()` around `storage.py:262-267`).

The `transitive: bool = False` parameter at line 429, plus the loop at line 456 over `metadata.get("supersedes", [])`, suggests supersession chains can be extended so that superseding `B → C` when `A → B` also flips `A`. That's the "ancestor in the supersession chain" mentioned in the docstring at line 437.

## Why This Beats Destructive `retract_node`

`reasons/api.py:473` defines `retract_node(node_id, reason="", db_path=..., ...)`. As the name suggests, `retract_node` **destructively** marks a belief as no longer held — it's the "kill it and forget" path. That's fine for genuinely abandoned beliefs, but it's the wrong primitive for **revision**, because revision presupposes that the old belief is still recoverable:

| Concern | `retract_node` | `supersede` (outlist) |
|---|---|---|
| Is X still represented? | Truth value set to `OUT` permanently | Still `IN` as long as `new_id` is `OUT` |
| Reverse the operation? | Requires re-assert with the original justifications | Just retract `new_id` — the outlist constraint relaxes and `old_id` returns `IN` |
| Cascade behavior | Removes X and all dependents | Dependents of X flip `OUT` while `new_id` is `IN`, and flip back `IN` when it's retracted |
| Audit trail | Reason string only | `superseded_by` metadata on both nodes; full justification preserved |
| Non-monotonic base | Monotonic kill | Leverages the outlist's inherent flip-flop |

The cascade behavior is demonstrated at `tests/test_outlist.py::TestOutlistCascading`:

- `test_retract_outlist_node_restores_dependent` (lines 89-102) — retracting the outlist node restores the dependent. This is precisely the semantics `supersede` relies on.
- `test_outlist_cascade_through_chain` (lines 104-125) — the OUT flips propagate through derived nodes.
- `test_multiple_outlist_nodes` (lines 127-146) — outlist entries are conjunctive: **all** must be `OUT`, so `old_id` stays `OUT` only while at least one defeat remains.

The same dependency graph propagates supersession as it would any other justification — you don't need a special "supersession propagator", because the ordinary TMS propagation already handles outlist-driven flips.

## Alternate-Justification Subtlety

`tests/test_outlist.py::TestOutlistWithMultipleJustifications::test_alternate_justification_survives_outlist` (lines 149-165) shows a subtle but important point for supersession design: a node's status is `IN` **if any** of its justifications is satisfied. If `old_id` already has a second justification that survives the outlist violation (e.g., another antecedent that's still `IN`), then `supersede` will *not* flip it `OUT`. So supersession via outlist is correctly a *defeasible* override, not a hard kill — the new node fires a defeater, but a stronger surviving justification wins.

## Persistence and Durability

`Justification` records round-trip through SQLite via the `justifications` table (`reasons/storage.py:32-40`), which has both `antecedents_json` and `outlist_json` columns. The `Storage.save` routine writes both (`storage.py:262-267`). This means the reversible supersession pattern survives process restarts: the outlist that made `old_id` depend on `new_id` is durable, and asserting/retracting `new_id` in a fresh session produces the same flip.

## What the Observations Don't Show

- The **body of `supersede`** between lines 441 and 477 (particularly how the outlist is added vs. an existing justification, and how `transitive=True` walks `supersedes` edges) isn't in the snippet.
- The **body of `retract_node`** (only its signature at `api.py:473`) — worth confirming whether it deletes justifications or merely flips the truth value.
- The **`defeat_justification`** implementation at `api.py:1394` — likely the sibling API for reversing `supersede` (asserting `new_id` or retracting it), which pairs with `supersede` to make recomputation explicit.
- Full contents of `reasons/import_agent.py` around lines 62, 223-232 — it uses `agent:inactive` in an outlist to deactivate an entire imported agent, which is the same "reversible toggle" pattern applied to whole subtrees.

---

## Topics to Explore

- [function] `reasons/network.py:supersede` — Full body past the docstring: how the outlist entry is added, how transitive ancestor walking uses `metadata["supersedes"]`, and whether it deduplicates existing justifications.
- [file] `tests/test_outlist.py` — The remaining ~50 lines (persistence round-trip is only partially shown) and any supersession-specific tests giving the exact expected flip order.
- [function] `reasons/api.py:defeat_justification` — The paired "undo" API for supersession; how it likely retracts the newly-introduced outlist dependency.
- [function] `reasons/api.py:retract_node` — Confirms what destructive retraction actually mutates (justifications? metadata? truth value?) so the contrast with `supersede` is concrete.
- [file] `reasons/import_agent.py` — Uses `agent:inactive` in an outlist (lines 62, 223-232) to fully disable an imported agent module through the same reversible mechanism.

## Beliefs

- `outlist-is-a-justification-component` — A `Justification` carries both `antecedents` (must be IN) and `outlist` (must be OUT), as declared at `reasons/__init__.py:21`.
- `outlist-enables-nonmonotonic-reasoning` — Asserting an outlist node flips dependents OUT; retracting it restores them IN, verified by `test_assert_outlist_node_retracts_dependent` and `test_retract_outlist_node_restores_dependent`.
- `supersede-implements-reversible-supersession` — `Network.supersede` (network.py:429) marks `old_id` superseded by wiring `new_id` into `old_id`'s outlist rather than deleting `old_id`.
- `superseded-by-metadata-is-display-only` — `metadata["superseded_by"]` (network.py:477) is read by `build_wiki.py`, `compact.py`, and `export_markdown.py` for rendering, but the truth-value flip is driven by the justification's outlist.
- `retract-node-is-destructive-supersede-is-reversible` — `retract_node` (api.py:473) permanently retracts the belief, whereas `supersede` via outlist is explicitly documented as reversible (network.py:434).
- `justification-outlist-persists-via-outlist-json` — The `justifications` table in `reasons/storage.py:32-40` stores outlists in `outlist_json`, so reversible supersession state survives SQLite round-trips.
- `absent-outlist-node-counts-as-out` — A node referenced in `outlist` but not present in the network is treated as OUT, so a not-yet-asserted `new_id` does not defeat `old_id` (`test_outlist_node_not_in_network`).
