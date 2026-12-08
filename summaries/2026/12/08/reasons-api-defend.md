---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: defend in reasons/api.py

# `defend` — Functional API wrapper for neutralizing challenges

## Purpose

`defend` is the public, functional entry point for the "defend against a challenge" operation in the Reason Maintenance System (RMS). It is the dialectical counterpart to `challenge`:

- `challenge(target_id, reason, ...)` creates a challenge node and forces the target OUT.
- `defend(target_id, challenge_id, reason, ...)` neutralizes a specific challenge, which should restore the target's truth value.

The function itself is intentionally thin. Its job is not to implement the reasoning logic — that lives in `Network.defend` (or `PgApi.defend`) — but to:

1. Provide a stable, JSON-friendly API surface usable by CLI, LangGraph tools, or scripts.
2. Manage the storage lifecycle (open → operate → save → close / or dispatch to Postgres) so callers don't have to.
3. Serve as the single seam for cross-backend dispatch (SQLite vs. Postgres).

This matches the module docstring: "standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse."

## Contract

**Preconditions**

- `target_id` and `challenge_id` refer to existing nodes in the network (not enforced by the signature — the type system only says "str"). If either does not exist, `Network.defend` is expected to raise (`KeyError` or similar) — see the sibling `show_node`/`retract_node` patterns in the file for how missing IDs are handled elsewhere.
- `challenge_id` must name a node that was previously created by `challenge(...)` (or otherwise encodes a "challenge" relationship to `target_id`).
- `db_path` must point to an initializable/readable SQLite file, **unless** `pg_conninfo` is supplied, in which case `db_path` is ignored.
- The caller must not be relying on read consistency during the call — write mode reloads the network from storage.

**Postconditions**

- On success (SQLite path), `Network.defend` has been invoked on a freshly loaded network, and the network has been saved back to `db_path` before the context manager exits.
- Any node whose truth value was affected by the defense has been recorded in the returned `"changed"` list.
- If pubsub has subscribers on `db_path`, a change event is published **after** the save.
- In-memory cache (`_network_cache[db_path]`) is refreshed with the new mtime and the now-mutated `Network` object.

**Invariants**

- The network object used inside the context is either (a) a freshly loaded one (write path always reloads) or (b) the cached read-only one (not applicable here since `write=True`).
- If `Network.defend` raises, no save occurs; the DB remains at its prior state (the `__exit__` checks `exc_type is None` before saving).
- The Postgres path always instantiates a brand-new `PgApi` connection per call — no shared lifecycle.

## Parameters

| Param | Type | Meaning / edge cases |
|---|---|---|
| `target_id` | `str` | The node being defended. Must exist. Typically the node passed to `challenge(...)` earlier. |
| `challenge_id` | `str` | Identifies the challenge to neutralize. **Required** — unlike `challenge`'s own `challenge_id: str \| None`, you cannot defend ambiguously. |
| `reason` | `str` | Human/LLM-readable justification for why the challenge is being neutralized. Stored in metadata by `Network.defend`. |
| `defense_id` | `str \| None` | Optional ID for the defense node. If `None`, `Network.defend` presumably auto-generates one (mirrors how `challenge` auto-generates a `challenge_id`). |
| `db_path` | `str` | SQLite path. Default `"reasons.db"`. Ignored when `pg_conninfo` is set. |
| `pg_conninfo` | `Any` (dsn/conninfo) | If truthy, dispatches to the Postgres backend (`PgApi`) and bypasses SQLite entirely. |
| `domain_id` | `str \| None` | Postgres-only scoping. Ignored on the SQLite path. |

Edge cases not blocked by the type system:

- `target_id == challenge_id` — no guard here; behavior depends on `Network.defend`.
- `defense_id` colliding with an existing node ID — no guard here; either `Network.defend` raises or overwrites.
- Empty strings for `reason` — accepted; not prohibited.
- `pg_conninfo` provided but `domain_id` `None` — passed through to `PgApi(...)`; interpretation is the backend's problem.

## Return Value

Returns whatever `Network.defend` (or `PgApi.defend`) returns. Per the docstring the expected shape is:

```python
{
    "defense_id": str,
    "challenge_id": str,
    "target_id": str,
    "changed": list[str],
}
```

That shape mirrors `challenge`, which returns `{"challenge_id", "target_id", "changed"}` and adds `defense_id` here. Callers should:

- Expect `changed` to list every node ID whose truth value flipped due to the defense (target back to IN, plus anything restored by propagation).
- Be prepared to handle whatever exceptions `Network.defend` raises (see below) — this wrapper does **not** catch them.

## Algorithm

```
1. If pg_conninfo is truthy:
     a. Import PgApi from .pg
     b. Open a PgApi(pg_conninfo, domain_id) context
     c. Call pg.defend(target_id=..., challenge_id=..., reason=..., defense_id=...)
     d. Return that result; PgApi closes itself on exit.
2. Otherwise (SQLite):
     a. Enter _with_network(db_path, write=True):
          - Because write=True, always open fresh Storage(db_path).load()
            (cached network is bypassed for writes).
          - If pubsub has subscribers on db_path, snapshot all node truth
            values into _before.
     b. Call net.defend(target_id, challenge_id, reason, defense_id=defense_id).
     c. Leave the context:
          - If no exception: store.save(network); if subscribers exist,
            compute (before, after) diffs and pubsub.publish(...); close storage;
            refresh _network_cache[db_path] = (mtime, network).
          - If exception: close storage, do NOT save, do NOT publish,
            do NOT update cache (unless write failed mid-way; the code
            still updates the cache when `not (write and exc_type is not None)`
            is false — i.e., cache update is skipped on write failures).
     d. Return the result.
```

The actual `defend` semantics (creating the defense node, removing the challenge from the target's outlist / nogood, propagating) are opaque here — they live in `Network.defend` / `PgApi.defend`. But by analogy with `defeat_justification` in this same file, the operation almost certainly:

- Adds a defense node (premise, or node with a justification).
- Removes/neutralizes the challenge's effect (e.g., removes the challenge from an outlist, or takes the challenge node OUT).
- Calls `net.recompute_all()` so the target (and its dependents) can come back IN.
- Collects the resulting truth-value deltas in `changed`.

## Side Effects

On the SQLite path (via `_with_network(db_path, write=True)`):

1. **Filesystem I/O**: Reads `db_path` and writes it back via `store.save(network)`.
2. **In-memory network mutation**: The caller never sees the `Network` object — it lives only inside the context.
3. **Pubsub notification**: If any subscriber is registered for `db_path`, a change event carrying `(before, after)` deltas is published. This happens *after* the DB write, so subscribers observe the post-commit state.
4. **Cache update**: `_network_cache[db_path]` is replaced with `(new_mtime, mutated_network)`.
5. **Postgres side effects** (in the `pg_conninfo` path): transaction commit inside `PgApi.__exit__`, entirely separate from the SQLite cache.

There is no printed output, no logging in `defend` itself (logging is imported at module level but not used here).

## Error Handling

This function does **not** catch exceptions. Error propagation depends on `Network.defend` / `PgApi.defend`.

What is guaranteed by the wrapper:

- **Any exception raised inside the `with` block** short-circuits the save. On the SQLite path, `__exit__` sees `exc_type is not None`, skips `save()`, skips `pubsub.publish()`, closes `Storage`, does **not** update the cache, and returns `False` (does not swallow). The original exception propagates.
- **A `Storage.__init__`/`load()` failure** inside `__init__` (e.g., unreadable DB) propagates before `__enter__` runs.
- **A `store.save()` failure** on `__exit__` also propagates; note that in that case `store.close()` is *not* reached if `save` raised — `__exit__` runs linearly, so a save exception leaves the FD open (minor but worth knowing).
- Errors from `pgsub` publishing (in `pubsub.publish`) will propagate and immediately follow a successful save — i.e., DB write succeeded but the call reports failure.

Not guarded here (depend on `Network.defend`):

- Nonexistent `target_id` / `challenge_id` → likely `KeyError`.
- `challenge_id` doesn't actually challenge `target_id` → likely `ValueError`.
- Duplicate `defense_id` → undefined without reading `Network.defend`.

There is **no** error-dict return style here — unlike `defeat_justification`, which returns a summary dict. A caller will see exceptions, not a `{"error": ...}` payload.

## Usage Patterns

Typical pairing with `challenge`:

```python
# 1. Something challenges belief X
res = challenge("belief-X", reason="looks wrong", challenge_id="chg-1")
# X is now OUT.

# 2. Later, evidence arrives that the challenge was wrong
res = defend(
    target_id="belief-X",
    challenge_id="chg-1",
    reason="chg-1 misread the source paragraph",
    defense_id="def-1",
)
# X is restored to IN, its dependents propagate back IN.
# res["changed"] lists X and anyone else who flipped back.
```

Caller obligations:

- Keep the `challenge_id` from the `challenge()` call — `defend` requires it.
- Do not hold a reference to the `Network` object between calls; the wrapper opens/closes each time. If you need read-then-write consistency, use the `Network` directly or accept that races with concurrent writers are possible.
- Choose either the SQLite or Postgres path per call (do not mix `db_path` state and `pg_conninfo` state — they are independent stores).
- Do not rely on `db_path` when using `pg_conninfo`; it is passed nowhere in that branch.

Symmetric helper for what-if safety: if you need to preview the effect of a defense without committing, there is **no** `what_if_defend` counterpart in this file. You'd have to open the `Network` yourself in read mode and call `net.defend` on a deep copy — but note that `Network.defend` is advertised by this wrapper's `write=True` as mutating, so a read-only call is not automatic.

## Dependencies

- `_with_network` (module-level) — context manager for SQLite load/save/cache/pubsub.
- `_pg_dispatch` → `reasons.pg.PgApi` — Postgres backend dispatcher (imported lazily inside `_pg_dispatch`).
- `Network.defend` — actual reasoning logic; defined in `reasons/network.py` (not shown).
- `pubsub.has_subscribers`, `pubsub.compute_changes`, `pubsub.publish` — via `_with_network`.
- `Storage` — via `_with_network`, from `reasons.storage`.
- `DEFAULT_DB = "reasons.db"` — default argument value.

## Topics to Explore

- [function] `reasons/network.py:Network.defend` — The actual defense implementation; determines what `defense_id` defaults look like, how the challenge is neutralized (outlist removal vs. node retraction), and whether `changed` is truth-delta-based or touched-node-based.
- [function] `reasons/api.py:challenge` — The pair to `defend`; understanding its state transitions is a precondition for calling `defend` correctly.
- [function] `reasons/api.py:_with_network` — Owns the SQLite lifecycle; explains why a failed save may not close `Storage`, and how the cache/pubsub ordering works.
- [file] `reasons/pg.py` — Postgres backend that `_pg_dispatch` targets; needed to understand parity between SQLite and Postgres behavior for `defend`.
- [file] `tests/test_dialectical.py` — Existing tests for the challenge/defend dialectic; likely contain the canonical usage contract and edge-case guards the function assumes.

## Beliefs

- `defend-requires-write-mode` — `defend` opens the network with `_with_network(db_path, write=True)`, which always reloads from storage and saves on successful exit, bypassing the read cache.
- `defend-delegates-to-network` — The mutation logic lives in `Network.defend`; this function contains no defense logic of its own.
- `defend-has-pg-backend` — When `pg_conninfo` is truthy, `defend` bypasses SQLite entirely and dispatches to `PgApi.defend` via `_pg_dispatch`.
- `defend-is-counter-to-challenge` — `defend` is the inverse of `challenge`; `challenge` pushes the target OUT and `defend` neutralizes a given `challenge_id` to restore it.
- `defend-requires-challenge-id` — Unlike `challenge`, whose `challenge_id` is optional, `defend` requires `challenge_id: str` (non-optional), reflecting the need to identify *which* challenge is being refuted.
