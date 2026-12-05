---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Function: _import_claims in reasons/import_agent.py

# `_import_claims` — Detailed Explanation

## 1. Purpose

`_import_claims` is the shared internal engine behind the two **additive** import paths in this module:

- `import_agent(...)` — imports from markdown beliefs
- `import_agent_json(...)` — imports from a JSON export

Both normalize their inputs into a common claim shape (`{id, text, is_out, source, source_url, source_hash, date, metadata, raw_justifications}`) and then hand the list to `_import_claims`. The function's job is to:

1. Ensures agent infrastructure nodes (`agent:active`, `agent:inactive`) exist.
2. Namespace and add each claim as a node (`agent_name:claim_id`), converting the claim's `raw_justifications` into fully-prefixed `Justification` objects that include `agent:inactive` in the outlist as a kill-switch.
3. Restore the source's "OUT" status for claims that the downstream network was already reported as OUT/STALE.
4. Import any associated nogoods.
5. Fix up dependency registrations and propagate truth values.
6. Report a summary statistics dict.

The parallel function `_sync_claims` handles update/removal ("remote wins") semantics; `_import_claims` is strictly **additive** — it never updates an existing node.

---

## 2. Contract

### Preconditions
- `network` is a live `Network` instance with at least: `nodes` (dict), `repos` (dict), `nogoods` (list), `add_node(...)`, `retract(id)`, `recompute_all()`, `_rebuild_dependents()`.
- `agent_name` is a stable identifier used as the prefix — it must not contain characters that collide with generated node IDs elsewhere (`:` is the delimiter assumed throughout the module).
- `claims` is a list of dicts produced by `_normalize_markdown` / `_normalize_json`. The following keys are **accessed directly** (`claim["..."]`), not via `.get`: `id`, `text`, `is_out`, `source`, `source_hash`, `date`, `metadata`, `raw_justifications`. If any are missing → `KeyError`. `source_url` uses `.get("source_url", "")` and is optional.
- Each `raw_justifications` entry must expose `type`, `antecedents`, `outlist`, `label`. `label` may be `None` (fallback string is substituted).
- `source_path` is either an empty string (skip repo registration) or a path that `Path(...).resolve()` accepts.
- `nogoods` is a list of normalized dicts; `_import_nogoods` accesses `ng["nodes"]` and `ng["id"]` directly, and `ng.get("discovered", "")` / `ng.get("resolution", "")`.

### Postconditions
- `agent:active` and `agent:inactive` exist for this agent (created if absent). `agent:inactive` has a single `SL` justification with `outlist == [agent:active]`, so retracting `active` places `inactive` IN, cascading OUT every belief whose outlist includes `inactive`.
- For every claim whose prefixed ID was not already in `network.nodes`, a node now exists with the required metadata (`agent`, `original_id`, `imported_from`, plus copied claim metadata).
- All OUT claims from the source are `truth_value == "OUT"`:
  - **with** `raw_justifications` → `metadata["_retracted"] = True` and `truth_value = "OUT"`, set **before** recompute so it cannot be resurrected by its own justifications.
  - **without** `raw_justifications` (bare premise path, typical of markdown) → queued and retracted **after** recompute so other dependents can settle first.
- `_rebuild_dependents()` has been called so newly added outlist/antecedent relationships are registered (outlist nodes often did not exist when their dependents were created).
- `network.nogoods` contains any newly added nogoods (with ≥2 valid prefixed target nodes and a non-colliding id).
- Returned dict contains the documented counters; `claims_propagated` reflects only changes made by `recompute_all()`, **not** the follow-up `retract()` calls.

### Invariants
- The function is idempotent w.r.t. claim nodes: re-running with the same claims skips all of them and reports `claims_skipped` = previous `claims_imported`.
- Existing nodes are **never** mutated by this function (unlike `_sync_claims`).
- Node IDs are fully prefixed with `agent_name + ":"`; the source's IDs never leak into the network unprefixed.

---

## 3. Parameters

| Parameter | Type | Meaning |
|---|---|---|
| `network` | `Network` | Mutable in-memory RMS network. Written to heavily (nodes, repos, nogoods, dependents, truth values). |
| `agent_name` | `str` | Namespace prefix and identity stored in each node's metadata. |
| `claims` | `list[dict]` | Normalized claims (already topo-forward ordered or not; this function sorts them). Each must be unique on `id` — duplicates become cross-`agent:inactive` clones but the first one wins via the "already exists → skip" check. |
| `source_path` | `str` | File/dir path the claims came from. Empty string disables `network.repos[agent_name]` registration and stores `""` as `imported_from`. Edge case: a directory passed in is stored as its parent's path (code does `Path(source_path).resolve().parent`), so if `source_path` is a directory, `repos` gets the parent of that directory. |
| `nogoods` | `list[dict]` | Normalized nogoods. Filters to only those whose prefixed node list has ≥2 existing nodes. |

Edge cases the code assumes but does not validate:
- Duplicate IDs in `claims` → later duplicates are skipped (first wins) but are still counted as skipped.
- Claim IDs containing `:` → downstream prefix parsing that splits on `:` may break, though `_import_claims` itself handles them.
- `agent_name` containing `:` → same concern; `_import_claims` doesn't validate.
- `agent_name` reused across two imports of *different* sources → infra nodes are reused, `repo` is overwritten.

---

## 4. Return Value

Returns a plain `dict`:

| Key | Meaning |
|---|---|
| `agent` | Echoes `agent_name`. |
| `prefix` | `f"{agent_name}:"`. |
| `active_node` | ID of `agent_name:active`. |
| `created_premise` | `True` if `agent_name:active` was created by this call. |
| `claims_imported` | Number of new claim nodes added (excludes skips). |
| `claims_skipped` | Number of claims whose prefixed node already existed. |
| `claims_retracted` | Number of queued OUT-without-justifications nodes successfully retracted **after** propagation. |
| `claims_propagated` | `len(network.recompute_all())`. Counts nodes whose truth value changed during the *single* recompute pass — **does not** include changes caused by the later `retract()` loop. |
| `nogoods_imported` | Number of nogoods appended. |

`created_premise` is intended for callers (e.g. CLI) that want to tell the user "a premise for this agent was created; retract it to disable the whole agent". Callers must not assume `claims_imported + claims_skipped == len(claims)` — the counting does match, but the code’s duplication of ordering (`_topo_sort_claims`) means some claims may have been appended to the "leftover" tail and are still counted as imported/skipped exactly once each.

---

## 5. Algorithm (step by step)

1. **Prefix**: `prefix = agent_name + ":"`.
2. **Ensure infra nodes**: `_ensure_agent_nodes` creates:
   - `agent:active` — premise node (default premise → IN).
   - `agent:inactive` — relay node with a single `SL` justification, `antecedents=[]`, `outlist=[agent:active]`. So IN when active is OUT.
   - Returns whether `active` was created (`created_premise`).
3. **Register source repo**: if `source_path` is truthy, `network.repos[agent_name] = Path(source_path).resolve().parent`.
4. **Topological sort**: `_topo_sort_claims` orders by antecedent dependency. Alias references that point to *IDs not in the claims list* are ignored during sort (`if a in claim_ids`). Cycles are handled by appending remaining claims in original order (`ordered.extend(next_remaining)` and `break`) rather than raising.
5. **Main loop over ordered claims**:
   - Compute `node_id = prefix + claim["id"]`.
   - **Skip if exists**: `if node_id in network.nodes: skipped += 1; continue` — this is why reimport is idempotent.
   - Build justifications via `_build_justifications`, which:
     - Prefixes all `antecedents` and `outlist` IDs with `prefix`.
     - **Prepends `agent:inactive` to every outlist** — this is the kill switch.
     - Uses a fallback SL justification (with `outlist=[inactive_id]` and no antecedents) if the claim has no raw justifications.
     - Uses `claim["source_url"]` — actually not used here; `source_url` is attached to the node itself.
   - Build metadata: `claim["metadata"].copy()` then merge `agent`, `original_id`, `imported_from`.
   - `network.add_node(...)` with all the belief fields. Because outlist nodes may not exist yet (e.g. `agent:inactive` was just created *before* the loop, but sibling antecedent claim nodes might be later in the order), `_fixup_dependents` is deferred to after the loop.
   - `imported += 1`.
   - **OUT handling**:
     - If `claim["is_out"] and not claim["raw_justifications"]` (bare premise — typical for markdown OUT/STALE): append `node_id` to `retract_after`. This delays retraction because retracting during the loop could cascade into not-yet-created nodes.
     - Else if `claim["is_out"]` (JSON OUT with justifications): **immediately** set `metadata["_retracted"] = True` and `truth_value = "OUT"`. Doing this *before* `recompute_all()` is essential — recompute would otherwise see a valid justification and flip the node back to IN, contradicting the source.
6. **Import nogoods**: `_import_nogoods(network, prefix, nogoods)` — prefixes node IDs, keeps only nogoods where ≥2 of the referenced IDs exist in the network, dedupes against existing nogood IDs.
7. **Fixup dependents**: `_fixup_dependents` calls `network._rebuild_dependents()` so that outlist registrations now that all nodes exist (critical because `agent:inactive` was created before its consumers, and many antecedents appear later than their dependents in topo order).
8. **Propagate**: `propagated = len(network.recompute_all())`. All nodes are re-evaluated. Nodes with `_retracted` are skipped by propagation (semantics from `_sync_claims` comments).
9. **Post-propagation retraction**: For each `node_id` in `retract_after`, `network.retract(node_id)` and `retracted += 1`. These nodes previously had default IN justifications that would have evaluated IN — `retract()` removes them cleanly after propagation settles.
10. **Return** stats.

### Why two OUT paths and why order matters
- **Bare OUT** (no justifications): the fallback SL justification would evaluate **IN** given `agent:inactive` is OUT (because `active` is an IN premise). So `retract()` must run *after* recompute — running it before would fight with recompute, and running it during would cascade unpredictably.
- **OUT with justifications** (JSON): the source justification could evaluate **IN** at recompute time, resurrecting a node the source marked OUT. So the `_retracted` flag + direct `truth_value = "OUT"` are set *before* recompute, making the node immune.

---

## 6. Side Effects

- **Writes to `network.nodes`**: creates `agent:active`, `agent:inactive`, and prefixed claim nodes.
- **Mutates metadata** on created nodes (`agent`, `original_id`, `imported_from`, and `_retracted` for justified OUT claims).
- **Writes to `network.repos`**: one key (`agent_name`) when `source_path` is truthy.
- **Appends to `network.nogoods`**.
- **Rebuilds dependents**: `network._rebuild_dependents()` — re-registers reverse dependency maps for every node.
- **Calls `network.recompute_all()`** — updates `truth_value` (and possibly `metadata` such as `_retracted`) across the *entire* network, not just the imported subgraph. This can change truth values of unrelated nodes if their justifications happen to depend on nodes that now exist.
- **Calls `network.retract()`** for each bare-OUT claim, which further mutates truth values and possibly metadata.
- **No I/O** (no files opened, no console output). `Path(...).resolve()` is local FS metadata only.

---

## 7. Error Handling

There is **no exception handling** in this function. It propagates whatever it encounters:

- `KeyError` if `claims` entries lack required keys (`source`, `source_hash`, `date`, `metadata`, `raw_justifications`, `is_out`) — `claim.get(...)` is used only for `source_url`.
- `KeyError` from `_build_justifications` if a `raw_justifications` entry lacks `antecedents`/`outlist`/`label`.
- `AttributeError` if `network` lacks expected methods/attributes.
- `OSError` from `Path(source_path).resolve()` (e.g. permission, symlink loops) — unlikely, but not caught.
- `network.add_node` may itself raise if it validates unique IDs; the function's own `if node_id in network.nodes` guard prevents duplicate claim nodes but not duplicates from `_ensure_agent_nodes` racing against a partially-populated network. In practice `_ensure_agent_nodes` also checks before adding.

The function **swallows**:
- Cycles in `_topo_sort_claims` — no error, just returns a partially sorted list (unsorted claims appended).
- Nogoods with too few valid nodes — silently dropped by `_import_nogoods`.
- Nogood ID collisions — silently dropped.

No error is *returned*; the caller gets a stats dict only, with no `errors` list. Runtime failures surface as exceptions from lower layers.

---

## 8. Usage Patterns

- **Direct callers** are the two public "add" importers, after they normalize inputs:
  ```python
  claims = _normalize_markdown(beliefs_text, only_in)
  nogoods = _normalize_nogoods_markdown(nogoods_text)
  return _import_claims(network, agent_name, claims, source_path, nogoods)
  ```
- **Typical invocation** is one-shot per agent, into a freshly loaded (or previously populated) network. The `skipped` counter makes reimports safe.
- **Caller obligations**:
  - Treat the network as dirty after this call; recompute has already run but additional `retract()` calls have mutated state again, so callers should not assume `recompute_all` was the last mutator.
  - The `claims_retracted` counter only counts **bare** OUT claims that were queued; OUT-with-justifications claims were locked inline and are *not* counted in `claims_retracted`. Don't use this counter to mean "all OUT nodes imported".
  - `claims_propagated` also excludes the retraction pass — do not compare it against `claims_imported` as if it were a total change count.
- **`only_in=True`** at the public API means OUT claims never reach this function, so the OUT-handling code paths are skipped in that mode.

---

## 9. Dependencies

- **`pathlib.Path`** (stdlib) — resolves `source_path`, then takes `.parent` for `network.repos`.
- **`. import Justification, Nogood`** — the reasons package's data types.
- **`.network.Network`** — implicit dependency on `nodes`, `repos`, `nogoods`, `add_node`, `retract`, `recompute_all`, `_rebuild_dependents`.
- **Internal helpers in the same module**:
  - `_ensure_agent_nodes` — creates premise and kill-switch nodes.
  - `_topo_sort_claims` — antecedent-ordered iteration safety.
  - `_build_justifications` — prefixing + kill-switch outlist prepending.
  - `_import_nogoods` — prefixed nogood ingestion with validity filter.
  - `_fixup_dependents` — wrappers `_rebuild_dependents`.
- **Upstream normalizers** — `_import_claims` is tightly coupled to the dict shape produced by `_normalize_markdown`/`_normalize_json`. Any change to that shape ripples here.

---

## Assumptions Not Enforced by the Type System

1. **Claim dict shape is contractual, not typed.** Only `source_url` is optional via `.get`; everything else indexes by `[key]`. The normalizers are the only thing keeping these keys present.
2. **`claim["metadata"]` must be mutable and `.copy()`-able.** If someone passes an `MappingProxyType`, mutation via `.update(...)` on the copy would still work, but only because `.copy()` returns a fresh dict for `dict`-like inputs — a non-`dict` mapping could break.
3. **`agent_name` must not include `:`** — otherwise prefixed IDs become ambiguous for `_sync_claims` (which slices by prefix) and for tooling that splits on `:`.
4. **`source_path` points at a file, not a directory** — the code takes `.parent` unconditionally, so passing a directory silently stores the parent-of-the-directory.
5. **`network.add_node` accepts `justifications=None`** — the code passes `justifications if justifications else None`, but `_build_justifications` always returns a non-empty list in practice (fallback SL). So `None` is effectively dead code — a hint the type contract allows `justifications=None` but the actual data flow never sends it.
6. **`recompute_all()` returns an iterable of changed nodes** — `len(...)` is used as a propagation count. Its meaning ("number of nodes whose truth value changed during this pass") is inferred from usage; nothing in the signature guarantees it.
7. **Setting `truth_value = "OUT"` and `_retracted = True` is honored by `recompute_all()`** — this contract with the network implementation is essential for the resurrection-prevention guard and is not expressed in types.
8. **`retract()` is valid to call on a node that was just added with default justifications and evaluated OUT/IN by recompute** — assumed idempotent and safe.
9. **`_topo_sort_claims` guarantees uniqueness of each claim's position** — it does not dedupe by `id`, so duplicate `id` entries in `claims` will both reach the loop; the second is caught by the existing-node skip, but it is counted as a *skip* not a *duplicate-error*.
10. **Ordering between `_import_nogoods` and `_fixup_dependents`/`recompute_all`** — nogoods are added before dependents are rebuilt and before recompute. If nogood validity also depends on dependency registrations (rather than just node existence), this ordering matters; the function assumes node existence is sufficient for the nogood to be meaningful.

---

## Topics to Explore

- [function] `reasons/import_agent.py:_sync_claims` — The parallel "remote wins" path with update/removal semantics; contrasting it clarifies why `_import_claims` is strictly additive.
- [function] `reasons/network.py:recompute_all` — How `_retracted` metadata and `truth_value = "OUT"` are honored during propagation (the core assumption behind the OUT-resurrection guard).
- [function] `reasons/import_agent.py:_ensure_agent_nodes` — How the `agent:active` / `agent:inactive` kill-switch wiring works and why `inactive` is put in every outlist.
- [general] `retracted-metadata-semantics` — What `metadata["_retracted"]` means vs `truth_value == "OUT"`, since both are used to keep a node OUT for different reasons.
- [file] `tests/test_import_agent.py` — Concrete expectations (counters, idempotency, OUT behavior) the function is required to satisfy.

---

## Beliefs

- `import-claims-is-a-shared-internal-helper` — Both `import_agent` and `import_agent_json` delegate to `_import_claims` after normalization.
- `import-claims-is-strictly-additive` — Existing nodes are never mutated; matching prefixed IDs are skipped and counted in `claims_skipped`.
- `import-claims-creates-agent-premise-and-kill-switch` — Every import ensures `agent:active` (premise) and `agent:inactive` (SL with `outlist=[agent:active]`) exist.
- `inactive-node-added-to-every-j-ustification-outlist` — `_build_justifications` prepends `agent:inactive` to each justification's outlist, wiring the agent kill switch into every imported belief.
- `out-with-justifications-locked-before-recompute` — OUT claims with `raw_justifications` get `_retracted=True` and `truth_value="OUT"` set before `recompute_all` so propagation cannot resurrect them.
- `bare-out-claims-retracted-after-recompute` — OUT claims without `raw_justifications` are queued and retracted after `recompute_all`; their truth-value changes are excluded from `claims_propagated`.
- `import-claims-requires-normalized-dicts` — Claim dicts must expose `id, text, is_out, source, source_hash, date, metadata, raw_justifications`; only `source_url` is accessed via `.get`, so missing keys raise `KeyError`.
