---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Enumerate actual `what_if_*` function names and decide whether to maintain them explicitly or auto-discover them.

## Summary

Enumerating the actual `what_if_*` surface yields **three public functions and two backend methods**, plus several helpers that merely contain `what_if_` in their names.

### Actual `what_if_*` functions (defined)

| Kind | Location | Signature |
|---|---|---|
| module function | `reasons/api.py:512` | `what_if_retract(node_id, db_path=..., ...)` |
| module function | `reasons/api.py:580` | `what_if_assert(node_id, db_path=..., ...)` |
| module function | `reasons/api.py:647` | `what_if_supersede(old_id, new_text, new_id=None, ...)` |
| method | `reasons/pg.py:439` | `PgApi.what_if_retract(self, node_id)` |
| method | `reasons/pg.py:484` | `PgApi.what_if_assert(self, node_id)` |

### Near-misses (should NOT be picked up by naive `startswith("what_if_")`)

- `reasons/cli.py:373` — `_print_what_if_results(...)` (underscore prefix; formatting helper)
- `reasons/pg.py:529` — `_collect_what_if_results(...)` (underscore prefix; result collation helper for the two Pg methods)
- Tests: `tests/test_mcp_server.py:179` `test_what_if_retract`, `:185` `test_what_if_assert`, `:368` `test_what_if_supersede`, and two error-path tests at `:376`/`:381`. These have a `test_` prefix, so `startswith("what_if_")` also excludes them.

### Call sites that already hard-code each name

- CLI: `reasons/cli.py:419` (`api.what_if_retract`), `:430` (`api.what_if_supersede`), `:437` (`api.what_if_assert`)
- MCP server: `reasons/mcp_server.py:190` (`api.what_if_assert`), `:194` (`api.what_if_supersede`), `:197` (`api.what_if_retract`)
- Internal API reuse: `reasons/api.py:5340` and `:6068` call `what_if_retract(...)`; `:6152` calls `what_if_supersede(...)`
- Test: `tests/test_import_agent.py:100` calls `api.what_if_retract(...)`

### The string-dispatch coupling

`reasons/api.py:524`, `:591`, `:659` pass the literal string names to `_pg_dispatch`:

```python
return _pg_dispatch(pg_conninfo, domain_id, "what_if_retract", ...)
return _pg_dispatch(pg_conninfo, domain_id, "what_if_assert", ...)
return _pg_dispatch(pg_conninfo, domain_id, "what_if_supersede", ...)
```

This means "the set of `what_if_*` functions" is *already* implicitly enumerated in three coordinated places per operation: the api module function, the string passed to `_pg_dispatch`, and the `PgApi` method. Notably, **`PgApi` defines `what_if_retract` and `what_if_assert` but no `what_if_supersede`** — the third dispatch targets a method that the observations don't show as existing. That's a concrete gap, whether it's a latent bug or handled specially inside `_pg_dispatch` is unclear from the data.

## Decision: maintain explicitly

Recommendation: **keep the list explicit** rather than auto-discover.

Reasons drawn from the observations:

1. **The set is tiny and stable (3).** Three name entries are cheaper to keep in a single list than to defend an auto-discover pipeline against false positives.
2. **Signatures are heterogeneous.** `what_if_retract`/`what_if_assert` take `(node_id, db_path, ...)`; `what_if_supersede` adds `new_text` and `new_id`. Both the CLI (`reasons/cli.py:419/430/437`) and the MCP server (`reasons/mcp_server.py:190/194/197`) already write per-function argument parsing. Auto-discovery would need per-name metadata (schema, args) anyway, so it wouldn't reduce boilerplate — it would just replace a static list with an annotation registry.
3. **Backend correspondence is manual regardless.** Every call funnels through `_pg_dispatch(..., "what_if_name", ...)`. You can't auto-derive that string from a discovered attribute without duplicating the same list in the dispatch layer, and the current data shows a real inconsistency (`what_if_supersede` is missing from `PgApi`), which is exactly the kind of thing a *checked explicit list* would surface.
4. **Two prefix-similar helpers already exist** (`_print_what_if_results`, `_collect_what_if_results`), plus `test_what_if_*` methods. Auto-discovery based on `startswith("what_if_")` handles them today only because of the underscore/test prefixes, but it silently couples the public surface to `api.py`'s import graph — an internal refactor could expose a private helper with no one noticing.

Practical shape: maintain an explicit tuple in `reasons/api.py`, e.g. `WHAT_IF_FUNCTIONS = ("what_if_retract", "what_if_assert", "what_if_supersede")`, and have tests assert:
- each name dispatches to an existing `PgApi` method (catches the missing `what_if_supersede` today),
- each name has a CLI handler and MCP tool.

## What's missing / insufficient to decide with certainty

- **`PgApi.what_if_supersede` is not present** in the pg.py matches, yet `api.py:659` dispatches to it. The behavior of `_pg_dispatch` on a missing method is not shown — it may raise `AttributeError`, or there may be a fallback. This matters for the "explicit vs auto" call because an explicit list would let you assert backend coverage; auto-discovery would not.
- **`find_what_if_tests` returned `total_count: 0`** despite `tests/test_mcp_server.py:179/185/368` clearly matching `what_if_`. The query is either scoped to a directory that excludes `tests/` or is broken. Don't rely on it as ground truth.
- **No registry/manifest file is shown.** Without it we can't tell whether the MCP tool names are already declared in one place (in which case explicit maintenance is trivial) or scattered across decorators.
- **The body of `_pg_dispatch` is not shown**, so we can't confirm whether it validates the target method exists before calling it.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — Determines whether a missing `what_if_supersede` method on `PgApi` raises or degrades gracefully; drives whether an explicit registry should include backend-capability metadata.
- [file] `reasons/pg.py` — Confirm the absence of `what_if_supersede` on `PgApi` and whether `_collect_what_if_results` (line 529) can be reused for a supersede implementation.
- [file] `reasons/mcp_server.py` — Check how the three `what_if_*` tools are declared (decorator vs explicit dict) to see if a single registry already exists.
- [function] `reasons/cli.py:_print_what_if_results` — The formatting layer needs to understand the result schema produced by all three `what_if_*` operations; any new `what_if_*` must produce a compatible dict.
- [general] `what-if-surface-tests` — Design the guard tests (name → `PgApi` method, name → CLI handler, name → MCP tool) that make an explicit registry self-checking.

## Beliefs

- `what-if-functions-total-three` — Exactly three public `what_if_*` functions are defined: `what_if_retract` (`api.py:512`), `what_if_assert` (`api.py:580`), `what_if_supersede` (`api.py:647`).
- `pg-api-missing-what-if-supersede` — `PgApi` defines `what_if_retract` (`pg.py:439`) and `what_if_assert` (`pg.py:484`) but the observations show no `what_if_supersede` method, while `api.py:659` dispatches to `"what_if_supersede"`.
- `what-if-api-requires-pg-dispatch-string` — Each module-level `what_if_*` function in `api.py` calls `_pg_dispatch(..., "<function_name>", ...)`, coupling the function name to a string literal that must match a `PgApi` method.
- `what-if-surface-consumed-by-cli-and-mcp` — Each `what_if_*` function is invoked directly by both `reasons/cli.py` (lines 419, 430, 437) and `reasons/mcp_server.py` (lines 190, 194, 197), so the surface is already explicit at two consumer sites.
- `what-if-test-query-inconsistent` — The `find_what_if_tests` query returned zero matches despite `tests/test_mcp_server.py` containing `test_what_if_retract`, `test_what_if_assert`, and `test_what_if_supersede`, indicating the query scope or pattern is unreliable.
