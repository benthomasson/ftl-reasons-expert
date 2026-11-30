---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: _sync_claims in reasons/import_agent.py

# `_sync_claims` — Analysis

## Purpose

`_sync_claims` performs an **authoritative synchronization** ("remote wins") of a normalized set of beliefs from one external agent into an in-memory RMS `Network`. It is the shared engine behind `sync_agent` (Markdown) and `sync_agent_json` (JSON). It exists to make a local network converge to a remote source of truth without losing the local-only bookkeeping (trust premise, kill switch, `_retracted` locks, metadata).

Unlike `_import_claims`, which is additive, `_sync_claims` is **idempotent and three-way-biased**: it adds missing local nodes, updates existing ones, and retracts local nodes that the remote no longer advertises — all while keeping the justifications and outlist structure consistent.

## Contract

**Preconditions (assumed, not enforced by types)**

- `network` is a mutable `Network` with `nodes`, `nogoods`, `repos`, and methods `add_node`, `retract`, `assert_node`, `recompute_all`, `_rebuild_dependents`.
- `claims` is a list of dicts produced by `_normalize_markdown` or `_normalize_json`, each containing the keys `id`, `text`, `is_out`, `source`, `source_hash`, `date`, `metadata`, `raw_justifications`. `source_url` is optional (`.get` used).
- `claim["id"]` values are **unprefixed** (relative to the agent) and are assumed unique.
- `nogoods` is a list of dicts produced by the two nogood normalizers.
- `raw_justifications[*].antecedents` / `outlist` contain only claim IDs that are in `claims` (the normalizers already filtered to in-batch IDs).
- `agent_name` is a short, colon-free namespace (it's the prefix key).

**Postconditions**

- For every claim in `claims`, `network.nodes[agent_name + ":" + id]` exists and its `text`, `source`, `source_url`, `source_hash`, `date`, `metadata` match the remote (except `_`-prefixed metadata keys, which are preserved).
- Local nodes with the agent prefix that are **not** in `claims` are either retracted (`IN → OUT`) or marked `_retracted = True`. They are **not deleted**.
- Nodes marked `_retracted` are locked OUT: `_propagate` and `recompute_all` skip them (per the inline comment), so recompute cannot resurrect them.
- Nodes the remote flipped from OUT to IN have `_retracted` cleared and are re-asserted.
- Dependents are rebuilt (`_rebuild_dependents`) so outlist-based cascades work.
- `nogoods` are appended for the agent prefix, skipping IDs that already exist.

**Invariants maintained**

- `agent:inactive` has an `SL` justification with `outlist=[agent:active]`; retracting the trust premise cascades the whole agent OUT.
- Every imported belief's justifications include `inactive_id` in their `outlist` (added by `_build_justifications`), so the kill switch reaches every belief.
- OUT-with-justifications nodes are distinct from OUT-with-no-justifications: the former are preserved for potential resurrection; the latter are simply retracted.

## Parameters

| Parameter | Type | Notes |
|---|---|---|
| `network` | `Network` | Mutated in place. The function is not pure. |
| `agent_name` | `str` | Namespace prefix (used as `f"{agent_name}:"`). Assumed colon-free and unique per agent. |
| `claims` | `list[dict]` | Normalized claim dicts from one of the two bandwidth-adapter normalizers. Order does not matter; the function topologically sorts by antecedent deps. |
| `source_path` | `str` | Source file path. Used to set `network.repos[agent_name]` and to stamp `metadata["imported_from"]`. Defaults to `""` in the public wrappers. |
| `nogoods` | `list[dict]` | Normalized nogoods (id, nodes, discovered, resolution). Valid nodes are those still present after the sync. |

**Edge cases**

- Empty `claims` → all non-infra agent nodes are removed, agent premise survives.
- A claim whose `id` collides with `"active"` or `"inactive"` would collide with `infra_ids` (they're excluded from `local_agent_ids`, so removal is safe, but the update branch would overwrite the premise node). Not guarded.
- `source_path=""` still overwrites `node.metadata["imported_from"]` for existing nodes (see Bug Watch below).
- Cyclic antecedent graphs are handled by `_topo_sort_claims` (remaining nodes are appended in arbitrary order).

## Return Value

A plain `dict` summarizing the sync. All counters are integers.

```python
{
    "agent": agent_name,
    "prefix": prefix,
    "active_node": active_id,       # "agent:active"
    "created_premise": created_premise,  # True iff agent:active was newly created
    "beliefs_added": ...,           # claims with no existing local node
    "beliefs_updated": ...,         # existing nodes whose text/state/justs changed
    "beliefs_unchanged": ...,       # existing nodes with no detected change
    "beliefs_removed": ...,         # local-only nodes newly retracted or _retracted
    "beliefs_retracted": ...,       # entries from retract_after that got retracted
    "beliefs_propagated": ...,      # len(recompute_all()) result
    "nogoods_imported": ...,        # newly appended nogoods
}
```

The counters are *directional change* indicators, not node counts. Callers should not assume `beliefs_added + beliefs_updated + beliefs_unchanged == len(claims)` — the `else` branch, metadata-only diffs, and locked nodes all break that identity in specific ways (see below).

## Algorithm (step by step)

1. **Set up namespace.** Compute `prefix = f"{agent_name}:"`. Call `_ensure_agent_nodes` to create `agent:active` (premise) and `agent:inactive` (relay with `outlist=[active]`) if missing.
2. **Record repo.** If `source_path`, set `network.repos[agent_name]` to the resolved parent directory.
3. **Compute id sets.**
   - `remote_ids` = prefixed IDs of incoming claims.
   - `infra_ids` = `{active_id, inactive_id}`.
   - `local_agent_ids` = existing nodes with `prefix`, minus infra.
4. **Topo-sort** claims by antecedent dependency so upstream beliefs are inserted before their dependents.
5. **For each claim:**
   - **Existing node branch** (node already in `network.nodes`):
     - Update `text` if different (sets `changed`).
     - Update `source`, `source_url` (via `.get`), `source_hash`, `date` — but only if the remote field is truthy **and** different.
     - Merge non-underscore remote metadata into `node.metadata`. Then unconditionally overwrite `metadata["imported_from"]`. **Note: neither metadata step sets `changed`.**
     - Then dispatch on remote state:
       - `is_out and not raw_justifications` (markdown STALE/OUT): rebuild the default premise justification, update if changed, and **queue the node in `retract_after`**.
       - `is_out` with justifications (JSON OUT): keep justifications (so the remote can later flip to IN), set `metadata["_retracted"] = True`, force `truth_value = "OUT"`, mark `changed`.
       - else (IN): rebuild justifications, clear `metadata["_retracted"]` if present, and if the node is still OUT, **queue in `assert_after`** and mark `changed`.
     - Increment `beliefs_updated` or `beliefs_unchanged` based on `changed`.
   - **New node branch**:
     - Build justifications, copy claim metadata, stamp `agent`, `original_id`, `imported_from`.
     - `network.add_node(...)`.
     - Increment `beliefs_added`.
     - If OUT-without-justifications: queue in `retract_after` (retract later, after propagation).
     - Elif OUT-with-justifications: set `_retracted = True` and `truth_value = "OUT"` **directly** (matching the existing-node path; no `retract_after`).
6. **Remove local-only nodes.** `removed_ids = local_agent_ids - remote_ids`. In sorted order:
   - If `truth_value == "IN"`: `network.retract(node_id)`, `beliefs_removed++`.
   - Elif not already `_retracted`: set `_retracted`, `beliefs_removed++`.
   - (Already OUT + `_retracted` → silently skipped; this is what makes repeated syncs idempotent.)
7. **Rebuild dependents** via `_fixup_dependents` (also called per-update by `_update_node_justifications`).
8. **Process `assert_after`.** For each queued node: clear `_retracted`, and if still `OUT`, `network.assert_node(node_id)`. Done **before** recompute so the assertion participates in the propagation.
9. **`propagated = len(network.recompute_all())`.** This is the single sweep that ingests all justifications, asserts, and removals.
10. **Process `retract_after`.** For each queued node: `network.retract(node_id)` if currently non-OUT, else just set `_retracted = True`. Done **after** recompute specifically to prevent the empty-antecedent default justification from resurrecting markdown-OUT beliefs during recompute.
11. **Import nogoods** via `_import_nogoods` — prefixed, validated against `network.nodes`, deduplicated by prefixed ID.
12. Return the summary dict.

## Side Effects

- **Mutates `network.nodes`**: adds nodes; mutates `text`, `source`, `source_url`, `source_hash`, `date`, `metadata`, `justifications`, `truth_value`.
- **Mutates `network.repos`**: sets `[agent_name]` when `source_path` is non-empty.
- **Mutates `network.nogoods`**: appends new `Nogood` objects.
- **Repeatedly calls `network._rebuild_dependents()`** — once per `_update_node_justifications`, once via `_fixup_dependents`. With N justification updates this is **N+1 rebuilds** during a single sync. This is the dominant performance cost for large syncs.
- **Calls `network.recompute_all()`** exactly once (mid-function).
- **Calls `network.retract`/`network.assert_node`/`network.add_node`** which may themselves propagate or update internal state.
- No filesystem I/O (only `Path.resolve()` on `source_path`).

## Error Handling

**No explicit `try`/`except`.** Errors propagate to the caller.

- `KeyError` if a normalized claim is missing `source`, `source_hash`, or `date` (direct `[]` access). `source_url` is fetched with `.get` so it's optional.
- `KeyError` if `network.nodes[node_id]` is accessed and the node was removed concurrently (not possible in single-threaded use).
- `network.add_node` or `network.recompute_all` may raise depending on their implementation — not swallowed.
- `claim["metadata"].items()` requires metadata to be a dict; the normalizers produce one.
- `_topo_sort_claims` protects against cycles (bounded by `len+1` passes and appends leftovers), so no infinite loop.
- Nogood import skips invalid entries silently (`len(valid_nodes) >= 2` and `nogood_id not in existing_ids`); no error is reported for skipped nogoods.

The function assumes **the caller passes normalized claims**. If unnormalized input is passed (e.g., markdown-shaped dicts without `is_out`), a `KeyError` will surface here rather than being validated up front.

## Usage Patterns

- Called only through `sync_agent` (Markdown) and `sync_agent_json` (JSON). Both wrappers normalize first, then delegate.
- Callers typically invoke it repeatedly (e.g., a `reasons sync-agent` CLI re-run) and rely on **idempotence**: a second sync of identical input should increment `beliefs_unchanged` for every claim and `beliefs_removed = 0`, with `_retracted` locks preventing resurrection of remote-OUT beliefs.
- The `_retracted` metadata flag is a **durable protocol field**, not just internal: any later `sync_agent` call will read/clear it based on the remote's IN/OUT flip. Callers must not normalize it away (the new-node branch doesn't filter `_`-prefixed claim metadata, so JSON exports containing `_retracted` would carry it in).

## Dependencies

- `reasons.import_beliefs` — `parse_beliefs`, `parse_nogoods` (used by the public wrappers, not directly here).
- `reasons.network.Network` — `nodes`, `nogoods`, `repos`, `add_node`, `retract`, `assert_node`, `recompute_all`, `_rebuild_dependents`.
- `reasons.Justification`, `reasons.Nogood` — justification & nogood types.
- Internal: `_ensure_agent_nodes`, `_topo_sort_claims`, `_build_justifications`, `_justifications_match`, `_update_node_justifications`, `_fixup_dependents`, `_import_nogoods`.
- `pathlib.Path` — used to derive the repo directory from `source_path`.

---

## Topics to Explore

- [file] `reasons/network.py` — Understand `add_node`, `retract`, `assert_node`, and `recompute_all` semantics; in particular whether `retract()` sets `_retracted` (needed to reason about repeated-sync counters) and whether `_propagate`/`recompute_all` really skip `_retracted` nodes.
- [function] `reasons/import_beliefs.py:parse_beliefs` — See the exact markdown → claim normalization that produces `is_out` and strips justifications for STALE/OUT entries (the branch that populates `retract_after` in the markdown path).
- [general] `retracted-flag-protocol` — Trace how `_retracted` is set, cleared, and honored across `_import_claims`, `_sync_claims`, `_propagate`, and `recompute_all`; it is the linchpin of "OUT with preserved justifications" behavior.
- [file] `tests/test_import_agent.py` — Existing tests will reveal which invariants the project actually asserts (idempotence, resurrection, kill-switch cascade, removal).
- [general] `justification-rebuilding-cost` — The `_update_node_justifications` path calls `_rebuild_dependents` on every changed node; profile or reason about whether this scales for large agents (hundreds/thousands of claims).

## Beliefs

- `remote-wins-sync-semantics` — `_sync_claims` treats the remote as the source of truth: local-only nodes are retracted or `_retracted`, and remote text/justifications overwrite local values.
- `sync-is-idempotent` — Re-syncing identical input leaves `beliefs_added=0`, `beliefs_removed=0`, and reports all unchanged nodes under `beliefs_unchanged`.
- `_retracted-prevents-resurrection` — Nodes marked `_retracted` are skipped by `_propagate` and `recompute_all`, so they stay OUT until the remote explicitly flips them to IN (which clears the flag).
- `assert-before-recompute-retract-after` — Assertions are applied before `recompute_all`; retractions queued from the loop are applied after, which prevents empty-antecedent default justifications from resurrecting markdown-OUT beliefs.
- `nogoods-imported-silently` — Nogoods with fewer than 2 valid nodes or a duplicate prefixed ID are skipped silently and do not appear in `nogoods_imported`.
- `sync-rebuilds-dependents-n-plus-plus-one` — `_update_node_justifications` calls `network._rebuild_dependents()` per changed node, and `_fixup_dependents` calls it once more, making the inherited cost a caller-visible concern.
