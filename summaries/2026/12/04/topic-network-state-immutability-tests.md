---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search for assertions on node/edge counts, equality, snapshots, or transaction rollback after `what_if_*` calls.

# Explanation: Searching for Count/Equality/Snapshot/Rollback Assertions After `what_if_*`

## What the search was trying to answer

The goal was to determine whether tests exercise `what_if_*` calls and then verify invariants on the graph — i.e. that node/edge counts change by the expected amount, that specific equality assertions hold, that graph snapshots match, or that the underlying transaction was rolled back so the database was left untouched.

## What the observations show

### 1. `what_if_*` is well represented in source and tests
- Definitions live in `reasons/pg.py`:
  - `what_if_retract` at **line 439**
  - `what_if_assert` at **line 484**
  - shared helper `_collect_what_if_results` at **line 529**
- Public API wrappers in `reasons/api.py`:
  - `what_if_retract` (**line 512**), `what_if_assert` (**line 580**), `what_if_supersede` (**line 647**)
  - These dispatch through `_pg_dispatch` (lines 524, 591, 659).
- Call sites also exist in `reasons/mcp_server.py` (lines 190, 194, 197) and `reasons/cli.py` (lines 419, 430, 437).
- Tests for `what_if_*` are present in `tests/test_mcp_server.py` at lines **179, 185, 191, 368, 376, 381** and in `tests/test_import_agent.py` at line **100**.

So the feature itself is defined, wrapped, exposed via MCP/CLI, and has test entries.

### 2. The targeted assertion searches returned **zero** matches
Three search probes were run against test code (presumably):

| Search intent | Pattern | Result |
|---|---|---|
| Count/equality assertions on node/edge | `assert .*(node\|edge\|count\|len\()` | **0 matches** |
| Snapshot assertions | `snapshot` | **0 matches** |
| Rollback / transaction assertions | `rollback\|transaction` | **0 matches** |

Per these observations, **no test in the searched scope asserts on**:
- node/edge counts after `what_if_*`,
- equality of graph shape before/after,
- graph snapshots,
- transactional rollback behavior.

Consequently, the `what_if_*` tests present at `tests/test_mcp_server.py:179–381` appear to assert only on the returned result payload (the "what-if" diff that `_collect_what_if_results` produces), **not** on the persisted state of the database.

### 3. A critical inconsistency in the observations
- `locate_what_if_definitions_and_calls` found `what_if_` matches inside `tests/test_mcp_server.py` (lines 179, 185, 191, 368, 376, 381).
- `locate_what_if_usage_in_tests` — the same pattern `what_if_` restricted to tests — reports **`total_count: 0`**, with `matches: []`.

These two probes contradict each other. Either:
- the second probe was run with a narrower scope (e.g., a different test glob or directory) and effectively missed `tests/test_mcp_server.py`, or
- the search tooling has a bug/scope mismatch.

Because of this, the "no count/equality/snapshot/rollback assertions" conclusion should be treated as **provisional** — those probes may have simply skipped the test files that contain the `what_if_*` tests.

### 4. What the implementation suggests about rollback semantics
The presence of `_collect_what_if_results(self, cur, changed, before, source_id)` in `reasons/pg.py:529` — called from both `what_if_retract` (line 470) and `what_if_assert` (line 515) — tells us the affected node IDs (`changed`, `before`) are diffed inside a transaction context and returned as a result. That implies the real side-effect safety is exercised through the connection/transaction layer, but **we did not observe any test that asserts the transaction was rolled back** or that row counts were unchanged.

In other words: the code takes a "before" snapshot internally (the `before` argument), but no test in the searched scope verifies that "before == after" for the persisted graph.

## Summary

- `what_if_*` functions are defined in `reasons/pg.py` (439, 484, 529), wrapped in `reasons/api.py` (512, 580, 647), exposed via MCP/CLI, and have test entry points in `tests/test_mcp_server.py` and `tests/test_import_agent.py`.
- The specific probes for **count/equality, snapshot, and rollback assertions** all returned zero matches — suggesting no such invariants are currently asserted.
- However, the two `what_if_` test searches are mutually contradictory (`6 matches` vs `0 matches`), so the "no assertions" conclusion is **not reliable** as stated. The search scope likely needs to be confirmed before drawing conclusions.
- The implementation's `_collect_what_if_results` helper does compute a "before" snapshot internally, but no test appears to assert that the persisted DB was left unchanged.

**What's missing:** the actual bodies of the tests at `tests/test_mcp_server.py:179–381` and `tests/test_import_agent.py:100`, and any confirmation of whether the `what_if_*` implementations wrap their work in an explicit `BEGIN … ROLLBACK`/savepoint. Without those, we cannot state definitively whether rollback is asserted or merely assumed.

## Topics to Explore

- [file] `tests/test_mcp_server.py` — Inspect the assertions at lines 179–381; currently the only place `what_if_*` tests are known to exist, and needed to confirm the "no count/equality/snapshot/rollback" conclusion.
- [function] `reasons/pg.py:what_if_retract` — Read lines 439–529 to see whether the operation is wrapped in an explicit transaction/savepoint and how `before` is captured.
- [function] `reasons/pg.py:_collect_what_if_results` — Determines what the "before" and "changed" sets mean and whether any rollback check is implicit in their construction.
- [file] `tests/test_import_agent.py` — The line-100 call to `what_if_retract` is the only non-MCP test of the feature; check whether it asserts post-call DB state.
- [general] `transaction-rollback-semantics` — Establish whether the PG backend uses savepoints, `ROLLBACK`, or a dry-read pattern for `what_if_*`, since the absence of rollback assertions is only meaningful if rollback is a real invariant.

## Beliefs

- `what-if-api-wrappers-dispatch-to-pg-backend` — `reasons/api.py:what_if_retract|what_if_assert|what_if_supersede` all forward through `_pg_dispatch` into `reasons/pg.py`.
- `what-if-uses-shared-result-collector` — Both `what_if_retract` (pg.py:470) and `what_if_assert` (pg.py:515) call `_collect_what_if_results` (pg.py:529) to produce their result.
- `test-what-if-search-probes-are-inconsistent` — `locate_what_if_definitions_and_calls` reports 6 test matches while `locate_what_if_usage_in_tests` reports 0 for the same `what_if_` pattern, indicating a scope/tooling mismatch.
- `no-count-snapshot-rollback-assertions-observed` — The three targeted probes (`assert .*(node|edge|count|len\()`, `snapshot`, `rollback|transaction`) returned 0 matches in the searched test scope.
- `what-if-tests-covered-at-mcp-layer` — Each `what_if_*` variant has at least one entry in `tests/test_mcp_server.py` (`test_what_if_retract` at 179, `test_what_if_assert` at 185, `test_what_if_supersede` at 368), plus a missing-node error path at 191.
