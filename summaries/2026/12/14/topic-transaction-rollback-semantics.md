---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Establish whether the PG backend uses savepoints, `ROLLBACK`, or a dry-read pattern for `what_if_*`, since the absence of rollback assertions is only meaningful if rollback is a real invariant.

# PG `what_if_*` transaction semantics

## What the observations establish

The PG backend defines `what_if_retract` at `reasons/pg.py:439` and `what_if_assert` at `reasons/pg.py:484`. There is also an API-level surface in `reasons/api.py` at `reasons/api.py:512`, `reasons/api.py:580`, and `reasons/api.py:647`, but the key PG implementation methods are the two in `reasons/pg.py`.

The strongest signal is the transaction-primitive search:

- `search_transaction_primitives_in_pg_backend` found **zero** matches for `savepoint|rollback|begin_nested|dry[-_ ]?read|read[-_ ]?only` in the PG backend.
- `search_transaction_primitives_repo_wide` found **zero** matches for `savepoint|rollback|begin_nested|dry[-_ ]?read` repo-wide.

If those searches are reliable, they argue strongly that the PG backend does **not** implement `what_if_*` by opening a savepoint and issuing `ROLLBACK`. There is no evidence of explicit transaction rollback machinery anywhere in the searched code.

However, the observations do **not** conclusively prove a dry-read implementation. We only have signatures for `reasons/pg.py:439` and `reasons/pg.py:484`; the method bodies and any helper functions are missing. The provided `read_pg_backend` observation also points at `reasons_lib/pg.py`, which is only a two-line re-export:

```python
from reasons.pg import *  # noqa: F401,F403
```

So the actual PG backend implementation was not included in that read. We cannot see whether the `what_if_*` methods issue only `SELECT` queries, call a dry-run propagation helper, or perform writes followed by some other cleanup mechanism.

There is also an inconsistency worth flagging: `locate_what_if_usage_in_tests` reports zero `what_if_` matches in tests, but the provided `tests/test_pg.py` excerpt clearly contains:

- `tests/test_pg.py::TestWhatIf::test_what_if_retract_cascade`
- `tests/test_pg.py::TestWhatIf::test_what_if_retract_no_mutation`
- calls such as `pg_api.what_if_retract("a")` and `pg_api.what_if_assert("a")`

That makes the negative test-location result unreliable, and it slightly reduces confidence in the transaction-primitive search results as well.

## What the tests actually verify

`tests/test_pg.py::TestWhatIf::test_what_if_retract_no_mutation` is mechanism-agnostic:

```python
pg_api.what_if_retract("a")
status = pg_api.get_status()
assert status["in_count"] == 2
```

It proves only that the final observable state is unchanged after `what_if_retract`. It would pass equally if the method were implemented as:

1. a dry-read simulation with no writes, or
2. a real mutation followed by `ROLLBACK`, or
3. writes against a temporary structure that is discarded.

The other `TestWhatIf` cases verify behavior such as cascade depth, `already_out`, not-found handling, and assert restoration behavior, but they do not inspect transaction boundaries.

So the **absence of rollback assertions is not meaningful as a rollback-invariant check unless we first establish that rollback is the intended mechanism**. Current evidence says rollback is probably not the mechanism, because there are no transaction-primitive matches. The meaningful invariant is instead:

> `what_if_*` must not cause persistent mutation.

The existing test verifies that invariant only at final-state level.

## Provisional conclusion

Based on the supplied observations:

- Explicit savepoints and `ROLLBACK` are **not evidenced** and appear absent from the PG backend and repo-wide search.
- A dry-read/dry-simulation implementation is **plausible and consistent** with the no-mutation test and absence of transaction primitives, but it is **not proven** because the actual bodies of `PgApi.what_if_retract` and `PgApi.what_if_assert` are missing.
- Before treating “no rollback assertions” as a test gap, inspect `reasons/pg.py` around lines 439–520 and any helpers they call. If those methods contain only read queries and in-memory simulation, then rollback is not a real invariant. If they contain writes, the missing rollback assertions matter.

## Topics to Explore

- [function] `reasons/pg.py:PgApi.what_if_retract` — Inspect the body to confirm whether it only performs reads and computes a simulated cascade.
- [function] `reasons/pg.py:PgApi.what_if_assert` — Check whether assertion what-if logic mutates rows or simulates restoration in memory.
- [file] `reasons/pg.py` — Review the actual PG backend source rather than the `reasons_lib/pg.py` re-export wrapper.
- [general] `what-if-side-effect-test-strategy` — Decide whether tests should assert “no write SQL executed” or merely “final state unchanged”.
- [function] `reasons/api.py:what_if_retract` — Confirm how the API-level function dispatches to PG versus SQLite backends.

## Beliefs

- `pg-what-if-methods-exist-at-lines-439-and-484` — `PgApi.what_if_retract` and `PgApi.what_if_assert` are defined in `reasons/pg.py` at lines 439 and 484.
- `repo-wide-search-finds-no-explicit-transaction-primitives` — The observed case-insensitive search found zero matches for savepoint, rollback, begin_nested, or dry-read patterns repo-wide.
- `what-if-no-mutation-test-checks-final-status-only` — `tests/test_pg.py::TestWhatIf::test_what_if_retract_no_mutation` verifies `get_status()["in_count"] == 2` after the call rather than asserting rollback behavior.
- `pg-backend-read-returned-wrapper-not-implementation` — `read_pg_backend` returned `reasons_lib/pg.py`, which only re-exports `from reasons.pg import *`.
- `what-if-test-location-result-contradicts-pg-test-excerpt` — The observation reporting zero `what_if_` test matches conflicts with the provided `tests/test_pg.py` excerpt containing `TestWhatIf` and `what_if_retract` calls.
