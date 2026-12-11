---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Line 4349 in reasons/api.py

# `reasons/api.py:4349` — `all_deps = set()` in `merge_networks`

Line 4349 lives inside **Phase 1 (topological merge of `only_theirs`) ** of `merge_networks`. On its own the line is just a set initialization, but it takes meaning from the loop it opens: it is the accumulator that collects **every antecedent and outlist ID referenced by a candidate node's justifications** so the merge loop can decide whether the node's dependencies are already present locally before adding it.

Below I describe the enclosing symbol (the Phase-1 block / `merge_networks`), using line 4349 as the entry point.

---

## Purpose

`merge_networks` reconciles a **remote `network.json` file** into a **local `reasons.db`**. It is the file-level equivalent of `git merge` for belief networks. There are three logical phases:

1. **Trivial cases** — nodes that exist only in `theirs` are imported; nodes that exist only in `ours` are left untouched.
2. **Conflict detection** — nodes that exist on both sides but differ in `text`, `truth_value`, `justifications`, or `metadata`.
3. **Conflict resolution** — the caller chooses `ours` / `theirs` / `newest` / `interactive`.

Line 4349 is the start of the **dependency-satisfaction pass** inside Phase 1. The RMS stores dependencies as directed edges (`justification.antecedents` and `justification.outlist`). If you import a node whose antecedent is not yet in `net.nodes`, the propagation algorithm will either crash or silently treat it as OUT — the topological sort avoids both.

## Contract

**Preconditions**
- `db_path` points at a valid SQLite RMS database (`Storage` must be able to load it).
- `theirs_file` exists and is a JSON export produced by `export_network` — i.e. top-level `nodes` is a `{id: node_dict}` mapping, and each node has `justifications: [{type, antecedents, outlist, label, content_hash}]`.
- `strategy` ∈ `{"ours", "theirs", "newest", "interactive"}`.
- PostgreSQL is not configured (`pg_conninfo` must be falsy; otherwise `NotImplementedError` is raised before Phase 1).
- Timestamps in `updated_at` fields are ISO-8601 strings; the `newest` strategy relies on lexical comparison.

**Postconditions (non-dry-run)**
- Every node from `only_theirs` exists in `net.nodes`, at least in the forcible fallback branch, so the caller can guarantee best-effort insertion even for cyclic or dangling dependency graphs.
- For every `use_theirs=True` conflict, `existing.text`, `existing.justifications`, `existing.truth_value`, `existing.metadata`, `existing.source*`, timestamps, and `existing.supporting_justification` are all overwritten from `conflict["theirs"]`.
- A summary dict is returned; the network is saved to disk by `_with_network.__exit__`.

**Invariants**
- `existing_ids` monotonically grows: a node added in pass *k* is visible to pass *k+1*.
- `remaining` strictly shrinks unless the loop has stalled (`len(next_remaining) == len(remaining)` triggers the fallback).
- No node's `text` or `truth_value` is touched by Phase 1; Phase 1 is purely additive (`_merge_add_node` creates new nodes).

## Parameters (the enclosing block)

- `ndata` — the remote node dict for candidate `nid`; `ndata.get("justifications", [])` yields the justification list. Missing key ⇒ treated as `[]`.
- `j` — one justification dict, with `antecedents: list[str]` (inlist) and `outlist: list[str]` (blockers).
- `theirs_nodes` — full remote node map; used to filter dependencies down to those that will actually be pulled in.
- `existing_ids` — mutable `set[str]` starting as `set(net.nodes.keys())`; the ground truth for "already local".
- `nid` — candidate node ID being considered for insertion.

Edge cases the code does not guard:
- `ndata` may be missing `justifications`, `antecedents`, or `outlist` — all handled by `.get(..., [])`.
- `ndata.get("justifications")` could be `None` (a caller error) — `.get("justifications", [])` returns `None`, then `for j in None` raises `TypeError`.
- A node whose self-reference (`nid ∈ all_deps`) is present will never satisfy `all(d in existing_ids for d in deps_in_theirs)` unless `nid` is already in `existing_ids` (it isn't, since it's the one being added) — falls through to the fallback branch.

## Return Value

`merge_networks` returns:

```python
{
  "only_ours": int,           # local-only nodes (left untouched)
  "added": int,               # theirs-only nodes imported (== len(only_theirs) when dry_run)
  "conflicts": int,           # nodes present on both sides but different
  "resolved": int,            # conflicts auto-resolved (0 for "interactive")
  "kept_ours": int,           # conflicts where local version won
  "kept_theirs": int,         # conflicts where remote version won
  "conflict_details": [ ... ] # per-conflict summary with truncated text
}
```

Caller obligations:
- If `dry_run=True`, the return dict is **advisory only** — `added` is `len(only_theirs)` (an upper bound, since dependency ordering failures could theoretically prevent some adds in a real run) and `resolved` reflects only conflicting nodes.
- If `strategy == "interactive"`, `resolved == 0` and the conflict payloads are stashed but never applied; the caller is expected to feed `conflict_details` into a UI/loop.
- Callers must handle `KeyError("Node 'X' not found")` if the graph changes between conflict detection and Phase 3 — practically impossible here because both loops share a single `_with_network` context, but the `net.nodes[nid]` at the start of Phase 3 is unguarded.

## Algorithm (Phase 1 with line 4349 as anchor)

```
remaining   = {nid: theirs_nodes[nid] for nid in only_theirs}
existing_ids = set(net.nodes.keys())
max_passes   = len(remaining) + 1

for pass in range(max_passes):
    if not remaining: break

    next_remaining = {}

    for nid, ndata in remaining.items():
        all_deps = set()                                    # ← line 4349
        for j in ndata.get("justifications", []):           # scan every justification
            all_deps.update(j.get("antecedents", []))       #   inlist
            all_deps.update(j.get("outlist", []))           #   and gated blockers
        deps_in_theirs = {d for d in all_deps if d in theirs_nodes}   # only pull-in dependencies
        if all(d in existing_ids for d in deps_in_theirs):
            _merge_add_node(net, nid, ndata)
            existing_ids.add(nid)
            added += 1
        else:
            next_remaining[nid] = ndata                    # defer to next pass

    if len(next_remaining) == len(remaining):              # no progress ⇒ cyclic/dangling
        for nid, ndata in next_remaining.items():
            _merge_add_node(net, nid, ndata)               # best-effort force add
        break

    remaining = next_remaining
```

Why `all_deps` collects **both** `antecedents` and `outlist`: an outlist entry is a *blocker node* the network must know about. If a newly imported node's justification says "hold unless X", and `X` isn't in the local network, either propagation mishandles it or the OUT semantics silently drop the blocker.

Why `deps_in_theirs` filters `all_deps`: any dependency that is **not** in the remote network must already exist locally (or the caller's export is incomplete). The merge only delays a node for dependencies that themselves need to be imported. This is safe **only under the assumption that the remote export is transitively closed over its node set** — the loop does not verify that a node's missing sibling exists in `net.nodes`, it merely ignores such misses.

Why the outer `max_passes = len(remaining) + 1`: a chain of N dependencies needs at most N passes; +1 for the case where a last node never satisfies (guaranteed exit).

The `no progress` fallback exists for two situations:
1. **Cycles** in the remote graph (A → B → A). No ordering will satisfy them; forcing insertion is the only option.
2. **Chronic misses** — the dependency is in `theirs_nodes` but never got added because it also belongs to a cycle. The forcible add at least gets the nodes into `net.nodes` so `net.add_node` doesn't fail on lookup; the resulting justifications may be broken until the next propagation, which the caller must trigger.

## Side Effects

- **Mutation of `net.nodes`** — every added node, dependency, justification, metadata write, truth value change, and timestamp rewrite goes straight into the live `net` object.
- **Disk write** — `_with_network(db_path, write=not dry_run)` calls `store.save(net)` in `__exit__` when `write=True`. If `dry_run=True`, the context opens read-only and the network cache is refreshed but the DB is untouched.
- **Pub/sub** — because `pubsub.has_subscribers(db_path)` is checked in `_with_network.__enter__`, truth-value changes trigger `pubsub.publish(events, db_path)`.
- **`existing_ids.add(nid)`** — unbounded growth across passes; this is the algorithm's only state.
- **The `remaining`/`next_remaining` dicts** are pure local state; no leakage.

## Error Handling

| Exception | When |
|---|---|
| `ValueError` | `strategy` not in `("ours","theirs","newest","interactive")` |
| `FileNotFoundError` | `theirs_path.exists()` is False |
| `NotImplementedError` | `pg_conninfo` is set |
| `json.JSONDecodeError` | `theirs_file` is malformed |
| `OSError` | `theirs_file` unreadable |
| `KeyError` | Phase 3 `net.nodes[nid]` when the conflict node has been deleted between detection and apply (impossible inside one context, possible if a callback mutates during read of `_with_network.__enter__` — not the case here) |
| `TypeError` | A node in `theirs_nodes` has `justifications: None` |
| `KeyError` | A justification dict lacks `"type"` in `_merge_add_node`, since it's accessed as `j["type"]` (not `.get`) |

Errors are **not** swallowed — they propagate out of the `_with_network` context manager, which then does **not** call `store.save()`. So a malformed remote file leaves the local DB untouched, even if some nodes were successfully added to `net.nodes` before the exception (the in-memory net is discarded).

## Usage Patterns

Typical CLI flow:

```python
# Preview
preview = merge_networks("theirs.json", strategy="newest", dry_run=True, db_path="reasons.db")
# → {"added": 42, "conflicts": 3, "resolved": 3, "kept_theirs": 1, "kept_ours": 2, ...}

# For interactive, inspect conflicts, choose per-entry, then call again with a resolved strategy
for c in preview["conflict_details"]:
    print(c["id"], c["fields"])
```

- **Batch imports** (`import_json`, `sync_status`) use `merge_networks` for the "pulled from another hive" path.
- **Idempotency:** re-running the same merge against the same DB is a no-op for Phase 1 (all of `only_theirs` already in `existing_ids`) but still re-detects and re-resolves conflicts every time — a caller that only wants a one-shot merge should check `sync_status` first.
- **Non-atomicity across phases:** Phase 1 and Phase 3 mutate `net` in the same context, so any exception between them discards both. If post-merge propagation is required (e.g. to bring OUT nodes IN), the caller must invoke `net.recompute_all()` or a follow-up `propagate()`.

## Dependencies

- **`_with_network`** — context manager providing load/save/pubsub.
- **`_merge_add_node`** — helper defined at the bottom of the file; converts the JSON node dict into a real `Node` with `Justification` objects using the `reasons.Justification` dataclass.
- **`json`**, **`Path`** — I/O.
- **`Network`**, **`Node`**, **`Justification`** — from `reasons` internals.
- **`datetime`** — not used by Phase 1 but by `_merge_add_node`'s callers for timestamps.
- **`export_network`** — must remain compatible; `merge_networks` accepts exactly the shape produced by `export_network`.

## Assumptions not enforced by the type system

1. **`updated_at` strings are lexicographically ordered.** Under `newest`, `theirs_ts > ours_ts` is a string compare. It only works if both sides were written by `add_node`/`retract`/etc. (which use `datetime.now(timezone.utc).isoformat(timespec="seconds")`). A hand-edited file with `"Jun 1, 2024"` breaks the ordering silently — the merge just keeps ours.
2. **Missing node IDs imply "will be provided elsewhere."** `deps_in_theirs` skips any dependency not in `theirs_nodes`, assuming it already exists locally. The loop never asserts this.
3. **Remote `theirs_nodes` values are dicts, not `Node` objects.** They are exported by `export_network` as dicts; the code uses `.get` throughout.
4. **Justifications are keyed dicts, not `Justification` dataclasses on the wire.** Yet `_merge_add_node` does `j["type"]` (not `.get("type", "SL")`) — a remote file must include `type`.
5. **`existing.supporting_justification` may be present**; Phase 3 restores it only if the remote explicitly carries it (`if import_si is not None`), so the default of "computed from propagation" is preserved.
6. **No concurrency.** `existing_ids` is captured once; a concurrent writer touching `reasons.db` during the merge would be lost on save.

---

## Topics to Explore

- [file] `reasons/api.py:merge_networks` — The full three-phase orchestrator around line 4349 (conflict detection, resolution application, summary construction).
- [function] `reasons/api.py:_merge_add_node` — The single-node insertion helper; shows exactly which fields survive a round-trip through JSON.
- [function] `reasons/api.py:import_json` — A sibling implementation of topological insertion that uses nearly identical logic but with different fallback semantics (see `max_passes` handling and `data.get("nodes", {})` filtering).
- [general] `rms-topological-insertion` — The recurring pattern in `import_json`, `merge_networks`, and `_merge_add_node` for inserting dependency-constrained node sets into a live network.
- [file] `reasons/network.py` — Where `net.add_node`, `net.assert_node`, and `net.retract` live; the exact post-insertion semantics that `_merge_add_node` relies on (e.g. what happens when `add_node` is called with dangling antecedents).

## Beliefs

- `phase-1-ignores-local-only-dependencies` — When a dependency is absent from both `theirs_nodes` and `existing_ids`, the topological sort does **not** defer the candidate; it filters it out of `deps_in_theirs` and proceeds, silently trusting the local network to already hold it.
- `fallback-forces-cyclic-graphs` — The `if len(next_remaining) == len(remaining)` branch force-inserts the remaining nodes to escape cycles and dangling references, accepting that the resulting `dependent` reverse index may be incomplete until the next propagation.
- `newest-strategy-requires-iso-timestamps` — `theirs_ts > ours_ts` is a raw string comparison; the strategy only works if both sides wrote `updated_at` via `datetime.now(timezone.utc).isoformat(timespec="seconds")`.
- `interactive-strategy-never-sets-resolved` — Under `strategy == "interactive"`, `resolution_decisions.append((conflict, None))` is called but `resolved` is never incremented, so the returned `resolved` count is 0 even when conflicts exist.
- `dry-run-still-pulls-every-remote-node` — `added if not dry_run else len(only_theirs)` means `dry_run` reports the maximum possible imports without attempting them, so a non-dry-run may report a smaller `added` if the fallback branch ever fails mid-insertion.
- `phase-1-does-not-touch-truth-values` — `_merge_add_node` relaxes any imported truth value to match the wire payload via `net.retract`/`net.assert_node` **after** insertion; Phase 1 itself is purely additive and never rewrites existing nodes.
