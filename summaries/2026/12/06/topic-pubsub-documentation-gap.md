---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Decide where to document that `reasons.pubsub` subscribers receive events only from SQLite-backed API writes, not from `PgApi`.

# Where to document "pubsub is SQLite-only"

## 1. Where events actually originate (evidence)

The whole pubsub emission path lives in exactly one place: `reasons/api.py:_with_network` (defined around line 112, `__exit__` around line 147).

- `reasons/api.py:139` — `if write and pubsub.has_subscribers(db_path):` (snapshot before)
- `reasons/api.py:155` — `events = pubsub.compute_changes(...)`
- `reasons/api.py:158` — `pubsub.publish(events, db_path)`

`reasons/pubsub.py:publish` (line 70) is therefore **only** reachable via `_with_network`. Its docstring at line 72 (`"Called by _with_network.__exit__ after save completes."`) confirms this is intentional coupling.

## 2. Why `PgApi` never emits (evidence)

Two structural facts create the gap:

1. **`reasons/pg.py` never imports pubsub.** `grep_pubsub_code` shows zero matches in `reasons/pg.py` across all 3736 lines. `PgApi` (class at `reasons/pg.py:98`, docstring lines 99–102) does direct SQL transactions and never touches the in-process registry.
2. **Every PG-aware API function short-circuits before `_with_network`.** Examine `add_node` (`reasons/api.py:~340`): `if pg_conninfo: … return _pg_dispatch(…)` occurs *before* `with _with_network(db_path, write=True)`. The same pattern appears in `add_justification`, `retract_node`, `init_db`, `ensure_namespace`, `list_namespaces`, etc. `_pg_dispatch` (defined just below `clear_network_cache`) is a bare `with PgApi(...) as pg: return getattr(pg, method_name)(**kwargs)` — no pubsub hook.

So the SQLite-only limitation is a *structural consequence* of the dispatch pattern, not an explicitly documented invariant anywhere today.

## 3. Current documentation coverage

- `grep_pubsub_docs` → **0 matches**. Nothing in `docs/`, README, or Sphinx sources mentions pubsub at all.
- `reasons/pubsub.py` module docstring (lines 1–8) describes batching and the "no cause/cascade_root" limitation, but never says *which backend* emits events.
- `reasons/pg.py:PgApi` class docstring (lines 99–102) says "No in-memory Network object" but doesn't mention pubsub at all.
- `reasons_lib/pubsub.py` is a 3-line re-export shim — wrong place for prose.

## 4. Decision: where to write it

**Primary — `reasons/pubsub.py` module docstring (lines 1–8).** This is the source of truth for subscribers. Add one sentence:

> Events are emitted only by the SQLite-backed functions in `reasons.api` (via `_with_network`). `PgApi` (the PostgreSQL backend in `reasons/pg.py`) does not publish events, so subscribers receive nothing from `pg_conninfo` calls.

Rationale: a reader forming an assumption about `subscribe()` lands here first; the existing docstring already names `_with_network`, so the caveat composes naturally.

**Secondary — `reasons/pg.py:PgApi` class docstring (lines 99–102).** Add one line:

> Does not use `reasons.pubsub` — subscribers registered with `reasons.pubsub.subscribe` will not receive events for writes performed through this class.

Rationale: a reader who reaches for `PgApi` will look at the class docstring, not at `pubsub.py`. This is where the "out-of-scope" boundary belongs.

**Optional (maintainer-facing) — a code comment above `_pg_dispatch` in `reasons/api.py`** noting that PG dispatch bypasses `_with_network` and therefore pubsub. This prevents a future contributor from "fixing" the asymmetry by assuming events should fire for PG.

**Skip:**
- `reasons/api.py:_with_network` docstring — already overloaded with the cache contract; the pubsub caveat is better stated once, in `pubsub.py`.
- `reasons_lib/pubsub.py` — pure re-export shim; not the right altitude.
- `README.md` — currently has no pubsub section (`grep_pubsub_docs` = 0). Creating one just for this caveat is scope creep and will bit-rot. If a Python-API section is ever added, fold it in then.

---

## Topics to Explore

- [file] `reasons/api.py` — Verify across all ~6400 lines that every `pg_conninfo` branch returns before entering `_with_network`; one exception would silently enable PG pubsub for that function.
- [function] `reasons/api.py:_pg_dispatch` — The single chokepoint for PG backend calls; the natural place for a maintainer-facing comment.
- [general] `change-event-consumers` — `grep_pubsub_code` only shows provider-side calls; identify actual `subscribe()` callers to assess who is affected by the SQLite-only rule.
- [file] `reasons_lib/pubsub.py` — Confirm whether legacy imports of `reasons_lib.pubsub` are still in use; if so, docstring wording in `reasons/pubsub.py` covers them too.
- [general] `pg-pubsub-parity` — Decide whether the eventual goal is to add pubsub emission inside `PgApi._propagate`, which would change the documentation from a caveat to a feature matrix.

## Beliefs

- `pubsub-publish-only-called-from-with-network` — `reasons.pubsub.publish` has exactly one caller in the codebase: `reasons/api.py:_with_network.__exit__` at line 158.
- `pgapi-does-not-import-pubsub` — `reasons/pg.py` contains zero references to `pubsub`, `publish`, or `subscribe`.
- `pg-branches-short-circuit-before-with-network` — Every PG-enabled API function in `reasons/api.py` returns via `_pg_dispatch` before the `with _with_network(...)` block, bypassing the pubsub hook.
- `pubsub-registry-is-process-local` — `reasons.pubsub._subscribers` is a module-level dict, so subscriptions are in-process only and never cross process or backend boundaries.
- `pubsub-has-no-external-documentation` — Neither README.md nor any docs directory references pubsub (`grep_pubsub_docs` returned 0 matches), so module docstrings are the sole documentation surface.
- `pgapi-is-a-sql-transaction-api` — `PgApi` methods execute direct SQL per operation with no in-memory `Network` object, so there is no before/after snapshot from which to compute `ChangeEvent`s.
