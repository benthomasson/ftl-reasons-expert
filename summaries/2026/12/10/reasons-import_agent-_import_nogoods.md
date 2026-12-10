---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: _import_nogoods in reasons/import_agent.py

## Purpose

`_import_nogoods` imports a batch of normalized nogoods into an existing `Network`, namespacing both the nogood ID and its referenced node IDs with the agent prefix. In RMS/ATMS terms, a nogood is a constraint saying that a set of nodes must not all be IN at the same time.

It exists so imported agent beliefs can carry their conflict constraints without ID collisions with locally defined nodes/nogoods. It is an internal helper used by the shared import/sync paths after claims have already been imported or synced.

## Contract

Preconditions:
- `network` is a `Network`-like object exposing:
  - `network.nodes`: a membership-checkable mapping of node IDs to nodes.
  - `network.nogoods`: a mutable list supporting `append`.
- `prefix` is the same namespace prefix used when importing the corresponding claims, typically `f"{agent_name}:"`.
- `nogoods` is an iterable of normalized dicts. Each dict must contain:
  - `"id"`: unprefixed nogood ID.
  - `"nodes"`: iterable of unprefixed node IDs.
  Optional:
  - `"discovered"`: default `""`.
  - `"resolution"`: default `""`.
- Referenced claim nodes should already exist in `network.nodes`, otherwise they will be filtered out.

Postconditions:
- For every imported nogood, a new `Nogood` is appended to `network.nogoods` only if:
  - At least two prefixed node IDs exist in `network.nodes`.
  - The prefixed nogood ID is not already present in `network.nogoods`.
- `existing_ids` is updated within the call so duplicate IDs within the same batch are also skipped.
- Returned count equals the number of `Nogood` objects appended.

Invariants:
- Existing nogoods are never updated or removed.
- Existing nodes are never modified or created.
- All nodes stored on an appended `Nogood` are prefixed and were present in `network.nodes` at the time of the check.
- A nogood may be partially imported: if the original nogood references 3 nodes and only 2 exist after prefixing, those 2 are stored.
- The function does not check whether all original nodes exist, only that at least two valid nodes remain.

## Parameters

- `network`: The local `Network` object. The function directly accesses `network.nodes` and `network.nogoods`. It does not call higher-level network methods.
- `prefix`: String prepended to every referenced node ID and to the nogood ID. The public callers use `agent_name + ":"`, but this function does not enforce that convention or require a trailing separator.
- `nogoods`: Iterable of normalized nogood dictionaries. The function expects `ng["id"]` and `ng["nodes"]` to exist. It uses `ng.get("discovered", "")` and `ng.get("resolution", "")`, so those optional fields default to empty strings.

Edge cases:
- If `ng["nodes"]` contains duplicate IDs, `valid_nodes` can contain duplicates. Because the length check counts list entries, a nogood like `["a", "a"]` can satisfy `len(valid_nodes) >= 2` if `a` exists.
- If a node ID is already prefixed, this function will prefix it again, likely causing it to fail the membership check.
- If `prefix` is empty, IDs are not namespaced.
- If `nogoods` is empty, it returns `0`.
- If a nogood has fewer than two valid nodes after filtering, it is silently skipped.

## Return Value

Returns an integer count of newly appended nogoods.

The caller cannot tell from the return value alone whether skipped nogoods were skipped because:
- fewer than two nodes existed,
- the nogood ID already existed,
- a duplicate ID appeared earlier in the same batch,
- or malformed input raised before reaching the append.

The public import/sync paths place this value in result dictionaries as `"nogoods_imported"`.

## Algorithm

1. Initialize `count = 0`.
2. Build `existing_ids` from all current `n.id` values in `network.nogoods`.
3. Iterate over each normalized nogood `ng`.
4. Prefix every referenced node: `f"{prefix}{n}" for n in ng["nodes"]`.
5. Filter to nodes that exist in `network.nodes`.
6. Prefix the nogood ID: `f"{prefix}{ng['id']}"`.
7. If at least two valid nodes exist and the prefixed nogood ID is not already known:
   - Construct a `Nogood` with the prefixed ID, filtered node list, `discovered`, and `resolution`.
   - Append it to `network.nogoods`.
   - Add the new ID to `existing_ids`.
   - Increment `count`.
8. Return `count`.

## Side Effects

- Mutates `network.nogoods` by appending new `Nogood` instances.
- Builds and updates a local set of nogood IDs. This set is not persisted.
- Does not modify `network.nodes`.
- Does not run propagation, recompute truth values, or rebuild dependencies.
- Does not perform I/O, logging, or exception translation.
- Does not remove or update existing nogoods. This makes sync behavior additive-only for nogoods: if a remote nogood disappears, this helper will not remove it locally; if the same ID changes remotely, the local copy is skipped because the ID already exists.

## Error Handling

There is no explicit error handling. Python exceptions propagate to the caller.

Likely failures:
- `KeyError` if a nogood dict lacks `"id"` or `"nodes"`.
- `TypeError` if `nogoods` is `None`, if `ng["nodes"]` is not iterable, or if the `Nogood` constructor rejects an argument type.
- `AttributeError` if `network` lacks `.nodes` or `.nogoods`.
- `AttributeError` if an existing object in `network.nogoods` lacks `.id`.

Invalid references are intentionally silent: missing nodes are filtered out, and nogoods with fewer than two valid nodes are skipped without warning.

## Usage Patterns

`_import_nogoods` is called by `_import_claims` and `_sync_claims`.

- In `_import_claims`, it is called after claims are added, before `_fixup_dependents` and `recompute_all`. Imported nogoods can therefore participate in the initial recomputation.
- In `_sync_claims`, it is called at the very end, after `recompute_all()` has already run. Newly imported nogoods may not affect truth values until a later recomputation. The returned `beliefs_propagated` count also does not reflect the newly appended nogoods.
- Callers are responsible for ensuring the corresponding claim nodes have already been imported so the prefixed node IDs exist.
- Callers should treat this function as additive: it does not reconcile removed or changed nogoods.

## Dependencies

- `Nogood` from `reasons` / `.` is used to construct objects.
- `Network` field layout is assumed: `.nodes` and `.nogoods`.
- The normalized nogood dict shape is produced by `_normalize_nogoods_markdown` and `_normalize_nogoods_json`.
- The namespace convention is established by callers through `prefix = f"{agent_name}:"`.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — Parses and normalizes markdown beliefs and nogoods that eventually feed `_import_nogoods`.
- [function] `reasons/import_agent.py:_normalize_nogoods_json` — Shows the exact normalized dict shape and optional fields consumed by `_import_nogoods`.
- [function] `reasons/import_agent.py:_sync_claims` — Calls `_import_nogoods` after recomputation, which affects when newly synced nogoods take effect.
- [function] `reasons/__init__.py:Nogood` — Defines the nogood data model and any constructor validation that can raise.
- [general] `nogood-sync-semantics` — Explore whether additive-only nogood import is sufficient, especially for removed or changed remote nogoods.

## Beliefs

- `_import_nogoods-prefixes-node-and-nogood-ids` — Every imported nogood uses `prefix + original_id`, and its referenced nodes use the same prefix before membership filtering.
- `_import_nogoods-requires-at-least-two-valid-nodes` — A nogood is appended only when at least two prefixed node IDs exist in `network.nodes`.
- `_import_nogoods-skips-duplicate-ids` — Nogood IDs already present in `network.nogoods` or appended earlier in the same call are not appended again.
- `_import_nogoods-allows-partial-node-imports` — It stores all valid prefixed nodes but does not require the original nogood’s full node set to exist.
- `_import_nogoods-has-no-removal-or-update-path` — It only appends new `Nogood` objects and never mutates or removes existing nogoods.
