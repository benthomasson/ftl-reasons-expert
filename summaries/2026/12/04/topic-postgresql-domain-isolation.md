---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Verify every `PgApi` query is scoped by `domain_id`, since the schema uses composite keys like `(id, domain_id)`.

## Verdict: Cannot verify from the observations supplied

The evidence in the observation set is **internally contradictory**, so a definitive answer to "is every `PgApi` query scoped by `domain_id`?" cannot be given. What follows is a breakdown of what is verifiable, what is not, and why.

## What the observations actually establish

### 1. The schema does use composite keys — confirmed

From `read_pg_head` (`reasons/pg.py:1-120`), the `SCHEMA` string defines:

| Table | Key definition |
|---|---|
| `rms_nodes` | `PRIMARY KEY (id, domain_id)` (line ~19) |
| `rms_justifications` | `id SERIAL PRIMARY KEY` plus `FOREIGN KEY (node_id, domain_id) REFERENCES rms_nodes(id, domain_id)` |
| `rms_nogoods` | `PRIMARY KEY (id, domain_id)` |
| `rms_propagation_log` | `id SERIAL PRIMARY KEY` plus `domain_id UUID NOT NULL` (no composite key) |
| `rms_network_meta` | `PRIMARY KEY (key, domain_id)` |

So the premise of the question is correct: `rms_nodes`, `rms_nogoods`, and `rms_network_meta` use `(id|key, domain_id)` composite keys, and `rms_justifications` is a child of `rms_nodes` via the composite FK.

### 2. `PgApi` is scoped to one domain at construction — confirmed

`PgApi.__init__(self, conninfo, domain_id)` stores `self.domain_id = str(domain_id)` (visible near line ~112 of `read_pg_head`). Every method can therefore thread `self.domain_id` into its SQL. This is the right shape for tenant scoping, but it does not prove the methods actually do so.

### 3. The class docstring asserts per-method transactions — confirmed

> "Each method executes as a SQL transaction. No in-memory Network object."

This confirms there is no cached full-network object that could bypass `domain_id` in SQL — but again, no guarantee every query includes it.

## What the observations fail to establish

### The grep layer is broken or mis-scoped

Every one of the five `grep_*` observations returned **zero matches**, yet the `read_pg_head` content plainly contains the very tokens being searched for:

- `grep_domain_id_in_pg` → 0 matches, but `domain_id` appears at least twice in schema lines 10–19 and again in `__init__` around line 112.
- `grep_select_statements_pg` → 0 matches, but this is a 3,736-line SQL-backed module.
- `grep_where_clauses_pg` → 0 matches, same problem.
- `grep_pgapi_queries_reasons` → 0 matches, but line 98 defines `class PgApi:`.

**Conclusion:** the grep results are unusable. Either the pattern/path/scope was wrong, or the search tool did not actually run against `reasons/pg.py`. We therefore have **zero visibility into any SQL statement bodies**.

### Coverage is far too shallow

- `read_pg_head` returned only lines **1–120** of a **3,736-line** file. All method bodies (the actual SQL) are in the unread ~3,600 lines.
- `read_test_pg` returned only lines **1–80** of a **1,313-line** file. The visible tests exercise add/retract/derivation semantics, but none of them construct two `PgApi` instances with different `domain_id`s to assert cross-tenant isolation.

### The visible tests do not test scoping

From the visible slice of `tests/test_pg.py`, the `pg_api` fixture is presumably seeded with a single `domain_id`. There is no assertion like "a node added under domain A is invisible to a `PgApi` constructed with domain B." So the test suite, *as observed*, does not prove the invariant.

## What would settle this question

1. **Full read of `reasons/pg.py`**, especially each `PgApi` method — inspect every `execute(...)` / `executemany(...)` call and confirm the SQL string (a) references `domain_id` in `WHERE`/`VALUES`/`ON CONFLICT`, and (b) binds `self.domain_id` (or `%s`, ...` with it in the args tuple).
2. **Full read of `tests/test_pg.py`** and especially `tests/conftest.py`, to find (or confirm the absence of) a two-tenant isolation test.
3. **Working grep.** Re-run the five searches against `reasons/pg.py` and verify each hit. A first sanity check: does `grep "class PgApi" reasons/pg.py` return line 98? Given the observation data, it currently does **not**, which proves the tooling itself is suspect.

Until those three are done, the correct engineering posture is: **treat the "every query is domain-scoped" invariant as unverified**, and add a test that constructs two `PgApi` instances against different `domain_id`s and asserts non-interference on every read/write path.

## Topics to Explore

- [function] `reasons/pg.py:PgApi` — Inspect every method body (lines 98–3736) for how `self.domain_id` is threaded into SQL; this is the core of the verification.
- [file] `reasons/pg.py` — Full read is required; the observation only covered the first 120 of 3,736 lines.
- [file] `tests/conftest.py` — Determine how the `pg_api` fixture is initialized and whether any test parameterizes `domain_id` for isolation checks.
- [file] `tests/test_pg.py` — Read beyond line 80 to confirm whether a cross-domain isolation test exists anywhere in the 1,313-line suite.
- [general] `grep-tooling-sanity-check` — The five grep observations returned 0 for tokens visibly present in `read_pg_head`; the tooling scope/pattern must be validated before any negative grep result is trusted.

## Beliefs

- `pgapi-schema-uses-composite-keys` — `reasons/pg.py` defines `PRIMARY KEY (id, domain_id)` on `rms_nodes`, `rms_nogoods`, and `rms_network_meta`, and `FOREIGN KEY (node_id, domain_id)` on `rms_justifications`.
- `pgapi-instance-is-domain-scoped` — `PgApi.__init__` requires a `domain_id` argument and stores `self.domain_id = str(domain_id)` on every instance.
- `pgapi-uses-one-transaction-per-method` — The class docstring at `reasons/pg.py:98` states each method executes as a SQL transaction with no in-memory `Network` object.
- `propagation-log-lacks-composite-key` — `rms_propagation_log` carries `domain_id` but has only `id SERIAL PRIMARY KEY`, so it is not composite-keyed and cannot enforce per-domain uniqueness of log rows.
- `grep-observations-contradict-file-content` — `grep_domain_id_in_pg` reports 0 matches despite `domain_id` appearing in the first 120 lines of `reasons/pg.py`, indicating the grep layer is broken or mis-scoped.
- `visible-tests-do-not-assert-isolation` — The first 80 lines of `tests/test_pg.py` use a single `pg_api` fixture and contain no two-domain non-interference assertion.
