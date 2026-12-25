---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: sync_agent_json in reasons/import_agent.py

# `sync_agent_json` — `reasons/import_agent.py`

`sync_agent_json` is the JSON front-end of the agent-belief sync pipeline. It's a thin format adapter: normalize the JSON export into a common "claims" representation, normalize nogoods, then delegate to `_sync_claims`, which contains the actual **remote-wins** reconciliation logic. Understanding this function means understanding three layers: the JSON → claims normalization (`_normalize_json`), the shared sync engine (`_sync_claims`), and the namespacing/kill-switch architecture the module docstring describes.

## 1. Purpose

It synchronizes another agent's belief network — given as an already-parsed JSON export — into the local RMS `Network`, treating the remote export as authoritative. It exists as the lossless counterpart to `sync_agent` (markdown): JSON preserves full justification structure including outlists and keeps justifications on OUT nodes, so non-monotonic relationships and OUT→IN resurrection across syncs are possible.

Every imported node is namespaced as `agent_name:original_id` so multiple agents' beliefs coexist without collision, and each agent gets a two-node kill switch:

- `agent:active` — premise node ("agent's beliefs are trusted")
- `agent:inactive` — relay node justified `SL, antecedents=[], outlist=[agent:active]`, i.e. **inactive is IN exactly when active is OUT**

Every imported belief gets `agent:inactive` prepended to its outlist, so retracting `agent:active` flips `inactive` IN, which cascades every belief of that agent OUT. Per the module docstring, `active` is deliberately *not* placed in antecedents — antecedent placement would give it an always-valid fallback and defeat per-belief retraction.

## 2. Contract

**Preconditions**
- `network` is a live `Network` exposing: `nodes` (dict-like, id → node), `add_node`, `retract`, `assert_node`, `recompute_all`, `nogoods` (list), `repos` (dict), and the **private** `_rebuild_dependents()`.
- `data` is a parsed dict shaped `{"nodes": {id: {...}}, "nogoods": [...]}` — not a path, not a JSON string.
- Remote antecedent IDs are self-consistent within the export (see assumptions below).

**Postconditions**
- Every remote claim exists locally as `agent_name:id` matching remote text/metadata/justification structure and truth direction.
- Local `agent_name:*` nodes absent from the export are retracted or flagged `_retracted` — **never deleted**; they remain in `network.nodes`.
- `agent_name:active` and `agent_name:inactive` exist; `network.repos[agent_name]` holds the source file's parent directory (when `source_path` is given).
- Nogoods are imported with prefixed IDs, only those with ≥2 valid node refs and no ID collision.

**Invariants**
- `agent:inactive` is in every imported belief's outlist; `agent:active` appears in no antecedent.
- Infra nodes are excluded from removal (`infra_ids` subtracted from `local_agent_ids`).
- Metadata keys beginning with `_` are local-internal and never overwritten from remote data (`if not k.startswith("_")`).

**Assumptions not enforced by the type system**
- `data["nodes"]` is a *mapping* of string IDs to dicts; a list raises `AttributeError` (`.keys()`/`.items()`).
- `agent_name` contains no `:` and is stable across syncs; reusing a name for a different source makes remote-wins destructive against the previous agent's nodes.
- `truth_value` values are exactly `"IN"`/`"OUT"` (case-sensitive). Anything else is silently treated as IN-ward — note the asymmetry with markdown, where `"STALE"` counts as OUT.
- `_normalize_json` filters **outlist** refs against known node IDs but **not antecedents** — dangling antecedents become dangling prefixed IDs in justifications. With `only_in=True`, antecedents referencing excluded OUT nodes are stranded (their outlist counterparts are filtered, antecedents are not).
- Remote node IDs `active`/`inactive` are effectively reserved: a remote node literally named `active` collides with the premise node and the existing-node update path will overwrite it.
- `recompute_all()` returns a list of changed nodes (that's what `beliefs_propagated` counts).
- `_retracted` is a reserved metadata key honored by `_propagate()` and `recompute_all()`.

## 3. Parameters

- **`network: Network`** — the target; mutated extensively (see Side Effects).
- **`agent_name: str`** — the namespace. Becomes the `agent_name:` prefix on every node ID, the key in `network.repos`, and part of both infra node IDs.
- **`data: dict`** — the parsed export. Node fields are read defensively with `.get` defaults: `truth_value`, `text`, `source`, `source_url`, `source_hash`, `date`, `metadata`, `justifications` (`{type, antecedents, outlist, label}`). **A missing `"nodes"` key is not an error** — it's an empty remote, which retracts every local node under the prefix.
- **`only_in: bool = False`** — filters to nodes with `truth_value == "IN"`. Edge case specific to sync: excluded OUT nodes fall into the removal diff (`local_agent_ids - remote_ids`), so they get retracted/`_retracted` — `only_in` here means "everything not IN is removed," not merely "skip OUT nodes."
- **`source_path: str = ""`** — provenance only: recorded per-node as `imported_from` and, when non-empty, `network.repos[agent_name] = Path(source_path).resolve().parent`. The function never reads the file.

## 4. Return Value

Always a summary dict — errors are never signaled via the return value:

```python
{
    "agent", "prefix", "active_node", "created_premise",
    "beliefs_added", "beliefs_updated", "beliefs_removed",
    "beliefs_retracted", "beliefs_unchanged",
    "beliefs_propagated", "nogoods_imported",
}
```

- `beliefs_propagated` = `len(network.recompute_all())` — changes from the final full recompute, network-wide.
- `beliefs_removed` counts remote-absent local nodes that were IN (retracted) or OUT-without-`_retracted` (newly flagged); already-flagged ones don't count.
- `beliefs_retracted` counts the `retract_after` queue (remote OUT nodes with no justifications).
- Caller obligations: inspect counts for reporting; catch exceptions from malformed input or `Network` internals.

## 5. Algorithm

**Stage 1 — normalize (`sync_agent_json` itself):**
1. `_normalize_json(data, only_in)` → claims of the shape `{id, text, is_out, source, source_url, source_hash, date, metadata, raw_justifications}` where `raw_justifications` use *unprefixed* IDs, outlist refs are filtered to known node IDs, antecedent refs are not.
2. `_normalize_nogoods_json(data)` → `{id, nodes, discovered, resolution}` dicts.

**Stage 2 — reconcile (`_sync_claims`):**
1. `_ensure_agent_nodes` creates the `active` premise and `inactive` relay if absent.
2. Register `network.repos[agent_name]`.
3. Compute `remote_ids` and `local_agent_ids` (prefixed, minus infra) for the later removal diff.
4. `_topo_sort_claims` orders claims so antecedents are added before dependents (with a defensive cycle fallback after `len+1` passes).
5. Per claim, `node_id = f"{agent_name}:{id}"`:
   - **Existing node:** diff text/source/source_url/source_hash/date; merge non-`_` metadata; set `imported_from`. Then by truth: *OUT, no justifications* → rebuild justifications, queue `retract_after`; *OUT, with justifications* → rebuild justifications, set `_retracted`, force `truth_value = "OUT"` (justifications are kept so a future IN sync can resurrect the node); *IN* → rebuild justifications, clear `_retracted`, queue `assert_after` if currently OUT. Track `changed` → `beliefs_updated` vs `beliefs_unchanged`.
   - **New node:** `_build_justifications` (prefix IDs, prepend `inactive` to every outlist, default label; falls back to a bare `SL, antecedents=[], outlist=[inactive]` when the claim has none), then `add_node` with provenance metadata; same OUT branches.
6. Removal: for `local_agent_ids - remote_ids` (sorted): IN → `network.retract()`; OUT without `_retracted` → set the flag. Nodes are never deleted.
7. `_fixup_dependents` → `network._rebuild_dependents()` (outlist nodes may postdate their referrers).
8. `assert_after`: clear `_retracted`, `assert_node` if OUT.
9. `network.recompute_all()` — full propagation; `_retracted` nodes are skipped so they stay OUT.
10. `retract_after`: `retract()` if not already OUT, else set `_retracted`.
11. `_import_nogoods`: prefix refs, keep nogoods with ≥2 valid refs and unseen IDs.

The ordering is deliberate (inferred from the `_retracted` mechanics): asserts land *before* the recompute so newly-asserted supports participate in propagation; retracts run *after* so the recompute can't resurrect nodes whose bare justifications are still valid (they lack `_retracted` until this step).

## 6. Side Effects

- Heavy mutation of `network`: nodes added/updated, truth values forced, `_retracted` set/cleared, `Nogood` objects appended, `repos` entry written, dependents rebuilt, and a full `recompute_all()` that can flip truth values *anywhere* in the network — including local nodes that consume these beliefs.
- No file I/O, no deletion, no printing. The caller must have read and parsed the JSON file.

## 7. Error Handling

No `try/except` anywhere in this path — everything bubbles up:

- Malformed `data` (nodes as list, nogoods as non-list, nogood missing `id`, metadata not a dict) → `AttributeError`/`KeyError`/`TypeError`.
- The dangerous silent failure: a missing/empty `"nodes"` key retracts the agent's entire local belief set rather than raising.
- Semantic problems are swallowed as counts or filters: dangling outlist refs dropped, nogoods with <2 valid refs skipped, unknown `truth_value` strings treated as IN, `retract()`/`assert_node` failures depend entirely on `Network`.

## 8. Usage Patterns

- CLI: `reasons sync-agent <agent> <network.json>` — the CLI layer reads/parses the file and passes the dict; the docstring's `sync-agent aap-expert ...` example is the markdown twin.
- Repeated calls are the norm (e.g., after the remote repo changes). Re-syncing identical data is near-idempotent — mostly `beliefs_unchanged`.
- First load usually goes through `import_agent_json` (which *skips* existing nodes); `sync_agent_json` is for subsequent updates where remote-wins diffing matters.
- Obligations: parse JSON first; keep `agent_name` stable (changing it orphans the old prefix); treat `active`/`inactive` as reserved remote IDs; surface the summary dict to the user.

## 9. Dependencies

- `pathlib.Path` — resolves `source_path`'s parent for `network.repos`.
- `from . import Justification, Nogood` — value objects constructed here.
- `.network.Network` — the whole behavioral contract listed in §2, including the private `_rebuild_dependents()` (a layering smell: this module reaches into `Network` internals).
- `.import_beliefs` — `parse_beliefs`/`parse_nogoods` are imported at module level but **unused** on this code path (only the markdown variants use them).

## Topics to Explore

- [function] `reasons/import_agent.py:_sync_claims` — The remote-wins engine this function delegates to; study the assert-before-recompute / retract-after-recompute ordering and the `_retracted` locking mechanism.
- [function] `reasons/network.py:recompute_all` — Where propagation actually happens; confirms that `_retracted` nodes are skipped and what `beliefs_propagated` really counts.
- [function] `reasons/network.py:retract` — How retraction differs from the `_retracted` flag, and how it pairs with `assert_node` to implement OUT↔IN resurrection across syncs.
- [function] `reasons/import_agent.py:_normalize_json` — The exact accepted JSON schema and the antecedent-vs-outlist filtering asymmetry.
- [file] `tests/test_import_agent.py` — The behavioral contract pinned by tests: add/update/remove counts, kill-switch cascade, resurrection semantics.

## Beliefs

- `sync-agent-json-implements-remote-wins` — The JSON export is authoritative: new remote nodes are added, changed nodes are updated in place, and local `agent:*` nodes absent from the export are retracted, never deleted from `network.nodes`.
- `active-retraction-cascades-agent-beliefs-out` — Because `agent:inactive` is prepended to every imported belief's outlist, retracting `agent:active` makes `inactive` go IN and cascades every belief of that agent OUT.
- `retracted-flag-prevents-recompute-resurrection` — Nodes the remote marks OUT get `_retracted` metadata that `recompute_all()` and `_propagate()` skip, so they stay OUT until a later sync explicitly sends IN.
- `json-sync-preserves-out-node-justifications` — Unlike the markdown path (which strips justifications from OUT claims), this function keeps justifications on OUT nodes so a later IN sync can resurrect them without rebuilding structure.
- `missing-nodes-key-retracts-all-agent-beliefs` — A `data` dict without a `"nodes"` key is treated as an empty remote and retracts every existing node under the agent prefix, without raising.
