---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: cmd_status in reasons/cli.py

# `cmd_status` — command handler for `reasons status`

## Purpose

`cmd_status` implements the `reasons status` subcommand. It is a **thin presentation-layer function** that:

1. Reads CLI options out of an `argparse.Namespace`,
2. Delegates all query logic to `api.get_status(...)`,
3. Formats the returned dict into a human-readable terminal summary, and (optionally) a paginated node listing.

It exists to give a "dashboard" view of the belief network — a compact summary header (IN/OUT counts, premises vs. derived, challenged/superseded counts, per-namespace breakdown) — with a detailed node listing only when the user explicitly asks for one (`--all` or any filter). It is deliberately separate from `cmd_list` (which is a fully-featured filtered listing command): `status` is the "overview" command.

## Contract

**Preconditions**
- `args` is an `argparse.Namespace` produced by `main()` — but the code uses `getattr(..., default)` everywhere, so it tolerates a Namespace that is missing the `all`, `namespace`, `status`, `premises`, `limit`, `offset`, or `format` attributes. This is important for tests that build partial Namespaces.
- `args` must have the attributes needed by `_parse_visible_to` (optionally `visible_to`) and `_backend_kwargs` (`db`, `pg`, `domain_id`/`project_id`).

**Postconditions**
- The function returns `None` in all paths (including early returns).
- All output goes to `stdout` via `print`. No mutations to the database or `args`.

**Invariants / Assumptions**
- The result dict from `api.get_status` exposes at least: `total`, `in_count`, `out_count`, `premise_count`, `derived_count`, `challenged_count`, `superseded_count`, `by_namespace`, `nodes`. This is not enforced by the type system — any missing key raises `KeyError`.
- Each element of `result["nodes"]` exposes `id`, `truth_value`, `text`, `justification_count`.
- Each value in `result["by_namespace"]` exposes `total` and `in`.

**Notable non-obvious behavior**
- The **summary header is network-wide**, not filter scoped. `reasons status --status OUT` still prints the whole-network IN/OUT/premises totals, then lists only OUT nodes. If you want filter-scoped counts, use `cmd_list --status OUT`.
- The node listing is gated on `show_all or namespace or status_filter or premises_only or limit`. **`offset` alone does not enable the listing** — `reasons status --offset 5` silently applies the offset at the API layer but never prints nodes. This is a design quirk worth being aware of.
- `--format names-only` iterates `result["nodes"]` **unconditionally**, so whether it prints anything depends on whether `api.get_status` populates `nodes` even when no filter/`--all` is set. This is a coupling contract between the two functions.

## Parameters

`args` — a single Namespace; the fields this function reads:

| Arg | Default | Type | Meaning |
|---|---|---|---|
| `args.all` | `False` | bool | Force full node listing even without filters |
| `args.namespace` | `None` | str \| None | Restrict to a namespace; also enables node listing |
| `args.status` | `None` | `"IN"` \| `"OUT"` \| None | Truth-value filter; also enables node listing |
| `args.premises` | `False` | bool | Only list premises; also enables node listing |
| `args.limit` | `None` | int \| None | Page size sent to API. Its presence also enables listing and switches the header to `"Nodes (N of TOTAL):"` |
| `args.offset` | `0` | int | Page offset. **Does not by itself trigger node listing.** |
| `args.format` | `"full"` | `"full"` \| `"names-only"` | `names-only` short-circuits to just IDs before any summary printing |

Additionally `visible_to` is pulled via `_parse_visible_to(args)`, and backend selection (`db_path` or `pg_conninfo`+`domain_id`) via `_backend_kwargs(args)`.

Note: `getattr(args, "all", False)` is used because `--all` becomes `args.all`, which shadows Python's builtin `all` in the local namespace. The function never calls the builtin `all(...)`, so there is no practical conflict, but the shadowing is worth flagging in review.

## Return Value

Always returns `None`. There are three early `return` paths:

1. `result["total"] == 0` → prints `"No nodes in the network."` and returns. **Note:** this check uses `total`, not the filtered `nodes` length. Under the interpretation that `total` is the network-wide total (consistent with the summary header), this correctly handles the "empty DB" case. If, however, `total` is the *filtered* total (as `cmd_list`'s `result["count"]` would suggest for its own output), an empty result from `--status XYZ` would misleadingly print "No nodes in the network." — verify against `api.get_status` semantics.
2. `fmt == "names-only"` → prints one ID per line from `result["nodes"]`, returns (before any header/namespace output).
3. Empty `shown` list when in the listing branch → prints `"\nNo matching nodes."` and returns.

The caller (`main()`) does nothing with the return value.

## Algorithm

1. Read every CLI option into local variables using `getattr` defaults.
2. `result = api.get_status(visible_to=..., namespace=..., status_filter=..., premises_only=..., limit=..., offset=..., **backend)`. The keyword name `status_filter` is the API's expected name for the `--status` argument.
3. If `result["total"] == 0` → print "No nodes in the network." and return.
4. If `fmt == "names-only"` → iterate `result["nodes"]` printing `node["id"]` and return. (This bypasses the summary header entirely — the format is intended as machine-friendly output.)
5. Print the summary:
   - Header: `Beliefs: {in_count} IN / {out_count} OUT / {total} total`
   - `Premises: {premise_count}  Derived: {derived_count}`
   - If `challenged_count` truthy → also print `  Challenged: …`
   - If `superseded_count` truthy → also print `  Superseded: …`
6. If `by_namespace` is non-empty:
   - Print namespaces header with count.
   - Sort namespace keys by `total` **descending** (`-result["by_namespace"][k]["total"]`).
   - Print `  {ns:40s} {in:4d} IN / {total} total`.
7. Node-listing branch (only when `show_all or namespace or status_filter or premises_only or limit`):
   - `shown = result["nodes"]`.
   - If empty → print "No matching nodes." and return.
   - Print `"\nNodes (N" + (f" of {total}") if limit else "" + "):`
   - Iterate nodes: `marker = "+"` if `truth_value == "IN"` else `"-"`. If `justification_count` is truthy, print `(N justification(s))` (with pluralization); otherwise print `(premise)`.

## Side Effects

- **Writes only to stdout** via `print()`.
- **No database mutation, no filesystem access, no network calls** by this function directly.
- Calls `api.get_status` (which may hit the DB / network depending on backend) and `_parse_visible_to` / `_backend_kwargs` (pure parsers except `_backend_kwargs` which can `sys.exit(1)` — see below).
- **Implicit exit**: `_backend_kwargs(args)` will call `sys.exit(1)` and write to stderr if `--pg` is set without a domain ID. That path terminates the process from inside `cmd_status` (via a helper), which means any lines already printed would be stale. Since `_backend_kwargs` is called after all parsing at the top of the function, no partial output should be emitted before it.

## Error Handling

- **No try/except in `cmd_status`.** If `api.get_status` raises (`KeyError`, `ValueError`, `PermissionError`, DB errors, etc.), the exception propagates to `main()` and crashes the process with a traceback. This differs from other handlers (`cmd_show`, `cmd_explain`, `cmd_trace`) that catch `KeyError`/`PermissionError` and print to stderr + `sys.exit(1)`. If `get_status` can raise `PermissionError` from `visible_to` filtering, calling `reasons status --visible-to …` on a forbidden network would surface an unhandled traceback instead of a friendly message. Worth confirming whether `get_status` swallows access errors (returning zeros/empty) rather than raising.
- **`KeyError` on missing dict keys** — the code assumes all the result keys listed above are always present. A test or API refactor that drops e.g. `premise_count` would raise `KeyError` at print time.
- **`_backend_kwargs`** can `sys.exit(1)` (uncaught `SystemExit`), which `main()` does not further handle.

## Usage Patterns

Called exclusively from `main()` via the dispatch table:

```python
commands = { ..., "status": cmd_status, ... }
commands[args.command](args)
```

Tests typically build a `Namespace(...)` directly for `all/namespace/status/premises/limit/offset/format` and monkeypatch `api.get_status` to return a canned dict. The `getattr(..., default)` pattern is precisely to allow those Namespaces to omit some fields.

**Caller obligations**
- `api.get_status` must return the full result shape (see Contract).
- The `names-only` format relies on `result["nodes"]` being populated even without filters; the API must honor that.
- Test Namespaces should set `db` and (for PG) `pg`/`domain_id` because `_backend_kwargs` reads them.

## Dependencies

- `reasons.api.get_status` — the query.
- `reasons.cli._parse_visible_to(args)` — converts `args.visible_to` (comma-separated string) into `list[str] | None`.
- `reasons.cli._backend_kwargs(args)` — chooses SQLite (`db_path`) vs. PostgreSQL (`pg_conninfo`, `domain_id`) and can `sys.exit(1)` for missing domain ID.
- Python builtins: `getattr`, `print`, `sorted`, `len`.

## Topics to Explore

- [function] `reasons/api.py:get_status` — the exact schema of the returned dict (`total` vs. `nodes` semantics, whether `total` is filtered or network-wide, whether `nodes` is populated without filters) is the key contract this function relies on.
- [function] `reasons/cli.py:_backend_kwargs` — explains the branch between SQLite and PostgreSQL backends and the `sys.exit(1)` path that bypasses `cmd_status`'s control flow.
- [function] `reasons/cli.py:_parse_visible_to` — how access-tag visibility is parsed from a comma-separated CLI string; affects whether `PermissionError` can propagate here.
- [file] `tests/test_cli.py` — shows exactly which `args` attributes the status tests construct and what result dict shapes they assert against, clarifying the "total vs. nodes" ambiguity.
- [function] `reasons/cli.py:cmd_list` — the sibling listing command; comparing its `result["count"]` usage to `cmd_status`'s `result["total"]` reveals whether the paging "N of TOTAL" concept is consistent across the codebase.

## Beliefs

- `cmd-status-writes-only-stdout` — `cmd_status` performs no database writes, filesystem I/O, or state mutations; all output is via `print`.
- `cmd-status-delegates-to-api-get-status` — All querying, filtering, and pagination math is performed by `api.get_status`; `cmd_status` only formats the returned dict.
- `cmd-status-offset-does-not-trigger-listing` — Passing `--offset` without `--all`, `--namespace`, `--status`, `--premises`, or `--limit` does not activate the node-listing branch, so no nodes are printed even though the API still applies the offset.
- `cmd-status-summary-ignores-filters` — The IN/OUT/premises/derived summary header reflects whole-network counts regardless of the `--status`, `--namespace`, or `--premises` filters; only the node listing is filter-scoped.
- `cmd-status-has-no-exception-handler` — Unlike sibling handlers such as `cmd_show`, `cmd_status` has no `try/except`, so any exception raised by `api.get_status` (including `PermissionError` from `visible_to`) propagates uncaught out of `main()`.
