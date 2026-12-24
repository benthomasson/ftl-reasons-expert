---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: cmd_list_gated in reasons/cli.py

# `cmd_list_gated`

Implements the `reasons list-gated` subcommand: a read-only report of **gated beliefs** — nodes that are OUT not because they lack support, but because an IN node sitting in one of their justifications' *outlist* ("unless" clause) is actively blocking them. The output is grouped by blocker, answering the question: "which IN beliefs are holding which other beliefs OUT?"

## 1. Purpose

In this truth-maintenance system, a node's justification carries an outlist of nodes that must be OUT for the justification to hold. When an outlist member is IN, the dependent node is *gated* — still blocked, but restorable the moment the blocker is retracted. `list-gated` surfaces this blocker→gated relationship, which is the raw material for dependency-directed backtracking and for spotting open conflicts. It is the lightweight sibling of `report-gated`, which generates a full report (optionally LLM-narrated) from the same data.

## 2. Contract

**Preconditions**
- `args` is an `argparse.Namespace` carrying `format`, optionally `visible_to`, and backend fields (`db`, `pg`, `domain_id`).
- The database must exist and be initialized — unlike most handlers here, there is **no try/except**, so an uninitialized DB surfaces as a traceback.

**Postconditions**
- Stdout contains either the empty-state message, the names-only ID listing, or the full grouped listing plus a summary line.
- The database is never mutated.

**Invariants**
- Blockers are always emitted in sorted ID order (`sorted(result["blockers"].items())` — keys are unique dict keys, so the dict *values* are never compared).
- Each blocker's `gated` list is emitted in API-returned order (no local sort).
- The command exits 0 in all handled cases — findings are **not** signaled via exit code (contrast `cmd_check_stale`, which exits 1 on stale findings).

**Assumptions not enforced by the type system**
- `api.list_gated` returns a dict with keys `blockers` (dict of `id → {"text": str, "gated": [{"id", "text"}, ...]}`), `blocker_count`, and `gated_count`. Any shape drift raises `KeyError` at print time.
- `blocker_count`/`gated_count` are consistent with the `blockers` dict — the CLI trusts the API and does not recount.
- Blocker and gated IDs are sortable strings.
- The terminal can render `⊢` (U+22A2).

## 3. Parameters

| Parameter | Source | Values / edge cases |
|---|---|---|
| `args` | argparse | The single parameter; fields below are read off it. |
| `args.format` | `--format {full, names-only}`, default `full` | Read defensively via `getattr(args, "format", "full")` — the parser guarantees it, so the default only matters for direct programmatic calls (e.g., tests building minimal namespaces). |
| `args.visible_to` | `--visible-to TAG,TAG` | Comma-separated access tags; `_parse_visible_to` strips/splits into a list, or returns `None` if unset. Filters to nodes whose access tags are a subset. |
| `args.db` / `args.pg` / `args.domain_id` | global flags / env vars | `_backend_kwargs` picks `{"db_path": args.db}` or `{"pg_conninfo", "domain_id"}`. **Edge case:** `--pg` (or `REASONS_PG_CONNINFO`) without a domain ID causes `sys.exit(1)` from inside `_backend_kwargs`. |

## 4. Return Value

Returns `None` implicitly on all paths; there are two explicit early `return`s (empty state, names-only). All output goes to stdout. Callers cannot distinguish "blockers found" from "no blockers" via return value or exit code — only by parsing stdout. In names-only mode the summary line is suppressed, and blocker IDs and gated IDs are both printed bare (no prefix), so consumers cannot tell them apart except by position.

## 5. Algorithm

1. Read output format from `args`.
2. Call `api.list_gated(visible_to=..., **_backend_kwargs(args))`.
3. **Empty check:** if `blockers` is falsy → print `"No active gates found. All gated beliefs are satisfied."` and return.
4. **names-only branch:** for each blocker in sorted order, print the blocker ID, then each gated ID on its own line. Return.
5. **full branch:** for each blocker in sorted order, print `  [blocker_id] text`, then each gated belief as `    ⊢ id: text`, then a blank line between groups.
6. Print the summary: `"{blocker_count} blocker(s) gating {gated_count} belief(s)"`, using the API-supplied counts rather than local tallies.

Note the counts come from the result dict even though they could be derived by iterating `blockers` — the function does not verify agreement.

## 6. Side Effects

- **Stdout writes only** in this function.
- **Read-only database access** via `api.list_gated` (opens SQLite or a PostgreSQL connection depending on backend).
- `_backend_kwargs` may read `os.environ` (`REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`, `REASONS_PROJECT_ID`) and can `sys.exit(1)` — a process-terminating side effect hidden inside a helper.
- No state mutation, no writes, no network beyond the DB connection.

## 7. Error Handling

There is **none** in this function — a notable asymmetry in the file:

- `KeyError` from a malformed API result propagates as a traceback.
- `PermissionError` from access-tag filtering is **not caught**, even though this command passes `visible_to` — compare `cmd_show` and `cmd_explain`, which catch `PermissionError` and print `"Access denied"` with exit 1.
- Missing/uninitialized DB raises whatever `api.list_gated` raises (uncaught, since `main()` dispatches via `commands[args.command](args)` without a wrapper).
- The empty-blockers case is handled as a normal message, not an error.

## 8. Usage Patterns

Registered in `main()` as `"list-gated": cmd_list_gated`, dispatched from the commands dict. Typical invocations:

```bash
reasons list-gated                       # human-readable grouped view
reasons list-gated --format names-only   # bare IDs, for scripting
reasons list-gated --visible-to internal,team-a
```

The `getattr(args, "format", "full")` pattern mirrors the rest of the file and exists so tests (`tests/test_cli.py`) can call the handler with a hand-built namespace that omits optional fields. Caller obligations: don't rely on exit codes; treat stdout as the sole interface; be aware names-only interleaves blocker and gated IDs with no marker. Minor source quirk: the `list-gated` parser is registered under a `# namespaces` comment — a copy-paste artifact, since the real `namespaces` parser is registered later.

## 9. Dependencies

- **Internal:** `api.list_gated` (the actual query and result assembly), `_parse_visible_to`, `_backend_kwargs` — all within `reasons/cli.py` plus the `reasons.api` module (which fronts SQLite and PostgreSQL backends).
- **External:** stdlib only (`os` via helpers for env vars); no direct imports in the function body.
- **Runtime:** a reachable database; a UTF-8-capable terminal for the `⊢` glyph in full mode.

---

## Topics to Explore

- [function] `reasons/api.py:list_gated` — The underlying query that builds the blockers→gated structure; defines the exact semantics of "gated" and the count fields this handler trusts blindly.
- [function] `reasons/cli.py:cmd_report_gated` — Sibling command that turns the same gated data into a structured or LLM-narrated open-issues report.
- [function] `reasons/cli.py:_backend_kwargs` — The shared backend selector (SQLite vs PostgreSQL) that every command funnels through, including its hidden `sys.exit(1)` path.
- [general] `tms-outlist-semantics` — How "unless" outlist members gate beliefs in truth-maintenance systems, and why gated nodes are restorable rather than unsupported.
- [file] `tests/test_cli.py` — How CLI handlers are tested with minimal namespaces, which explains the pervasive `getattr(args, ..., default)` defensive style.

## Beliefs

- `cmd-list-gated-performs-read-only-query` — `cmd_list_gated` never mutates the database; it only reads via `api.list_gated` and writes to stdout.
- `list-gated-always-exits-zero` — The `list-gated` command returns exit code 0 even when blockers are found, unlike `check-stale` which exits 1 on findings.
- `cmd-list-gated-lacks-error-handling` — `cmd_list_gated` catches no exceptions, so a `PermissionError` from access-tag filtering surfaces as a traceback, unlike `cmd_show` which catches it.
- `cmd-list-gated-sorts-blockers-not-gated` — Blocker groups are printed in sorted ID order, but each blocker's gated beliefs are printed in API-returned order without sorting.
- `names-only-format-mixes-blocker-and-gated-ids` — With `--format names-only`, blocker IDs and gated IDs are interleaved as bare lines with no prefix, making them indistinguishable to downstream scripts except by position.
