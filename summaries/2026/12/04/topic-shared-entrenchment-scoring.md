---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Evaluate whether the scoring logic can be centralized instead of duplicated across backends.

## Short answer

Yes, the scoring logic appears **centralizable**, but the observations are not sufficient to prove exact duplication. The evidence points to duplicated scoring-like code between the **in-memory `Network` core** (`reasons/network.py`) and the **PostgreSQL-native `PgApi`** (`reasons/pg.py`), not between `reasons/storage.py` and `reasons/pg.py`.

`reasons/storage.py` imports `Network` and persists `truth_value` / metadata; its observed code does not compute scores. `reasons/pg.py` is a separate SQL-native implementation that does not import `Network`, `Node`, or `Justification`, so it cannot reuse `Network` scoring methods directly.

## What the observations show

- Scoring symbols exist in two domain paths:
  - `reasons/network.py:294` — `"Higher score = more entrenched = harder to retract."`
  - `reasons/network.py:305` — `score = 0`
  - `reasons/network.py:320` — `"# Metadata-based type scoring"`
  - `reasons/pg.py:3342` — `score = 0`

- The backend architecture supports both SQLite-style and PostgreSQL-native paths:
  - `reasons/api.py:185` — `"""Dispatch a call to the PostgreSQL backend."""`
  - `reasons/api.py:2446` and many others build `backend = dict(db_path=db_path, pg_conninfo=pg_conninfo, ...)`

- `reasons/storage.py` is SQLite persistence for `Network`:
  - It imports `Network` from `reasons.network`.
  - `Storage.save()` writes `node.truth_value`, metadata, justifications, etc.
  - It does not appear to contain scoring logic itself.

- `reasons/pg.py` is a PostgreSQL-native API:
  - It imports `json`, `re`, `deque`, `datetime`, `combinations`.
  - It does **not** import `Network`, `Node`, or `Justification`.
  - It therefore must reimplement domain operations natively, including whatever is at `reasons/pg.py:3342`.

- Test coverage is unclear:
  - `tests/test_backtracking.py:218` contains `"""Entrenchment scoring prefers retracting speculation over evidence."""`
  - However, `locate_tests_covering_scoring_behavior` returned `matches: []`, which conflicts with the earlier match. The actual test body was not captured, so coverage cannot be confirmed.

## Assessment

The scoring logic can likely be centralized, provided the scoring calculation is a pure function over node metadata, source fields, justifications, and possibly dependency context.

A reasonable shape would be:

- Add a shared module such as `reasons/scoring.py`.
- Move entrenchment / type / confidence / rank calculation there.
- Expose functions that accept normalized context, e.g. a dict with `metadata`, `source`, `source_hash`, `date`, `justifications`, and maybe `dependents`.
- Have `Network` call the shared helper from its scoring method around `reasons/network.py:294-320`.
- Have `PgApi` fetch only the required columns and call the same helper around `reasons/pg.py:3342`.
- Keep `reasons/storage.py` out of it; it should persist results, not compute domain scores.

This would prevent drift between the in-memory and PostgreSQL-native paths. The main caveat is that `PgApi` is SQL-native and does not import `Network`, so centralization requires a small adapter layer rather than direct method reuse. If scoring later needs to run inside SQL for performance, the shared Python helper can still define the canonical algorithm, with a stored/materialized score or SQL function kept in sync.

However, the observations do **not** show the actual scoring bodies at `reasons/network.py:294-320` or `reasons/pg.py:3342`, so we cannot confirm whether both implementations are algorithmically identical. We also lack the body of `tests/test_backtracking.py:218`. Those are the main missing pieces before making the change.

## Topics to Explore

- [file] `reasons/network.py` — Inspect lines around 280–330 to identify the scoring method, its inputs, and whether it depends only on metadata/justifications or also on graph state.
- [file] `reasons/pg.py` — Inspect around line 3342 to compare the PostgreSQL-native scoring calculation with the `Network` version.
- [file] `tests/test_backtracking.py` — Review the entrenchment scoring test near line 218 and reconcile it with the empty test-locator result.
- [general] `scoring-helper-extraction` — Design a pure `reasons/scoring.py` API plus adapters for `Network` and `PgApi`.
- [file] `reasons/storage.py` — Confirm that SQLite storage only persists truth values and metadata and does not need to call scoring directly.

## Beliefs

- `scoring-symbols-exist-in-network-and-pg` — `reasons/network.py` lines 294–320 and `reasons/pg.py` line 3342 contain score-related code.
- `sqlite-storage-delegates-to-network` — `reasons/storage.py` imports `Network` and persists `truth_value`; its observed code does not compute scores.
- `pg-api-lacks-network-import` — `reasons/pg.py` imports do not include `Network`, `Node`, or `Justification`, so it cannot reuse `Network` scoring directly.
- `shared-scoring-requires-adapter` — SQLite stores metadata as `metadata_json` and PostgreSQL stores it as `JSONB`, so a centralized scorer needs normalized node/justification context.
- `entrenchment-test-coverage-unverified` — `tests/test_backtracking.py:218` mentions entrenchment scoring, but the test locator returned zero matches, leaving exact coverage unclear.
