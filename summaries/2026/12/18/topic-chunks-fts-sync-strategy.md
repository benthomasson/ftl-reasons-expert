---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Whether the production design intends `rebuild` after each batch (matching the tests) or `CREATE TRIGGER` sync; the zero `CREATE TRIGGER` matches today only pin the tests' behavior, not the intended production behavior.

## Answer

The observed production code points to **explicit `_rebuild_dependents()` rebuilds, not `CREATE TRIGGER` sync**.

The key evidence is that production paths already call the same canonical rebuild API that the tests exercise:

- `reasons/network.py:27` defines `_rebuild_dependents()`, and the docstring at `reasons/network.py:30` says it is the “single canonical implementation.”
- `reasons/import_agent.py:37` and `reasons/import_agent.py:84` call `network._rebuild_dependents()` during import/agent flows.
- `reasons/storage.py:467` also calls `network._rebuild_dependents()`.
- `tests/test_dependents_integrity.py` repeatedly calls `net._rebuild_dependents()` for repair, stale clearing, idempotence, and corruption recovery. That matches the production call sites rather than testing a trigger-only behavior.

Meanwhile, there is **no SQL trigger implementation anywhere in the observed codebase**:

- `CREATE TRIGGER` has zero matches.
- `reasons/storage.py` defines tables and the FTS virtual table, but no triggers. Its `save()` path manually drops/recreates `nodes_fts` and inserts rows directly.
- `reasons/pg.py` defines PostgreSQL tables and indexes, but no triggers in `SCHEMA` or `INDEXES`.
- The `trigger` matches in files like `reasons/mcp_server.py:224` and `reasons/pubsub.py:24` are domain-language mentions of backtracking/events, not SQL triggers.

A nuance: the `INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')` calls in `tests/test_ask.py:367`, `622`, `734`, and `787` are **FTS5 index rebuilds**, not dependents rebuilds. They should not be conflated with `_rebuild_dependents()`.

So the zero-`CREATE TRIGGER` result is **not merely pinning the tests’ behavior**. The production code itself has explicit rebuild call sites. As observed, the intended implementation is:

1. mutate / import in batches,
2. call `network._rebuild_dependents()`,
3. rely on the canonical rebuild routine to clear and recompute dependents.

If there is an external design document or migration not present in this repository that says “production should use `CREATE TRIGGER` sync,” the observations do not support that. The current code and tests are aligned around explicit rebuild. If triggers were the intended production behavior, the trigger DDL and tests asserting automatic trigger-driven dependents updates are missing.

## Topics to Explore

- [file] `reasons/import_agent.py` — Confirm the exact batch boundaries and whether `_rebuild_dependents()` is called once per batch, per import, or after every mutation.
- [function] `reasons/network.py:_rebuild_dependents` — Read the canonical implementation to verify that it clears stale entries and recomputes dependents idempotently.
- [file] `reasons/storage.py` — Inspect the context around line 467 and the `save()`/`load()` paths to see when rebuild runs relative to persistence and FTS maintenance.
- [file] `reasons/pg.py` — Verify that the PostgreSQL schema and indexes contain no trigger-based synchronization and understand how PG maintains equivalent search/dependency behavior.
- [general] `dependents-index-lifecycle` — Map all mutation paths (`add`, `retract`, `assert`, import, agent sync) to rebuild calls and look for any path that could leave dependents stale without a trigger.

## Beliefs

- `production-calls-rebuild-dependents` — Production modules `reasons/import_agent.py` and `reasons/storage.py` invoke `network._rebuild_dependents()`, so rebuild is not test-only behavior.
- `create-trigger-not-present` — The observed repository contains zero `CREATE TRIGGER` DDL, including the SQLite schema in `reasons/storage.py` and PostgreSQL schema in `reasons/pg.py`.
- `rebuild-dependents-is-canonical` — `reasons/network.py:_rebuild_dependents` is documented as the single canonical implementation for rebuilding dependents.
- `tests-align-with-production-rebuild` — `tests/test_dependents_integrity.py` exercises the same `_rebuild_dependents()` API that production import/storage paths call.
- `fts-rebuild-is-distinct` — The `chunks_fts` rebuild calls in `tests/test_ask.py` rebuild an FTS5 index and are not the same mechanism as `_rebuild_dependents()`.
