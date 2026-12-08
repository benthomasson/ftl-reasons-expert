---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: pin_update in reasons/api.py

# `pin_update` — API Reference

## Purpose

`pin_update` is the targeted "re-pin" operation in the Reason Maintenance System's stale-detection subsystem. It takes a caller-supplied list of node IDs and, for each one that has a source tracked in a git repository, refreshes the node's `pinned_sha` metadata to the *current* HEAD of the repo containing that source. It exists to support the workflow:

1. `pin_sources` — initial bulk pin at commit X
2. "I want to accept the state of a few specific files at HEAD (commit Y) but leave the rest pinned at X"
3. `pin_update node-a node-b` — bump only those nodes

It complements three sibling APIs:
- `pin_sources` (bulk)
- `pin_lines` (line-range pinning)
- `check_stale` (read-only staleness report)

Unlike most functions in `reasons/api.py`, `pin_update` is **SQLite-only** — it has no `pg_conninfo`/`domain_id` parameters and does not attempt `_pg_dispatch`.

## Contract

**Precondition** (not type-enforced):
- `db_path` refers to an existing, valid RMS SQLite database. `Storage(db_path).load()` must succeed.
- `node_ids` is a list of node IDs that exist in the network.
- Any node in `node_ids` that carries a `source` has that source inside a git working tree reachable from `repos`/`net.repos`.
- If `repos` is passed, each value is a plausible filesystem path to a git repo.

**Postcondition** (on success):
- For every node that `_update` successfully resolves, `metadata["pinned_sha"]` is set to the current HEAD sha of the containing repo.
- The mutated `Network` is persisted to `db_path` via `Storage.save()` in `_with_network.__exit__`.
- If pubsub subscribers exist for `db_path`, truth-value deltas are emitted (in practice, usually empty — see Side Effects).

**Invariant**:
- The mutation is atomic with respect to the file — `_with_network` only calls `store.save()` when the `with` block exits without exception.
- Path resolution is anchored to the DB's directory (not CWD), so relative `source` references still resolve if the caller `chdir`s.

## Parameters

| Param | Type | Meaning |
|---|---|---|
| `node_ids` | `list[str]` | IDs of nodes to re-pin. Not validated up-front here; unknown IDs are passed through to `_update`, which decides whether to skip or error. |
| `repos` | `dict[str, str] \| None` | Map of repo name → filesystem path. If `None`, falls back to `net.repos` (the DB's registered repo map). Values may be relative or absolute strings; converted to `Path` before use. |
| `db_path` | `str` | SQLite file. Used both for `Storage` and, after `Path(db_path).resolve()`, for deriving `db_dir` (used by `_update` to resolve relative source paths). |

Edge cases:
- Empty `node_ids` → empty results list, `count == 0`, no persistent side effect (though `_with_network(write=True)` still opens and saves the network — technically a no-op write).
- `repos={}` (empty dict) is falsy → the fallback to `net.repos` triggers (`if repo_paths is None and net.repos`, but then `if repo_paths:` skips Path conversion). Actually an empty dict means "use nothing", but `_update` will receive `{}` — same effective behavior as missing repos for lookup.
- Relative `db_path` (e.g. `"reasons.db"`) resolves against CWD, so `db_dir` is CWD.

## Return Value

```python
{
    "updated": list[dict],   # raw result list from _update; MAY contain "error" entries
    "count":   int,          # len(updated) - errors → successful pins
    "errors":  int,          # entries in updated that contain "error"
}
```

**Caller obligation**: `updated` is *not* filtered — it contains both successes and failures. A caller that wants a cleanly successful list must do:

```python
good = [r for r in result["updated"] if "error" not in r]
bad  = [r for r in result["updated"] if "error" in r]
```

The shape of each success entry comes from `check_stale.pin_update` — expect at minimum `node_id`, `pinned_sha`, and likely `source` / `repo` fields. The exact schema is defined in `reasons/check_stale.py` and not verified here.

`count == len(updated) - errors` is a proxy for "how many nodes actually got bumped"; it assumes `_update` emits one result per attempted node (success or error). If `_update` silently skips an ID, that ID contributes to neither `count` nor `errors`.

## Algorithm

1. **Lazy imports**. `Path` (aliased `P`) and `check_stale.pin_update` (aliased `_update`) are imported inside the function body. This keeps the top-level `reasons/api.py` import cheap and avoids a circular-import risk between `api.py` and `check_stale.py`.
2. **Compute `db_dir`** = `Path(db_path).resolve().parent`. `resolve()` is non-strict here, so a non-existent `db_path` still yields a usable absolute parent.
3. **Open the network for writing**: `with _with_network(db_path, write=True) as net`. Because `write=True`:
   - Bypasses the read cache and always re-loads from disk.
   - On clean exit, saves the mutated network and updates the in-memory cache.
4. **Resolve repo map**: if `repos is None` and `net.repos` is truthy, use `net.repos`. Then, if truthy, convert each value to `Path`.
5. **Delegate**: call `_update(net, node_ids, repo_paths, db_dir=db_dir)`. That function (in `reasons/check_stale.py`):
   - For each `node_id`, looks up the node, resolves `node.source` against the repo map, runs `git rev-parse HEAD` in that repo, and sets `node.metadata["pinned_sha"]`.
   - Returns a result list; failures are captured as dicts with an `"error"` key.
6. **Aggregate**: `errors = sum(1 for r in results if "error" in r)`; `count = len(results) - errors`.
7. **Return** the dict. The `with` block exits cleanly, triggering `store.save(net)` and pubsub computation.

Key implementation note: the actual SHA mutation happens by mutating `net` in place inside `_update`. `pin_update` itself never touches a `Node`, a `Storage`, or the filesystem directly — the mechanics are all in `check_stale`.

## Side Effects

- **Persistent write** of `db_path` (SQLite file) — the network is re-saved regardless of whether any `pinned_sha` actually changed (empty diffs are still written).
- **In-memory cache update** in `_network_cache[db_path]` with the post-save `mtime` and `Network` object.
- **Pubsub event dispatch** — *if* subscribers are registered for `db_path`, `_with_network` computes truth-value deltas via `pubsub.compute_changes(..., before, after, db_path)`. Since `pin_update` only mutates metadata (`pinned_sha`), truth values generally do not change, so the published event list is typically empty. The subscriber check itself does happen.
- **Subprocess side effects** from `_update`: it invokes `git` in each relevant repo. Errors such as a missing `git` binary, a non-repo path, or a detached HEAD failure surface as `"error"` entries in `results` (per the `count`/`errors` contract), not as exceptions.
- **No timestamp on the DB row for metadata** — `pin_update` doesn't update `node.updated_at`/`node.reviewed_at` (unlike e.g. `set_metadata`); the SHA is written into `node.metadata` only.

## Error Handling

- **`FileNotFoundError` / `sqlite3.OperationalError`** — if `db_path` is missing or malformed, `Storage(db_path).load()` raises. Propagates to the caller; no partial write.
- **Exceptions inside `_update`** — if `_update` raises (as opposed to returning an `"error"` dict), `_with_network.__exit__` sees `exc_type is not None`, skips the save, closes the store, and re-raises. The DB is not mutated.
- **Per-node failures** (missing source, git not installed, file gone) — *if* `_update` handles them as documented, they appear as `{"error": ...}` entries in `updated` and are merely counted. They do NOT raise.
- **Missing node IDs** — undefined behavior from this level. `_update` may skip, may add an `"error"` entry, or may raise `KeyError`. The `_with_network` wrapper is not defensive about this.

Assumption not enforced by types:
- *`_update` must not partially mutate `net` and then raise* — if it does, the mutation is discarded by `_with_network.__exit__`'s `if write and exc_type is None` check. This means individual-node errors are only observable *if* `_update` catches them itself and returns "error" dicts.
- *`results` shape* — `updated` is assumed to be an iterable of dicts. If `_update` returned something else, `"error" in r` would still work for dicts but could misbehave for, e.g., strings.

## Usage Patterns

Typical CLI flow (paraphrased from `reasons pin-update`'s likely wiring):

```python
from reasons.api import pin_update
res = pin_update(["belief-a", "belief-b"])
if res["errors"]:
    for e in res["updated"]:
        if "error" in e:
            log.warning("failed: %s — %s", e.get("node_id"), e["error"])
# client-side filtering because "updated" mixes successes and errors
```

Common caller patterns:
- **Post-commit acceptance**: after landing a fix for a specific source file, re-pin only the affected beliefs.
- **CI gating**: compare `check_stale` output, then `pin_update` the nodes a developer intends to accept.
- **Scripting**: call with `repos=` explicitly when the DB was created in a directory that no longer matches the source tree (e.g. DB moved, source tree mounted elsewhere).

Caller obligations not enforced:
- Verify nodes exist (no silent fix-up here).
- Distinguish successes from errors in `updated`.
- Handle the case where `db_path`'s parent directory differs from where source paths are rooted — `db_dir` only anchors relative *repo* paths; relative *source* strings inside a node remain relative to the repo root.

## Dependencies

**Internal**:
- `reasons.storage.Storage` — opened by `_with_network` for load/save.
- `reasons.network.Network` — the in-memory graph that `_update` mutates.
- `reasons.api._with_network` — load/operate/save context manager; wraps pubsub and caching.
- `reasons.check_stale.pin_update` (aliased `_update`) — the actual git/`pinned_sha` implementation.
- `reasons.pubsub` — indirectly via `_with_network` for change events.
- `reasons.api.DEFAULT_DB` — the default `"reasons.db"` string.

**External**:
- `pathlib.Path` (as `P`) — path handling.
- The `git` binary — invoked by `_update` per node's source repo.
- The `sqlite3` module — via `Storage`.

---

## Topics to Explore

- [file] `reasons/check_stale.py` — Where `_update` actually lives; defines the per-result schema (`node_id`, `pinned_sha`, `error`, etc.) that `pin_update` merely counts.
- [function] `reasons/api.py:_with_network` — The atomic load/modify/save context manager that makes writes durable and cache-consistent; explains why `pin_update` has no explicit `store.save()`.
- [function] `reasons/api.py:pin_sources` — The bulk sibling of `pin_update`; comparing the two clarifies what "pin at HEAD" means for nodes that are already pinned.
- [function] `reasons/check_stale.py:check_stale` — The read-only counterpart that tells you *which* nodes to hand to `pin_update` (via `git_aware` and `pinned_lines` semantics).
- [general] `pubsub-truth-value-events` — Why `pin_update`'s metadata-only mutation rarely fires pubsub events, and what change-monitoring the subscribers can actually see.

## Beliefs

- `pin-update-is-sqlite-only` — Unlike most `reasons/api.py` functions, `pin_update` has no `pg_conninfo`/`domain_id` arguments and cannot dispatch to the PostgreSQL backend.
- `pin-update-delegates-pinning-to-check-stale` — The function performs no git I/O or metadata writes itself; all pinning work happens inside `reasons.check_stale.pin_update`, which mutates `Network` nodes in place.
- `pin-update-returns-unfiltered-results` — The `"updated"` list contains both successful entries and entries with an `"error"` key; `count` equals `len(updated) - errors`, so callers must filter on the `"error"` key to separate successes.
- `pin-update-has-no-partial-write-on-failure` — `_with_network(write=True)` only calls `store.save()` when the `with` body exits without an exception, so any exception from `_update` aborts the entire batch instead of persisting partial results.
- `pin-update-uses-network-repos-by-default` — When `repos=None` and `net.repos` is non-empty, the network's registered repo map is used as the source of `name -> path`; values are coerced to `pathlib.Path` before being passed down.
