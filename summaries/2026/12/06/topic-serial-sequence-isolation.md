---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Check whether tests assert on `rms_justifications.id` or `rms_propagation_log.id` and therefore depend on shared PostgreSQL sequences.

No. Based on the provided observations, there is no evidence that tests assert on `rms_justifications.id` or `rms_propagation_log.id`, and no test references PostgreSQL sequence functions. Therefore, the tests do not appear to depend on shared PostgreSQL sequence values.

Key evidence:

- `search_tests_for_id_assertions` returned `total_count: 0` for patterns covering `.id ==`, `["id"] ==`, and `['id'] ==`.
- `search_tests_for_sequence_usage` returned `total_count: 0` for `nextval|currval|lastval|setval|pg_get_serial_sequence`.
- The only test-file references to these tables found by the broader search are cleanup loops:
  - `tests/conftest.py:35` lists `rms_propagation_log`, `rms_justifications`, etc.
  - `tests/test_pg.py:557` has the same table list.
  - In `tests/conftest.py`, this is followed by cleanup using `DELETE FROM {table} WHERE domain_id = %s`, not by ID assertions.
- Visible tests in `tests/test_pg.py`, such as `TestAddNode.test_add_premise`, assert logical fields like `node_id`, `truth_value`, and `type`, not database row IDs.
- Production code does use `rms_justifications.id` internally, e.g. `reasons/pg.py:1483` (`DELETE FROM rms_justifications WHERE id = %s`) and `reasons/pg.py:1666` (`SELECT id, outlist FROM rms_justifications ...`), but those are implementation details, not test assertions.

One inconsistency worth noting: the targeted searches for `rms_justifications` and `rms_propagation_log` in tests report zero matches, while the broader schema/code search finds cleanup references in `tests/conftest.py:35` and `tests/test_pg.py:557`. Regardless of that search-scope discrepancy, the found test references are cleanup statements, not assertions on generated IDs.

The observations are insufficient to confirm whether the two tables actually share a PostgreSQL sequence, because the full DDL for the `id` columns at `reasons/pg.py:41` and `reasons/pg.py:61` is not included. But the test dependency question is answerable: the provided evidence shows no test dependency on those ID values.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the full `CREATE TABLE` DDL around lines 41 and 61 to see the `id` column definitions, defaults, and whether any sequence is shared.
- [file] `tests/conftest.py` — Verify the `pg_api` fixture’s unique `domain_id` isolation and cleanup behavior around lines 17-38.
- [file] `tests/test_pg.py` — Review the full test file for any raw row-ID assertions not caught by the regex, including cleanup logic near line 557.
- [function] `tests/conftest.py:pg_api` — Confirm how fixture setup and teardown isolate test data by `domain_id`.
- [general] `postgres-sequence-isolation` — Explore whether production code or DB constraints rely on shared sequence behavior even if tests do not assert on it.

## Beliefs

- `tests-do-not-assert-row-ids` — The provided searches found no test assertions on `rms_justifications.id` or `rms_propagation_log.id`.
- `test-cleanup-uses-domain-id` — Test cleanup deletes from both tables using `domain_id`, not sequence-generated row IDs.
- `tests-do-not-use-sequence-functions` — No tests reference `nextval`, `currval`, `lastval`, `setval`, or `pg_get_serial_sequence`.
- `pg-fixture-isolates-by-unique-domain-id` — The `pg_api` fixture creates a unique `domain_id` per test and removes rows for that domain.
- `sequence-sharing-is-not-observable-from-ddl-excerpts` — The provided DDL excerpts do not include full `id` column definitions, so shared-sequence status cannot be confirmed from the observations.
