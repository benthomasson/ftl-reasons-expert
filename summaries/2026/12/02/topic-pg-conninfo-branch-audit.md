---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Compare all 236 `pg_conninfo` references against actual `PgApi` methods to find dispatch branches without real implementations.

## Verdict

A complete “236 references vs. real `PgApi` methods” audit **cannot be completed from the supplied observations**. The observations only show:

- 30 of the reported **246** `pg_conninfo` matches in `reasons/api.py`
- only the first **500 of 3,736 lines** of `reasons/pg.py`
- a failed `list_pg_method_definitions` result that returned **0** matches for `def ` even though the first 500 lines visibly contain many methods
- mocked tests in `tests/test_pg_dispatch.py`, which do **not** prove real `PgApi` implementations exist

So the correct conclusion is: **the data is sufficient to identify the audit methodology and some high-risk branches, but not sufficient to certify which dispatch branches lack real implementations.**

Also note a count mismatch: the prompt says **236**, but `locate_pg_conninfo_references.total_count` is **246**. That should be resolved before finalizing any audit.

## What the observations establish

`reasons/api.py:184` defines the dispatch helper:

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):
```

`reasons/api.py:187` opens `PgApi`:

```python
with PgApi(pg_conninfo, domain_id) as pg:
```

The public API wrappers branch on `pg_conninfo` and call `_pg_dispatch` with a method name. For example:

- `reasons/api.py:203-204` dispatches `"init_db"`
- `reasons/api.py:226-227` dispatches `"ensure_namespace"`
- `reasons/api.py:251-252` dispatches `"list_namespaces"`
- `reasons/api.py:312-315` dispatches `"add_node"`
- `reasons/api.py:431-434` dispatches `"add_justification"`
- `reasons/api.py:484-485` dispatches `"retract_node"`
- `reasons/api.py:523-524` dispatches `"what_if_retract"`
- `reasons/api.py:590-591` dispatches `"what_if_assert"`
- `reasons/api.py:658-659` dispatches `"what_if_supersede"`

The real `PgApi` class is in `reasons/pg.py:98`. The first 500 lines show implementations for:

- `init_db`
- `add_node`
- `add_justification`
- `retract_node`
- `assert_node`
- `what_if_retract`
- `what_if_assert`

The first 500 lines do **not** show definitions for:

- `ensure_namespace`
- `list_namespaces`
- `what_if_supersede`

But `reasons/pg.py` is 3,736 lines long, and `add_node` calls `self.ensure_namespace(...)`, so absence from the first 500 lines is **not** evidence of absence from the class.

## Partial comparison table

| Dispatch name observed in `reasons/api.py` | Evidence in supplied `PgApi` data | Status |
|---|---|---|
| `init_db` | Visible in `reasons/pg.py` head | Implemented in visible data |
| `ensure_namespace` | Not in first 500 lines; called by `add_node` | Needs full-file verification |
| `list_namespaces` | Not in first 500 lines | Needs full-file verification |
| `add_node` | Visible in `reasons/pg.py` head | Implemented in visible data |
| `add_justification` | Visible in `reasons/pg.py` head | Implemented in visible data |
| `retract_node` | Visible in `reasons/pg.py` head | Implemented in visible data |
| `what_if_retract` | Visible in `reasons/pg.py` head | Implemented in visible data |
| `what_if_assert` | Visible in `reasons/pg.py` head | Implemented in visible data |
| `what_if_supersede` | Not in first 500 lines | Needs full-file verification |

The tests also exercise dispatch names such as `get_status`, `show_node`, `import_json`, `import_beliefs`, `import_agent`, `sync_agent`, `hash_sources`, and `check_stale`, but those tests patch `reasons.pg.PgApi` with `MagicMock`. A `MagicMock` creates arbitrary attributes on access, so these tests would still pass even if the real `PgApi` class lacked the method.

## Why this matters

A missing method in a `pg_conninfo` branch becomes a runtime failure only if `_pg_dispatch` resolves `method_name` dynamically, e.g. via `getattr(pg, method_name)(**kwargs)`. The body of `_pg_dispatch` after line 187 is not supplied, so the exact failure mode is unknown. It may use `getattr`, an explicit map, or a controlled error path.

To complete the audit, extract all `_pg_dispatch(..., "<method>", ...)` method names from `reasons/api.py`, extract all `PgApi` method definitions from the full `reasons/pg.py`, and diff the sets. That AST-based diff is more reliable than text matching because `pg_conninfo` appears in signatures, `if` checks, and dispatch calls.

## Topics to Explore

- [file] `reasons/api.py` — All 246 `pg_conninfo` references and every `_pg_dispatch` call live here; the audit needs the complete file, not the first 30 matches.
- [file] `reasons/pg.py` — The real `PgApi` class spans 3,736 lines; a full method inventory is required to prove which dispatch names lack implementations.
- [function] `reasons/api.py:_pg_dispatch` — Determines how `method_name` is resolved on `PgApi` and what happens when the method does not exist.
- [general] `pg-dispatch-audit` — Build an AST-based comparison of dispatch method names in `reasons/api.py` against `PgApi` method definitions in `reasons/pg.py`.
- [general] `mock-spec-testing` — Use `MagicMock(spec=PgApi)` or `create_autospec(PgApi)` so tests fail when dispatch targets are missing from the real class.

## Beliefs

- `pg-conninfo-matcher-count-is-246` — The observed `pg_conninfo` matcher reports 246 matches, not the 236 stated in the prompt.
- `api-pg-branches-delegate-through-pg-dispatch` — Public API functions with `pg_conninfo` set delegate to `_pg_dispatch` in `reasons/api.py:184`.
- `pgapi-class-is-in-reasons-pg` — The real `PgApi` class is defined at `reasons/pg.py:98`; `reasons_lib/pg.py` only re-exports it.
- `dispatch-tests-use-magicmock` — `tests/test_pg_dispatch.py` patches `reasons.pg.PgApi` with `MagicMock`, so those tests do not verify real `PgApi` methods exist.
- `full-pgapi-inventory-not-supplied` — The observations include only the first 500 of 3,736 lines of `reasons/pg.py`, so a complete missing-method diff cannot be concluded from the provided data.
