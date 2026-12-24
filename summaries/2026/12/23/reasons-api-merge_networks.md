---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: merge_networks in reasons/api.py

# `merge_networks` — `reasons/api.py`

A git-merge-like function that folds a foreign `network.json` export into the local SQLite belief network, using node ID as the merge key and a pluggable conflict-resolution policy.

## 1. Purpose

This function implements the "pull" half of belief-network synchronization. Someone else runs `export_network` (or publishes via `publish_hf`), hands you the resulting `network.json`, and you merge it into your `reasons.db`. It exists because wholesale import (`import_json`) is all-or-nothing, and `sync_status` only *reports* differences — `merge_networks` is the mutating middle ground: it auto-applies the trivial cases and gives you a policy knob for the contested ones.

Conceptually it's a three-phase merge:
1. **Trivial**: nodes unique to one side — local ones are kept untouched, remote ones are added.
2. **Detection**: nodes present on both sides that differ.
3. **Resolution**: each conflict is decided per `strategy`.

## 2. Contract

**Preconditions**
- `theirs_file` exists and parses as JSON in the `export_network` shape (top-level `"nodes"` dict; node dicts with `text`, `truth_value`, `justifications` list of `{type, antecedents, outlist, label, content_hash}`, `metadata`, `updated_at`, etc.). *This schema is assumed, never validated* — a missing `"nodes"` key silently becomes an empty remote network.
- `db_path` points to an initialized RMS database.
- No PostgreSQL backend — `pg_conninfo` truthy is explicitly unsupported.

**Postconditions**
- (not `dry_run`) The DB contains: all local-only nodes unchanged, all remote-only nodes added (with the remote's recorded truth values and timestamps), and each conflict either left as-is (`interactive`) or wholly replaced by the remote version (`theirs`/`newest` when theirs wins).
- The returned dict accurately reports counts and (for `interactive`) full conflict details.

**Invariants**
- Merge key is the node ID; same ID ⇒ same belief.
- Local-only nodes are never modified or retracted.
- Conflict resolution is **wholesale per node**, never field-by-field.
- Imported truth values are *forced* via `net.retract`/`net.assert_node` — the remote's recorded state is authoritative, even if local premises would compute a different value.
- **Atomicity**: `_with_network(write=True)` only saves in `__exit__` when `exc_type is None`. Any exception mid-merge aborts the save entirely — the merge is all-or-nothing on disk.

## 3. Parameters

| Parameter | Type/Values | Notes |
|---|---|---|
| `theirs_file` | `str` path | Remote `network.json`. Validated to exist *before* the PG check, so a missing file raises `FileNotFoundError` even when using an unsupported backend. |
| `strategy` | `"ours" \| "theirs" \| "newest" \| "interactive"` | Case-sensitive; default `"interactive"`. Anything else → `ValueError` before any I/O. |
| `dry_run` | `bool` | `True` opens the network read-only (`write=not dry_run`); nothing is persisted and `"added"` becomes the *projection* `len(only_theirs)`. |
| `db_path` | `str`, default `"reasons.db"` | Local network to merge into. |
| `pg_conninfo` | connection string or `None` | Truthy ⇒ `NotImplementedError`. |
| `domain_id` | — | Accepted but dead: the PG branch raises before it's used. |

## 4. Return Value

```python
{
  "only_ours": int,        # count of local-only nodes (kept, untouched)
  "added": int,            # remote-only nodes added; len(only_theirs) when dry_run
  "conflicts": int,        # nodes differing on both sides
  "resolved": int,         # conflicts decided by strategy (0 for interactive)
  "kept_ours": int,        # resolutions that kept local
  "kept_theirs": int,      # resolutions that took remote
  "conflict_details": [    # one entry per conflict, for interactive follow-up
      {"id", "fields", "ours_text"[:80], "theirs_text"[:80],
       "ours_truth", "theirs_truth", "ours_updated", "theirs_updated"}
  ]
}
```

Callers using `strategy="interactive"` are expected to inspect `conflict_details` and resolve each conflict themselves (e.g., re-run with a permissive strategy, or apply edits via other API calls). Note the docstring says interactive "prints each conflict" — **it doesn't print anything**; it only returns them.

## 5. Algorithm

1. **Validate** `strategy` against the tuple; fail fast.
2. **Load theirs**: `json.loads(theirs_path.read_text())`, extract `theirs_nodes` (default `{}`).
3. **PG guard**: raise `NotImplementedError` if `pg_conninfo` is set.
4. **Open local network** via `_with_network(db_path, write=not dry_run)` — write mode forces a fresh load (bypassing the module-level cache) and saves + publishes pubsub events on clean exit.
5. **Serialize ours**: every local `Node` is converted into a plain dict in the *same shape as the export format* (justifications flattened, metadata with `_`-prefixed keys stripped). This shape parity is what makes the subsequent `!=` comparisons meaningful.
6. **Partition** all IDs into `only_ours`, `only_theirs`, and conflicts. A both-sides node is a conflict iff any of `text`, `truth_value`, `justifications`, or `metadata` differ (checked in that order; the differing field names are recorded).
7. **Decide** each conflict into `(conflict, use_theirs)` tuples: `ours`→`False`, `theirs`→`True`, `newest`→compare `updated_at` **as strings** (`theirs_ts > ours_ts` wins for theirs; ties/missing local timestamps keep ours), `interactive`→`None`.
8. **Apply** (skipped entirely when `dry_run`):
   - *Phase 1 — topological add*: repeatedly pass over `only_theirs`; a node is addable when all of its antecedent/outlist dependencies **that exist in `theirs_nodes`** are already in `existing_ids` (local nodes count as satisfied). If a pass makes no progress (cycles/forward refs), the remainder is force-added in order. Each node goes through `_merge_add_node`, which builds `Justification` objects, calls `net.add_node`, forces the recorded truth value via retract/assert, then restores timestamps *afterwards* so retract doesn't overwrite them.
   - *Phase 3 — surgical replacement** (only for `use_theirs=True`): set text; unlink old justification dependents from the reverse index; swap in new `Justification` list; relink dependents; force truth value if it differs; copy scalar fields (`source`, hashes, timestamps…) only when truthy (`if val:` — empty remote values won't blank local ones); replace `metadata` wholesale; restore `supporting_justification` if present.
9. **Build summary** and return.

Note there is no final `recompute_all()` — propagation only happens through the retract/assert cascades, which is correct because a node whose truth value didn't change leaves its dependents' status untouched.

## 6. Side Effects

- Mutates the in-memory `Network` (adds nodes, rewrites justifications/metadata, flips truth values) and **persists it** when `dry_run=False`.
- Publishes pubsub change events on save (via `_with_network.__exit__` → `pubsub.compute_changes`/`publish`) when there are subscribers.
- Refreshes the module-level `_network_cache` entry for `db_path`.
- Reads `theirs_file` from disk. No network calls, no other I/O.

## 7. Error Handling

- `ValueError` — invalid strategy (raised before touching the filesystem).
- `FileNotFoundError` — `theirs_file` missing (raised before the PG check).
- `NotImplementedError` — `pg_conninfo` provided.
- `json.JSONDecodeError` — malformed JSON, propagates uncaught.
- `KeyError` — malformed node data (e.g., a justification dict lacking `"type"` in `_merge_add_node`/phase 3), or from `net` methods; propagates.
- **Nothing is swallowed.** Any exception escaping the `with` block prevents the save (see atomicity above), so a mid-merge crash leaves the DB as it was — but also means a large merge fails entirely on one bad record rather than skipping it.

## 8. Usage Patterns

Typical flow from a CLI or agent tool:

```python
# Preview
result = merge_networks("remote-network.json", strategy="interactive", dry_run=True)

# Inspect result["conflict_details"], pick a policy, then:
result = merge_networks("remote-network.json", strategy="theirs")
```

Caller obligations:
- Feed it files produced by `export_network` (or compatible); the format is an implicit contract.
- With `interactive`, resolve returned conflicts yourself — the function only defers them.
- Understand that `strategy="ours"` **still adds remote-only nodes**; it only pins conflicts to local versions.
- Pair with `sync_status` when you want a dry diff without the merge machinery.

## 9. Dependencies

- **stdlib**: `json`, `pathlib.Path`.
- **internal**: `_with_network` (load/operate/save + cache + pubsub), `_merge_add_node` (shared add logic), `Justification` (from the package root), and `Network` methods `add_node` / `retract` / `assert_node` (cascades). `Storage` and `pubsub` are reached indirectly.

## Assumptions not enforced by the type system

- `theirs_file` schema (export format) — no validation.
- `updated_at` values are uniformly formatted ISO-8601 strings; `"newest"` uses lexicographic comparison, so mixed formats/timezones silently misresolve.
- If `theirs` omits `supporting_justification`, the conflict-replacement path keeps the **old** index against a **new** justification list — a stale-index edge case if the list lengths differ.
- Empty-string remote field values are treated as "absent" (`if val:`), so a remote node can't blank out a local `source_hash` etc.

---

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The load/operate/save context manager that gives this merge its atomicity, caching, and pubsub event publishing.
- [function] `reasons/api.py:sync_status` — The non-mutating diff counterpart; compare its `_compute_sync_diff` field ordering with this function's conflict detection.
- [function] `reasons/api.py:import_json` — Contains a nearly identical topological-add loop; studying the duplication clarifies which invariants both share.
- [function] `reasons/api.py:export_network` — Defines the exact JSON schema `merge_networks` implicitly depends on.
- [file] `tests/test_api.py` — Verification of merge behavior, including strategy semantics and dry-run projections.

## Beliefs

- `merge-networks-is-atomic-on-failure` — A non-dry-run merge persists only if the entire function completes; an exception inside the `_with_network` block skips the save in `__exit__`, leaving the DB unchanged.
- `merge-networks-interactive-still-adds-remote-only-nodes` — With `strategy="interactive"` and `dry_run=False`, remote-only nodes are added to the local DB; only conflicting nodes are deferred to the caller.
- `merge-networks-newest-uses-lexicographic-timestamp-compare` — The `"newest"` strategy compares `updated_at` strings with `>`, so equal, empty, or differently-formatted timestamps resolve to keeping the local version.
- `merge-networks-conflicts-require-one-of-four-field-diffs` — A node present in both networks counts as a conflict only when `text`, `truth_value`, `justifications`, or `metadata` differs, with underscore-prefixed metadata keys excluded from the local side.
- `merge-networks-dry-run-reports-projected-added-count` — When `dry_run=True`, the network is opened read-only (possibly from cache), nothing is written, and `"added"` equals `len(only_theirs)` rather than an actual mutation count.
