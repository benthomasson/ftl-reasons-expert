---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: import_agent_json in reasons/import_agent.py

# `import_agent_json` — `reasons/import_agent.py`

## 1. Purpose

`import_agent_json` imports another agent's belief network — supplied as a parsed JSON export — into a local RMS (reason maintenance system) `Network`, under a namespace so beliefs from multiple agents can coexist without ID collisions.

It is one of four public entry points in this module (import/sync × markdown/JSON). The JSON variant exists because JSON is the machine-to-machine format that carries the **full justification structure** (antecedents, outlists, labels), enabling essentially lossless import of non-monotonic relationships. Markdown (`import_agent`) flattens dependencies into simple `depends_on`/`unless` lists and strips justifications from OUT beliefs.

The function itself is a thin adapter — three lines:

```python
claims = _normalize_json(data, only_in)
nogoods = _normalize_nogoods_json(data)
return _import_claims(network, agent_name, claims, source_path, nogoods)
```

It normalizes the payload into a shared claim/nogood representation, then delegates to `_import_claims`, the same engine the markdown importer uses.

Structurally, every import installs a **kill switch**: a premise node `{agent}:active` ("this agent is trusted") and a relay node `{agent}:inactive` whose only justification is `SL, antecedents=[], outlist=[active]` — i.e., IN exactly when `active` is OUT. Every imported justification gets `inactive` **prepended to its outlist**, so retracting `active` invalidates every imported belief and cascades the whole set OUT. Per the module docstring, `active` is deliberately never used as an *antecedent*, so individual beliefs remain independently retractable.

## 2. Contract

**Preconditions** (none enforced by the type system):

- `network` must expose: `nodes` (id→node mapping), `add_node(**kwargs)`, `nogoods` (list), `repos` (dict), `recompute_all()`, `retract(id)`, and the **private** `_rebuild_dependents()`.
- `data` must be shaped like the network's own JSON export: `{"nodes": {id: {...}}, "nogoods": [...]}`. Both top-level keys are optional (`data.get("nodes", {})`); all node fields are optional with defaults.
- `agent_name` must be "prefix-safe": it must not contain `:` and must not be a prefix/extension of another agent's name (`"a"` vs `"a:b"` would create ambiguous ID spaces). Neither is checked.

**Postconditions:**

- For every newly imported claim: a node `{agent_name}:{original_id}` exists; **every** justification on it has `{agent_name}:inactive` in its outlist; metadata carries `agent`, `original_id`, `imported_from`.
- `{agent_name}:active` and `{agent_name}:inactive` exist (created if absent; `created_premise` in the result reports premise creation).
- Truth values are globally consistent — `recompute_all()` has been run, then explicit retractions applied.
- Nogoods were added only when they reference ≥2 existing (prefixed) nodes and their prefixed ID isn't already present.

**Invariants:**

- Import is **add-only**: existing prefixed nodes are skipped and never modified (that is `sync_agent_json`'s job).
- OUT nodes imported with their justifications get `metadata["_retracted"] = True` so propagation cannot resurrect them; only a later sync where the remote says IN clears the flag.
- Kill switch: retract `active` ⟹ `inactive` goes IN ⟹ every imported justification is invalid (an outlist member is IN) ⟹ the agent's beliefs cascade OUT.

## 3. Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `network` | `Network` | Target network. Heavily mutated. |
| `agent_name` | `str` | Namespace label; becomes the `f"{agent_name}:"` prefix. Empty string yields prefix `":"`. Re-importing the same name reuses existing infra nodes and skips present nodes. |
| `data` | `dict` | Parsed JSON export. `None` or a non-dict raises `AttributeError` (`.get` is called on it). `nodes` values must themselves be dicts. A node with `truth_value: "STALE"` is **not** treated as OUT here (unlike markdown), and is excluded by `only_in`. |
| `only_in` | `bool = False` | Filters to nodes with `truth_value == "IN"` exactly. Because antecedents are *not* filtered (see §5), `only_in=True` can produce antecedent references to excluded nodes — dangling prefixed IDs whose behavior depends on `Network`'s handling of unknown IDs. |
| `source_path` | `str = ""` | Provenance only: stored per-node in `metadata["imported_from"]`, and its *parent directory* recorded in `network.repos[agent_name]` (so the caller can locate the agent's repo). Non-strict `Path.resolve()`, so the path need not exist. |

## 4. Return Value

Always returns a stats `dict` (never `None`; errors surface as exceptions, not result fields):

```python
{
    "agent": agent_name,
    "prefix": f"{agent_name}:",
    "active_node": active_id,          # "{agent}:active"
    "created_premise": bool,           # was the trust premise newly created?
    "claims_imported": int,            # nodes added
    "claims_skipped": int,             # prefixed ID already existed
    "claims_retracted": int,           # bare-premise OUT claims retracted post-propagation
    "claims_propagated": int,          # len(network.recompute_all()) — semantics of the
                                       # collection are defined by Network
    "nogoods_imported": int,
}
```

Caller obligations: treat `claims_skipped > 0` as a partial application (nothing was updated); use `created_premise` for user messaging (e.g., "you may want to review the trust premise"); use `sync_agent_json` if you need updates rather than adds.

## 5. Algorithm

1. **Normalize claims** (`_normalize_json`): read `data["nodes"]`; optionally filter to `truth_value == "IN"`. Per node: `is_out = truth_value == "OUT"`; build `raw_justifications` with `type` defaulting to `"SL"`, **antecedents passed through unfiltered**, and **outlist filtered to IDs present in the import set**. Note this asymmetry: out-of-scope outlist entries are silently dropped, out-of-scope antecedents are kept (and later prefixed).
2. **Normalize nogoods** (`_normalize_nogoods_json`): map `data["nogoods"]` to `{id, nodes, discovered, resolution}` dicts.
3. **Delegate to `_import_claims`**:
   a. `_ensure_agent_nodes` creates `active` (bare premise) and `inactive` (SL, `outlist=[active]`) if absent.
   b. Record `network.repos[agent_name]` if `source_path` is set.
   c. `_topo_sort_claims` orders claims by antecedent dependencies (only deps *within* the import set count). **Cycles are tolerated**: if a pass makes no progress, the remainder is appended in original order and the loop stops (`max_passes = len(claims) + 1` bounds the loop).
   d. Per claim, in order: skip if `{prefix}{id}` exists (`claims_skipped`); build justifications via `_build_justifications` — antecedents prefixed, `inactive_id` **prepended to every outlist**, label defaulting to `"imported from agent: {name}"`; if a claim has no justifications at all, a fallback `SL` with `outlist=[inactive]` is created so even premises are kill-switch-gated. Merge metadata (`agent`, `original_id`, `imported_from`), `add_node`.
   e. OUT handling forks: **OUT with no justifications** → queued in `retract_after`; **OUT with justifications** → `_retracted = True` and `truth_value = "OUT"` set directly (preserves structure for future resurrection via sync).
   f. `_import_nogoods`: prefix node refs, drop refs to non-existent nodes, import only if ≥2 valid refs remain and the prefixed nogood ID is new. A nogood referencing 3 nodes with 1 missing is silently imported with 2.
   g. `_fixup_dependents` → `network._rebuild_dependents()`: outlist members (e.g., `inactive`) may be created after nodes citing them, so dependency registrations are rebuilt wholesale.
   h. `network.recompute_all()` — full propagation; its length becomes `claims_propagated`.
   i. **Then** `retract()` each `retract_after` node (bare-premise OUTs). Ordering matters: propagation sees them IN first, then explicit retraction flips them OUT with a retraction record.

## 6. Side Effects

- Mutates `network` extensively: adds infra nodes + belief nodes, appends `Nogood` objects to `network.nogoods`, writes `network.repos[agent_name]`, rebuilds the dependents index, and changes truth values — including **local nodes that cite imported beliefs**, which may flip as a consequence of propagation.
- Durable structural change: because `inactive` sits in every outlist, a *future* retraction of `active` (outside this function) will cascade.
- `Path(source_path).resolve()` touches the filesystem only to resolve symlinks; no files are written, no network I/O.

## 7. Error Handling

No `try`/`except` anywhere in this path — failures bubble up:

- `AttributeError` if `data` isn't a dict, `data["nodes"]` isn't a dict, node values aren't dicts, or justification entries aren't dicts.
- Whatever `Network.add_node` / `recompute_all` / `retract` raise (e.g., on inconsistent state) propagates uncaught.

**Silently tolerated** (worth knowing when debugging): foreign outlist entries dropped; nogoods with <2 valid refs or duplicate IDs dropped; dependency cycles absorbed by the topo sort; pre-existing prefixed nodes skipped; `STALE` truth values imported as ordinary (not-OUT) nodes.

## 8. Usage Patterns

- CLI: `reasons import-agent <name> <network.json>` — the CLI parses the file and passes the dict here (per the module docstring usage block).
- Programmatic: `import_agent_json(net, "rhel-expert", json.loads(payload), source_path=...)`.
- Re-running with the same agent name is near-idempotent for claims (everything skips) but still counts propagation.
- Choose `sync_agent_json` when the remote is authoritative and existing nodes must be updated/removed/re-asserted; choose this function for first-time or append-only imports. `only_in=True` (the `--only-in` flag) imports just the agent's currently-IN beliefs.

## 9. Dependencies

- `pathlib.Path` (stdlib) — repo path resolution.
- Package-relative: `Justification`, `Nogood` (from `reasons/__init__.py`); `Network` from `.network`; `parse_beliefs`/`parse_nogoods` from `.import_beliefs` (markdown-only, imported at module level).
- **Implicit dependency on `Network`'s private API** (`_rebuild_dependents`) — this function will break if `Network` refactors that method, and nothing in the type system warns you.

**Assumptions not enforced by the type system:** the `data` schema (nested dicts, string enums `"IN"`/`"OUT"`); prefix-safe `agent_name`; justification `type` values are valid constructors; `recompute_all` respects the `_retracted` flag; node IDs are strings.

---

## Topics to Explore

- [file] `reasons/network.py` — Defines `add_node`, `retract`, `recompute_all`, and the private `_rebuild_dependents` this importer depends on; needed to understand `_retracted` semantics, dangling-antecedent handling, and what `recompute_all` actually returns.
- [function] `reasons/import_agent.py:sync_agent_json` — The remote-wins counterpart that updates, removes, and re-asserts nodes; contrast its reconciliation logic with this function's add-only semantics.
- [function] `reasons/import_agent.py:_normalize_json` — The format adapter where the filtering asymmetry lives: outlist entries are filtered to the import set, antecedents are not, and `STALE` is not treated as OUT.
- [file] `tests/test_import_agent.py` — The behavioral contract in executable form, including kill-switch cascades and re-import idempotency.
- [general] `truth-maintenance` — Background on RMS/ATMS concepts: SL justifications, IN/OUT propagation, outlist semantics, and nogoods — the model this entire module implements.

## Beliefs

- `import-agent-json-namespaces-node-ids` — Every imported node is stored under `{agent_name}:{original_id}`, with the unprefixed ID preserved in `metadata["original_id"]`.
- `retracting-agent-active-cascades-beliefs-out` — Retracting `{agent_name}:active` makes `{agent_name}:inactive` IN, which invalidates every justification this function created (inactive is prepended to every outlist) and cascades the agent's beliefs OUT.
- `import-agent-json-skips-existing-nodes` — Nodes whose prefixed ID already exists are counted in `claims_skipped` and never modified; updating existing agent beliefs requires `sync_agent_json`.
- `retracted-flag-prevents-recompute-resurrection` — OUT nodes imported with their justifications get `metadata["_retracted"] = True` and `truth_value = "OUT"` so `recompute_all` cannot flip them back IN; only a sync where the remote reports IN clears the flag.
- `import-agent-json-filters-outlist-but-not-antecedents` — `_normalize_json` drops outlist entries referencing nodes absent from the import set but passes antecedents through unfiltered, so `only_in=True` imports can contain dangling prefixed antecedent references.
