---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Build a real call/reference graph for the API function and CLI handler rather than relying on literal searches.

# Building a real call/reference graph for the API and CLI

The observations you gathered already demonstrate *why* literal/grep-based analysis produces a wrong graph here. Three concrete failure modes are visible in the data, and each one requires AST-level resolution (imports → definitions → calls) plus handling for dynamic dispatch.

## Why literal searches fail in this codebase

**1. `api` is a module alias, not a symbol.**
`reasons/cli.py` has `from . import api` (visible in its `from_imports` as `{"module": "", "names": ["api"]}`). The search `find_api_symbol` for symbol `api` returns `count: 0` — there is no `def api` anywhere. Any graph that treats `api` as a search target will produce nothing, because every real edge is of the form `api.<fn>(...)` where the callee is the module *attribute*.

**2. The grep pattern misses both sides of the real graph.**
`grep_api_handler_refs` uses `def (api|main|cli|run|handle)`. It returns 17 matches, but only two are production entry points: `reasons/cli.py:3390` (`def main`) and `reasons/mcp_server.py:592` (`def main`). The other 15 are test helpers named `run_cli` in `tests/*` (e.g. `tests/test_cli.py:18`). So the pattern simultaneously:
- **False-positives** on test helpers, and
- **False-negatives** on every `cmd_*` handler in `reasons/cli.py` (`cmd_init`, `cmd_add`, `cmd_retract`, …) and every API function in `reasons/api.py` (`add_node`, `init_db`, `_pg_dispatch`, …), none of which start with those prefixes.

**3. There are two runtime dispatch sites that no text search can follow.**
- `_pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` in `reasons/api.py` calls `getattr(pg, method_name)(**kwargs)`. The edge to `PgApi.<method_name>` only exists at runtime.
- The `cmd_*` handlers in `reasons/cli.py` are never invoked directly in the first 400 lines — dispatch must go through `main()` at line 3390 (argparse `set_defaults(func=cmd_X)` + `args.func(args)` is the standard pattern; the returned 400 lines don't include it).

## The graph you *can* already derive

Below are the nodes/edges the observations support, split by layer. This is what a "real" graph looks like — not a flat list of `def` matches.

### Layer 1 — tests → entry points (from `grep_cli_entrypoints`)

```
tests/test_cli.py:10              ──► reasons.cli:main
tests/test_ask.py:16              ──► reasons.cli:main
tests/test_contradictions.py:16   ──► reasons.cli:main
tests/test_roundtrip.py:111,123   ──► reasons.cli:cmd_show
tests/test_search_sources.py:112,126,141 ──► reasons.cli:cmd_search_sources
tests/test_hf_default_org.py:215,220,226 ──► reasons.cli:{cmd_pull, cmd_import_hf, cmd_publish, main}
tests/test_pg_dispatch.py:15      ──► reasons.cli:{_backend_kwargs, _require_sqlite}
```

### Layer 2 — `main()` → `cmd_*` handlers

**Missing from observations.** `main()` is at `reasons/cli.py:3390` but the returned chunk stops at line 400, so the parser/`set_defaults` registration is not visible. This layer cannot be built from what was gathered.

### Layer 3 — `cmd_*` → `api.*` (visible in `reasons/cli.py` lines 1–400)

| CLI handler | API callee |
|---|---|
| `cmd_init` | `api.init_db` |
| `cmd_add` | `api.add_node` |
| `cmd_add_justification` | `api.add_justification` |
| `cmd_remove_justification` | `api.remove_justification` |
| `cmd_retract` | `api.retract_node` |
| `cmd_assert` | `api.assert_node` |
| `cmd_mark_duplicate` | `api.mark_duplicate` |
| `cmd_mark_superseded` | `api.mark_superseded` |
| `cmd_defeat_justification` | `api.defeat_justification` |
| `cmd_defeat_with_scope` | `api.defeat_with_scope` |
| `cmd_migrate_defeaters` | `api.migrate_retract_to_defeaters` |
| `cmd_classify_defeaters` | `api.classify_defeat_reason_types` |

### Layer 4 — CLI internal helper edges (visible)

```
cmd_add                    ──► _warn_multi_premise
cmd_add_justification      ──► _warn_multi_premise
cmd_retract                ──► _print_cascade, _print_restoration_hints
cmd_assert                 ──► _print_cascade
```

### Layer 5 — API internal edges (visible in `reasons/api.py` lines 1–400)

```
add_node           ──► _resolve_namespace, _with_network, Justification
add_node           ──► _pg_dispatch              (when pg_conninfo is truthy)
ensure_namespace   ──► _with_network, Network.add_node
list_namespaces    ──► _with_network
init_db            ──► Storage, _pg_dispatch
_filter_by_tags    ──► _get_node_tags
_with_network      ──► Storage.load/.save, pubsub.compute_changes/.publish
_pg_dispatch       ──► PgApi.<method_name>       (dynamic — getattr)
```

## How to build the full graph

1. **AST pass per file.** Collect `FunctionDef`/`ClassDef` nodes (qualified name + line), `Import`/`ImportFrom` aliases, and every `Call` node with its textual callee expression.
2. **Resolve imports per module.** In `reasons/cli.py`, alias `api` → `reasons.api` (from the `from . import api` fact). Then `api.add_node(...)` resolves to `reasons.api:add_node`. Same for `Justification`, `pubsub`, `Network`, `Storage`, `build_meta` in `reasons/api.py`.
3. **Resolve argparse dispatch.** Parse `main()` at `reasons/cli.py:3390` for `add_parser(...)` and `set_defaults(func=cmd_X)` calls, and locate the `args.func(args)` call site. That yields the `main → cmd_*` edges missing in Layer 2.
4. **Resolve PG dispatch.** In each `_pg_dispatch(..., "<name>", ...)` call, the second positional string is the `PgApi` method name — emit an edge to `PgApi.<name>` in `reasons/pg.py`.
5. **Cache/dedup by qualified name**, not by literal string, so renames and aliases (`_pkg_version` vs `version`) resolve correctly.

## What's missing from the observations

- `reasons/cli.py:3390–4468` — the body of `main()`, the argparse parser, `_backend_kwargs`, and `_require_sqlite`. Without it, Layer 2 cannot be drawn.
- `reasons/api.py:400–6702` — definitions for `add_justification`, `remove_justification`, `retract_node`, `assert_node`, `mark_duplicate`, `mark_superseded`, `defeat_justification`, `defeat_with_scope`, `migrate_retract_to_defeaters`, `classify_defeat_reason_types` are not in the returned 400 lines, so their internal edges are unknown.
- `reasons/pg.py` — the `PgApi` class that `_pg_dispatch` resolves against.
- `reasons/network.py` — `Network.add_node` (the target of `net.add_node(...)` in `add_node` / `ensure_namespace`).
- `reasons/pubsub.py` — `compute_changes` / `publish`.

The clues in the existing data are strong enough to state the failure modes and sketch the graph, but not strong enough to render the *complete* graph — three of the six layers are entirely outside the observed ranges.

## Topics to Explore

- [file] `reasons/cli.py` — lines 3390–4468 contain `main()` and the argparse parser; this is where the missing `main → cmd_*` edges live.
- [function] `reasons/api.py:_pg_dispatch` — the `getattr(pg, method_name)` call is the only dynamic edge from the SQLite API surface to the PostgreSQL backend.
- [file] `reasons/pg.py` — defines `PgApi`, the runtime target of every `_pg_dispatch`; needed to complete the PG-side of the graph.
- [general] `ast-call-graph-tooling` — `pyan3`, `code2flow`, or `pycg` (or a ~200-line custom `ast.NodeVisitor`) will produce this graph automatically; worth evaluating before hand-rolling.
- [function] `reasons/api.py:add_node` — the branching on `pg_conninfo`, `namespace`, `sl`/`cp`/`unless`, and `any_mode` produces the fan-out that a real graph must dispatch on rather than collapse.

## Beliefs

- `cli-api-reference-is-module-alias` — In `reasons/cli.py`, `api` is the module `reasons.api` imported via `from . import api`; it has no `def api` and must be resolved as an import alias, which is why `find_api_symbol` returned 0.
- `cmd-handlers-have-no-literal-callsite` — The `cmd_*` handlers in `reasons/cli.py` are defined but never invoked directly in the first 400 lines; they are reached only through `main()` at line 3390, so no textual `cmd_X(` call edge exists.
- `_pg-dispatch-is-getattr-dynamic-dispatch` — `reasons.api._pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs)` resolves the backend method by string via `getattr(pg, method_name)`, so PG edges cannot be found by static textual search.
- `api-add-node-requires-justification-or-premise` — `reasons.api.add_node` constructs a `Justification` only when `sl`, `cp`, or `unless` is non-empty; otherwise it passes `justifications=None` and the node is added as a premise in `Network.add_node`.
- `literal-def-grep-misses-cmd-and-api-functions` — The pattern `def (api|main|cli|run|handle)` matches none of the `cmd_*` handlers in `reasons/cli.py` and none of the API functions in `reasons/api.py`; it matches only the two `main()` entry points and 15 test `run_cli` helpers.
