---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Check whether every data source needed by `api.report_gated` has a portable API path or `PgApi` method.

## Verdict

The observations are **not sufficient** to certify that every data source needed by `api.report_gated` has a portable API path or `PgApi` method.

The critical implementation is `reasons/api.py:4487` (`def report_gated(`), but the provided `reasons/api.py` excerpt only covers lines 1–400. The usage list confirms that `api.report_gated` imports and calls the core report generator:

- `reasons/api.py:4499` — `from .report_gated import report_gated as _report_gated`
- `reasons/api.py:4536` — `report = _report_gated(`

But it does **not** show how `api.report_gated` gathers `gated_data`, `retracted_premises`, `blocker_details`, `in_count`, or `out_count`.

## What `report_gated` actually needs

The core function at `reasons/report_gated.py:161` is DB-agnostic:

```python
def report_gated(gated_data, retracted_premises, blocker_details,
                 in_count, out_count, model="", timeout=300):
```

From its helpers:

- `_build_structured_report` reads `gated_data["blocker_count"]`, `gated_data["gated_count"]`, and `gated_data.get("blockers", {})`.
- Each blocker contains `text` and a `gated` list of beliefs with `id` and `text`.
- `retracted_premises` items require `id`, `text`, `retract_reason`, and `dependent_count`.
- `blocker_details` maps blocker IDs to details such as `dependent_count`.
- When `model` is set, `generate_report` calls `reasons.llm.invoke_model`; that is an LLM dependency, not a database data-source portability issue.

So the portability question is mostly about the missing body of `api.report_gated`, not about `reasons/report_gated.py` itself.

## Portable API / `PgApi` evidence

The codebase pattern is:

- `reasons/api.py:_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` imports `PgApi` and calls `getattr(pg, method_name)(**kwargs)`.
- `PgApi` is defined at `reasons/pg.py:98`.
- Some API functions, such as `init_db`, `ensure_namespace`, `list_namespaces`, and `add_node`, branch on `pg_conninfo` and dispatch to `PgApi`.

However, the observations show:

- There is **no observed `def report_gated` in `reasons/pg.py`**. The symbol search found only `reasons/report_gated.py:161` and `reasons/api.py:4487`.
- The observed test usages call `api.report_gated(db_path=db)` and do not show a `pg_conninfo` argument.
- The search for the literal string `"portable"` found only unrelated documentation/test references; the actual portable mechanism in this API is the `pg_conninfo` / `_pg_dispatch` pattern, not the word "portable".

A direct `PgApi.report_gated` method is therefore not evidenced. But that alone does not prove the data sources are non-portable, because `api.report_gated` could compose lower-level portable API functions or call existing `PgApi` methods such as blocker/retraction/dependency listing methods.

## Missing information

To answer definitively, inspect:

- `reasons/api.py` lines around 4487–4545, especially the body of `report_gated`.
- Whether `api.report_gated` accepts `pg_conninfo` and `domain_id`.
- Whether it calls `_pg_dispatch`, existing portable `api.*` functions, or directly uses `Storage` / `sqlite3`.
- The complete method list of `PgApi` in `reasons/pg.py`.
- Any helper functions used to fetch active blockers, retracted premises, and dependent counts, and whether those helpers have `pg_conninfo` branches.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full `report_gated` implementation around lines 4487–4545 to see how it gathers gated_data, retracted_premises, blocker_details, and counts.
- [function] `reasons/api.py:report_gated` — Verify whether it accepts `pg_conninfo`/`domain_id` and whether it uses `_pg_dispatch` or other portable API functions.
- [file] `reasons/pg.py` — Inventory `PgApi` methods after line 98 to determine which required data sources have PostgreSQL equivalents.
- [function] `reasons/cli.py:cmd_report_gated` — Check how the CLI wires `api.report_gated` and whether it passes a PostgreSQL connection path.
- [general] `report-gated-data-source-portability` — Trace active blockers, retracted premises, dependent counts, and IN/OUT counts to either a portable `api.*` function or a `PgApi` method.

## Beliefs

- `report-gated-core-is-db-agnostic` — `reasons/report_gated.py:report_gated` accepts pre-collected data and does not itself open or query a database.
- `api-report-gated-delegates-to-report-gated-core` — `reasons/api.py:report_gated` imports `report_gated` as `_report_gated` at line 4499 and calls it at line 4536.
- `pg-dispatch-uses-pgapi-method-lookup` — `reasons/api.py:_pg_dispatch` calls `getattr(pg, method_name)(**kwargs)` on `reasons.pg.PgApi`.
- `pgapi-report-gated-method-is-not-observed` — The provided symbol search shows `report_gated` definitions only in `reasons/report_gated.py:161` and `reasons/api.py:4487`, not in `reasons/pg.py`.
- `observed-report-gated-tests-use-db-path` — The listed test usages call `api.report_gated(db_path=db)` and do not show a `pg_conninfo` argument.
