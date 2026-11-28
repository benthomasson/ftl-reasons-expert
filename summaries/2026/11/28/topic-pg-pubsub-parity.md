---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Decide whether the product requirement is to bridge PG→pubsub (adding hooks) or to document/formalize that pubsub is a SQLite-only feature.

## Decision

The evidence points to **document/formalize pubsub as SQLite-only**, not to implement a PG→pubsub bridge as the current product requirement.

The pubsub system is explicitly tied to the SQLite/API write path:

- `reasons/api.py:23` imports `pubsub`.
- `reasons/api.py:139` checks `pubsub.has_subscribers(db_path)` only in the write path.
- `reasons/api.py:155` calls `pubsub.compute_changes(...)`.
- `reasons/api.py:158` calls `pubsub.publish(events, db_path)`.
- `reasons/pubsub.py` documents that publishing is called by `_with_network.__exit__` after save completes, and `ChangeEvent` carries `db_path`.

That is a **before/after full-network snapshot model**, which matches `Storage` in `reasons/storage.py` and the API `_with_network` flow, not the PostgreSQL backend.

The PG backend has no pubsub integration:

- The grep results for `pubsub` show matches only in `reasons/pubsub.py`, `reasons/api.py`, the compatibility shim, and `tests/test_pubsub.py`.
- There are **no `pubsub` references in `reasons/pg.py`**.
- `reasons/pg.py`’s `PgApi` docstring says each operation is a SQL transaction and there is “no in-memory Network object.” That means the existing `_with_network` hook is not directly reusable for PG.
- `ChangeEvent` identifies events by `db_path`, while `PgApi` identifies tenants by `domain_id`. Bridging PG would require a new hook design plus an identity-mapping decision, not just adding one call.

The tests reinforce the SQLite-only shape:

- `tests/test_pubsub.py` contains API integration tests for `api.add_node`, `api.retract_node`, and `api.assert_node` using `db_path=...`.
- There are no PG pubsub integration tests.
- `tests/test_pg_dispatch.py` includes `TestRequireSqlite` with `_require_sqlite`, showing the codebase already has a pattern for explicitly rejecting PG on SQLite-only behavior.

Documentation is currently missing either way:

- `grep_pubsub_in_docs` returned zero matches.
- `grep_sqlite_only_mentions` returned zero matches.

So the current implementation behaves as if pubsub is a SQLite/API feature, but that contract is not documented or formalized. If the product requirement was truly “bridge PG→pubsub,” we would expect at least one of: PG hook points, PG pubsub tests, a `db_path`/`domain_id` mapping decision, or a documented roadmap item. None are present.

**Caveat:** the observations do not include an external product issue or README statement, so we cannot prove the product owner’s intent. Based strictly on the code, the correct engineering move is to document/formalize SQLite-only support unless a separate requirement explicitly asks for PG event emission.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Confirm exactly where before/after truth-value snapshots are captured and why pubsub publishing is tied to that SQLite-oriented transaction wrapper.
- [file] `reasons/pg.py` — Inspect `PgApi` mutation methods for absent pubsub hooks and for the `domain_id` versus `db_path` mismatch.
- [file] `tests/test_pg_dispatch.py` — Review `_require_sqlite` usage as an existing pattern for formally rejecting PG on SQLite-only behavior.
- [file] `tests/test_pubsub.py` — Check whether any test asserts PG writes do not emit events; adding one would formalize the SQLite-only contract.
- [general] `pubsub-documentation-gap` — Decide where to document that `reasons.pubsub` subscribers receive events only from SQLite-backed API writes, not from `PgApi`.

## Beliefs

- `pubsub-hooks-are-sqlite-only` — `pubsub.publish` is invoked from `reasons/api.py:139–158`, and no `pubsub` references exist in `reasons/pg.py`.
- `pubsub-events-use-db-path` — `ChangeEvent`, `subscribe`, `unsubscribe`, `has_subscribers`, and `publish` identify targets by `db_path`, while `PgApi` identifies tenants by `domain_id`.
- `pubsub-relies-on-with-network-snapshots` — `pubsub.compute_changes` diffs before/after truth-value snapshots produced by the SQLite `_with_network` write transaction.
- `pg-api-has-no-full-network-save` — `PgApi` executes each operation as a SQL transaction with no in-memory `Network` object, so the existing `_with_network` pubsub hook does not map directly.
- `pubsub-docs-absent` — Grep found zero pubsub mentions in documentation and zero SQLite-only/bridge notes, so the current pubsub backend contract is undocumented.
