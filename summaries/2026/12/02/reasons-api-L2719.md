---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Line 2719 in reasons/api.py

# `reasons/api.py:2719` — `for j in node.justifications:`

This is the outer `for` statement of the inner dependents-rebuild loop inside `export_card`'s PostgreSQL branch (lines 2701–2725).

```python
for nid, node in net.nodes.items():
    for j in node.justifications:          # <- line 2719
        for ant_id in j.antecedents:
            if ant_id in net.nodes:
                net.nodes[ant_id].dependents.add(nid)
        for out_id in j.outlist:
            if out_id in net.nodes:
                net.nodes[out_id].dependents.add(nid)
```

## Purpose

The `dependents` set on a `Node` is a **runtime-only reverse index** (a set of node IDs that depend on this node via antecedent/outlist references). It is intentionally **not** part of the `export_network()` dict shape — exports only carry forward edges (each node's own `antecedents`/`outlist`). When `export_card` reconstructs a `Network` from a Postgres-backed export, it creates `Node` objects directly and bypasses `Network.add_node`, so the reverse edges must be stitched up manually. Line 2719 begins the pass that walks every justification of every node precisely to repopulate `dependents`.

Without this loop, downstream consumers like `_cascade_depth`, `list_gated`, and any card statistic that reports "X depends on this belief" would see empty `dependents` sets and produce wrong counts.

## Contract

- **Preconditions**
  - `net.nodes` is fully populated with `Node` instances. The outer loop at 2689–2698 must have run first — a justification can reference an antecedent that hasn't been created yet if the loop ran mid-construction.
  - Each `node.justifications[i]` has iterable `.antecedents` and `.outlist` attributes (lists of string IDs).
  - `Node.dependents` exists and is a mutable `set`.
- **Postconditions**
  - For every node `N` and justification `J` of `N`, and every `A ∈ J.antecedents ∪ J.outlist` where `A ∈ net.nodes`, `net.nodes[A].dependents` now contains `N`.
  - Idempotent: running twice yields the same sets (union of sets).
  - No mutation to `justifications` or to `node` itself.
- **Invariants**
  - The reverse index is *closed under the visible subnetwork*: only references to nodes present in `net.nodes` are honored. Dangling IDs are silently dropped (see Error Handling).

## Parameters

Line 2719 introduces two loop variables:

- `node` — a `Node` instance from the pair `(nid, node)` bound by the enclosing `net.nodes.items()` loop. Assumed to have `.justifications`.
- `j` — each `Justification` inside `node.justifications`.

No function parameters are involved at line 2719; it's a `for` statement in the function body.

## Return Value

None. It's a `for` loop; the loop contributes mutations to `dependents` and control flow passes to the body.

## Algorithm (top-level)

```
pass 1 (2689–2698):  For each (nid, ndata) in data['nodes'], create Node(nid, text)
                     manually, copy truth_value/source/metadata, reconstruct
                     Justification objects, and insert into net.nodes.
pass 2 (2699–2725, containing 2719):
                     For each (nid, node) in net.nodes:
                        For each justification j in node.justifications:
                          For each antecedent `ant_id` in j.antecedents:
                             if ant_id in net.nodes: dependents(net.nodes[ant_id]).add(nid)
                          For each outlist id `out_id` in j.outlist:
                             if out_id in net.nodes: dependents(net.nodes[out_id]).add(nid)
pass 3 (2726–2732):  Reconstruct Nogood objects.
pass 4 (2733–2736):  Copy meta.
```

Key design point: the two-pass structure is **required**, because a node's justifications can reference any other node, including one defined later in `data['nodes']`. Trying to wire reverse edges during construction would miss forward references.

## Side Effects

- Mutates `Node.dependents` sets on ancestor/outlist target nodes.
- No I/O, no database access, no exceptions thrown from the loop itself (aside from attribute/logic errors below).
- Not idempotency-breaking: since `dependents` is a `set`, adding the same `nid` twice is a no-op.

## Error Handling

- **Silently skipped**: identifiers that don't appear in `net.nodes`. This handles two cases:
  1. **Dangling references** — a persistence bug or a corrupt export where an antecedent ID doesn't resolve.
  2. **Visibility filtering** — when `visible_to` excludes a node that another visible node lists in its `antecedents`/`outlist`. The reference in the export remains (the export doesn't renumber IDs), but the target `Node` isn't present. Skipping is correct for access-control reasons — the card shouldn't imply a dependency on a node the caller can't see — but it also means downstream counts of `dependents` may under-report for filtered views.
- **Not silenced**:
  - `AttributeError` if `node` lacks `.justifications`.
  - `TypeError` if `j.antecedents` or `j.outlist` is not iterable (e.g., `None`).
  - `AttributeError` if `Node.dependents` isn't a `set` (assignment to it would fail).

The manual object construction earlier in the function (e.g., `Node(nid, ndata.get("text", ""))`) does not use `Network.add_node`, so this loop is the *only* thing maintaining the reverse index — bypassing it silently degrades many exports.

## Usage Patterns

Called only when `pg_conninfo` is set. For the SQLite path, `Network` is loaded by `Storage.load()`, which builds `dependents` correctly. The same reconstruction block also exists in `export_markdown` (around line ~2645), `import_json`, `merge_networks`, and `_merge_add_node` — it's the standard "manual reverse-index rebuild" idiom whenever nodes are constructed outside `Network.add_node`.

Caller obligations:
- Must run after all `net.nodes` are populated (guaranteed by the preceeding loop in `export_card`).
- Must not assume any evidence of the original network shape beyond what's in the export dict; unknown justifications referenced by IDs will simply not create edges.

## Dependencies

- `reasons.Node`, `reasons.Justification`, `reasons.Nogood` (imported inside the branch from `.`).
- `reasons.network.Network` — its `.nodes` dict and `Node.dependents` set semantics.
- `reasons.api.export_network` — produces the shape this consumes.
- `reasons.pg.PgApi.export_network` (via `_pg_dispatch` inside `export_network`) — the Postgres source of truth.
- Downstream: `reasons.export_card.export_card` — consumes the assembled `Network`, including the freshly built `dependents` index.

## Topics to Explore

- [function] `reasons/network.py:Network.add_node` — How the normal code path maintains `dependents` when not bypassing it; compare to this manual rebuild to see what invariants are duplicated.
- [function] `reasons/export_card.py:export_card` — What statistics on the generated card depend on the `dependents` sets, i.e., why rebuilding here matters.
- [file] `reasons/api.py` — The identical rebuild block also appears in `export_markdown`, `import_json`, `merge_networks`, and `_merge_add_node`; understanding the duplication pattern is useful for future refactors.
- [function] `reasons/pg.py:PgApi.export_network` — What a Postgres export actually yields, and whether it always produces resolvable references after visibility filtering.
- [general] `access-control-removes-edges` — Explore whether missing-node references in an export are intentional (visibility filtering) or bugs (dangling IDs), and how downstream consumers should distinguish them.

## Beliefs

- `export-card-rebuilds-dependents-index-manually` — When `pg_conninfo` is set, `export_card` reconstructs the dependents reverse index by iterating `node.justifications` rather than relying on `Network.add_node`.
- `dependents-index-is-not-serialized` — The `dependents` set is a runtime-only field on `Node` and is not included in the `export_network` dict; it must be rebuilt on every reconstruction.
- `missing-dependency-ids-are-silently-skipped` — References to IDs absent from `net.nodes` are ignored during reverse-index rebuild, hiding visibility-filtered or dangling dependencies.
- `two-pass-required-for-reverse-index` — Nodes are created first, then reverse edges are added in a separate pass, because justifications can reference nodes defined later in the export dict.
- `manual-node-construction-bypasses-add-node` — The Postgres branch of `export_card` constructs `Node`/`Justification` objects directly and bypasses `Network.add_node`, making this loop the sole maintainer of the `dependents` graph in that path.
