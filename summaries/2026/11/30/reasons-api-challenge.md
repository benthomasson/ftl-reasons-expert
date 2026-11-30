---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: challenge in reasons/api.py

# `challenge` — reasons/api.py

## 1. Purpose

`challenge` is a **thin functional wrapper** exposed by the Reason Maintenance System's public API. It is the "dialectical" primitive that lets a caller **attack** a belief: it creates a challenge node whose presence (via TMS outlist semantics) forces the target belief `OUT`. It exists as a standalone function so that CLI, LangGraph tools, and scripts can invoke it without managing `Storage`/`Network` lifecycles directly — those are handled by `_with_network`.

In dialectical terms it is the first half of a **challenge → defend** cycle; `defend` (defined immediately below) is the inverse operation and requires the `challenge_id` that `challenge` returns or accepts.

## 2. Contract

- **Preconditions**
  - `target_id` should name an existing node in the active network (SQLite file or PG domain). If it does not exist, the underlying `Network.challenge` is expected to raise `KeyError` (consistent with every other API function in this module, e.g. `propose_retraction`, `supersede`, `retract_node`'s callers).
  - For SQLite: `db_path` should point at an initialized RMS database (or a path that `Storage` can create/attach to).
  - For PostgreSQL: `pg_conninfo` must be truthy and `domain_id` selects the domain; if set, `db_path` is ignored.
  - If `challenge_id` is provided, it should not collide with an existing node ID (invariant assumed by `Network.challenge`; not type-enforced here).

- **Postconditions (SQLite path)**
  - The network is saved (`Storage.save`) inside the `_with_network` context manager's `__exit__`.
  - If subscribers exist for `db_path`, `_before` is captured on `__enter__` and `pubsub.compute_changes` / `pubsub.publish` fire on `__exit__`.
  - `_network_cache[db_path]` is refreshed with the new file mtime, so subsequent read-only calls reuse the in-memory graph.
  - The target node (and any cascade dependents) will have had truth values recomputed — documented behavior is that the target goes `OUT`.

- **Invariant**
  - A successful call never leaves the on-disk network half-modified: save, cache update, and pubsub all happen inside one `__exit__`, or none happen (on exception).

## 3. Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `target_id` | `str` | Node ID to be challenged | Must exist; not validated by the wrapper, delegated to `Network.challenge` |
| `reason` | `str` | Human explanation; becomes the challenge node's text (or at least part of its metadata/text — actual wording is inside `Network.challenge`) | Empty string likely allowed but produces an uninformative challenge |
| `challenge_id` | `str \| None` | Explicit ID for the new challenge node | If `None`, `Network` auto-generates (typically `challenge-{target_id}` with a numeric suffix fallback). Explicit ID must not already exist. |
| `db_path` | `str` | SQLite file path | Defaults to `DEFAULT_DB = "reasons.db"`. Ignored when `pg_conninfo` is set. |
| `pg_conninfo` | `str \| None` (untyped) | Connection string for the PostgreSQL backend | Truthiness is the switch. Empty string ⇒ SQLite path. |
| `domain_id` | `str \| None` (untyped) | PG domain selector | Only consumed by `PgApi`; unused on SQLite path. |

## 4. Return Value

Returns a **dict** (JSON-serializable):

- `challenge_id` (`str`) — the ID of the new challenge node. **This is the handle the caller needs** in order to call `defend(target_id, challenge_id, ...)` later. Callers should persist it.
- `target_id` (`str`) — echo of the input; convenient for correlation.
- `changed` (`list[str]`) — node IDs whose truth value flipped as a result of the challenge (target plus any cascade).

The `changed` list may be **empty** if the target was already `OUT` (depending on `Network.challenge` semantics — see assumption note below). Callers should not assume it is non-empty.

On the PostgreSQL path, `_pg_dispatch` returns whatever `PgApi.challenge(...)` returns; the docstring implies the same shape, but that contract is not enforced by this file. Callers using PG should validate the shape or check `tests/test_pg.py`.

## 5. Algorithm

```
1. If pg_conninfo is truthy:
       return _pg_dispatch(pg_conninfo, domain_id, "challenge",
                           target_id=target_id, reason=reason,
                           challenge_id=challenge_id)
       # _pg_dispatch opens a PgApi context, calls .challenge(**kwargs),
       # closes the context, and returns the inner result.

2. Otherwise (SQLite):
       with _with_network(db_path, write=True) as net:
           return net.challenge(target_id, reason, challenge_id=challenge_id)
```

Expanding the `_with_network` steps that bracket step 2:

```
_enter_:
  - read mtime of db_path (or None if missing)
  - check _network_cache[db_path]; because write=True, the cache is
    *not* reused — a fresh Storage(db_path).load() is done
  - return Network instance

__enter__:
  - if write and pubsub.has_subscribers(db_path):
        snapshot _before = {nid: n.truth_value for all nodes}
    return network

body:
  - net.challenge(...) mutates graph in memory (creates challenge node,
    wires outlist, recomputes truth values, returns dict)

__exit__ (no exception):
  - store.save(net)              # writes SQLite
  - if _before is not None:      # subscribers existed
        after = snapshot truth values
        events = pubsub.compute_changes(_before, after, db_path)
        pubsub.publish(events, db_path)
  - store.close()
  - update _network_cache[db_path] = (mtime, net)

__exit__ (exception):
  - store.close()
  - do NOT save, do NOT publish, do NOT update cache
  - return False (re-raise)
```

Because `return net.challenge(...)` happens *inside* the `with` block, the return value is computed first and the context manager's `__exit__` still runs before the function actually returns — so save/pubsub are guaranteed on success.

## 6. Side Effects

- **SQLite path**: writes a new `reasons.db`-format file at `db_path`; inserts at least one new node (the challenge) with associated justification/outlist edge and metadata (defeater-style metadata is typical — see `defeat_justification`).
- **Cascade**: recomputes truth values network-wide; the target and dependents may become `OUT`.
- **Pubsub**: if any subscriber is registered for `db_path`, `pubsub.publish` emits truth-change events.
- **Cache**: mutates module-global `_network_cache`.
- **PostgreSQL path**: performs a network call to the PG backend; SQLite file is untouched even if `db_path` exists.
- **No logging / no I/O to stdout** in either path.

## 7. Error Handling

- The wrapper does **not** catch anything.
- `KeyError` from `Network.challenge` (target missing) propagates; `__exit__` sees `exc_type` and skips save/pubsub/cache — the network file is unchanged.
- `FileNotFoundError`/`sqlite3.OperationalError` if the DB path is unusable — likely raised inside `Storage(db_path)` at context entry; propagates.
- `ValueError` from `Network.challenge` (e.g., duplicate `challenge_id` or invalid target state) propagates.
- On the PG path, any exception from `PgApi`/driver propagates through `_pg_dispatch`'s `with` (that context also closes the connection).
- Note that `_with_network`'s `__exit__` returns `False`, so exceptions are **never swallowed**.

## 8. Usage Patterns

Typical call:

```python
res = challenge("belief-123", reason="source retracted upstream")
print(res["challenge_id"])   # store this!
print(res["changed"])        # what cascaded OUT
```

Later, to neutralize:

```python
defend("belief-123", res["challenge_id"], reason="upstream source re-confirmed")
```

Caller obligations:

- **Persist `challenge_id`** — without it, `defend` cannot target the right challenge (and `challenge_id=None` auto-generation means the caller cannot re-derive it).
- **Do not assume the target went OUT** — check `"target_id" in res["changed"]` (or read `get_belief_set`) if the caller depends on that.
- **Do not call with both `pg_conninfo` and a meaningful `db_path`** — `db_path` is silently ignored.
- To avoid races on SQLite, treat the returned `changed` list as a snapshot; another process may have updated the file since `_network_cache` was filled.

## 9. Dependencies

- `_pg_dispatch` (same module) → `reasons.pg.PgApi`
- `_with_network` (same module) → `reasons.storage.Storage`, `reasons.network.Network`, `reasons.pubsub`
- `Network.challenge` — implementation lives in `reasons/network.py`; all dialectical semantics (what the challenge node looks like, how outlist is wired, whether already-OUT suppresses changes) are implemented there.
- `DEFAULT_DB = "reasons.db"` (module constant).
- No third-party imports used directly.

## Assumptions not enforced by the type system

- `pg_conninfo`/`domain_id` are untyped; the code treats `pg_conninfo` **truthiness** as the backend switch. An empty string silently routes to SQLite.
- `target_id` existing in the network is not checked by `challenge` — it is only enforced inside `Network.challenge` (which may or may not raise `KeyError` — consistent with the rest of the module, but not proven by this file).
- `reason` is passed straight to `Network.challenge`; this file does not validate it as non-empty.
- `db_path` may not exist yet; `Storage` is assumed to create it (or `Network.challenge` on a fresh network will do the wrong thing).
- The dict returned by `Network.challenge` is assumed to contain `challenge_id`, `target_id`, `changed` — this file's docstring asserts it, but the wrapper does no schema-validation.
- Cache correctness relies on file **mtime**; a write with the same-second mtime as the previous read can fool `_with_network` into thinking the network is unchanged on the *next* read-only call.

## Topics to Explore

- [function] `reasons/network.py:Network.challenge` — The actual dialectical logic: how the challenge node is constructed, how its outlist defeats the target, and what happens when the target is already OUT.
- [function] `reasons/api.py:defend` — The inverse operation; shows why `challenge_id` must be persisted by the caller.
- [file] `tests/test_dialectical.py` — Empirical contract for `challenge`/`defend`, including edge cases (already-OUT targets, duplicate IDs, cascade counts).
- [file] `tests/test_pg.py` — Confirms whether `PgApi.challenge` returns the same dict shape as the SQLite path.
- [function] `reasons/storage.py:Storage.save` — What actually gets persisted to disk, and whether `node_sources`/`node_tags` are updated on a `challenge`-only mutation.

## Beliefs

- `challenge-dispatches-to-pg-when-conninfo-truthy` — If `pg_conninfo` is truthy, `challenge` calls `_pg_dispatch(..., "challenge", ...)` and never opens the SQLite database.
- `challenge-uses-write-context` — `challenge` opens the SQLite network with `write=True`, so it performs a fresh `Storage.load()`, saves on successful exit, and refreshes `_network_cache`.
- `challenge-returns-challenge-id-for-defend` — The returned `challenge_id` is the token a caller must pass to `defend` to neutralize the challenge later.
- `challenge-publishes-on-success-only` — Pubsub events fire only on a successful write with subscribers registered; the `_before` snapshot is taken at `__enter__` and diffed at `__exit__`.
- `challenge-does-not-save-on-exception` — When `Network.challenge` raises, `_with_network.__exit__` skips `save`, `publish`, and cache-update, leaving the on-disk network unchanged.
