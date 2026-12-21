---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: cmd_list in reasons/cli.py

# `cmd_list` — CLI handler for `reasons list`

## Purpose

`cmd_list` is the argparse callback behind the `reasons list` subcommand. Following the module's stated convention ("thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output"), it does exactly two things:

1. Marshals CLI flags from the `args` namespace into a single `api.list_nodes(...)` call — a filtered, sorted, paginated query over the belief network.
2. Formats the returned result dict (`{"nodes": [...], "count": N}`) into terminal output.

It contains no business logic. Filter semantics (what `--challenged` matches, how `--never-reviewed` interacts with `--not-reviewed-since`, what `sort=None` means) all live in the API layer.

## Contract

**Preconditions**
- `args` is an `argparse.Namespace` produced by the `list` subparser defined in `main()`. Attributes accessed *without* `getattr` defaults (`args.sort`, `args.status`, `args.premises`, `args.has_dependents`, `args.challenged`, `args.min_depth`, `args.max_depth`, `args.not_reviewed_since`, `args.never_reviewed`, `args.label`, `args.limit`, `args.offset`, `args.by_impact`) must be present — passing a foreign namespace raises `AttributeError`.
- The backing store must exist (a SQLite `reasons.db` or a Postgres domain). If not, whatever `api.list_nodes` raises propagates uncaught (see Error Handling).
- If `--pg` (or `REASONS_PG_CONNINFO`) is set, a domain ID must be resolvable, or `_backend_kwargs` exits 1 before the query runs.

**Postconditions**
- stdout contains either `"No matching nodes."`, a names-only ID listing, or the annotated full listing plus a count footer.
- The database is **not modified** — this is a read-only command.

**Invariants**
- Exactly one `api.list_nodes` call per invocation.
- All output goes through `print` (stdout for results, stderr for the warning).
- The process exits 0 on any non-`_backend_kwargs` path; `cmd_list` never calls `sys.exit` itself.

## Parameters

The single parameter `args` is destructured into these API inputs:

| Attribute | Type / Default | Meaning |
|---|---|---|
| `sort` | str, choices `[id, created, updated, impact, depth]`, default `"id"` | Sort key; `"id"` is translated to `None` before the call |
| `by_impact` | flag, `False` | Forces `sort = "impact"`, **overriding** `--sort` |
| `format` | `"full"` \| `"names-only"` (via `getattr`, default `"full"`) | Output mode |
| `status` | `"IN"` \| `"OUT"` \| `None` | Truth-value filter |
| `premises` | flag | Only nodes with zero justifications |
| `has_dependents` | flag | Only nodes other beliefs depend on |
| `challenged` | flag | Only nodes with active challenges |
| `namespace` | str \| `None` (via `getattr`) | Namespace prefix filter |
| `min_depth` / `max_depth` | int \| `None` | Derivation depth range (0 = premises) |
| `not_reviewed_since` | int (days) \| `None` | Derived beliefs not reviewed within N days (or ever) |
| `never_reviewed` | flag | Only never-reviewed derived beliefs |
| `label` | str \| `None` | Justification-label filter |
| `limit` / `offset` | int \| `None` / `0` | Pagination |
| `visible_to` | `"TAG,TAG"` str → parsed by `_parse_visible_to` into `list[str] \| None` | Access-tag visibility filter |
| `topic`, `origin`, `priority`, `stream`, `tag`, `workflow_status` | repeatable flags → parsed by `_parse_tag_filters` into `dict[str, list[str]] \| None` | Tag filters (note: `workflow_status` is renamed to the key `"status"` in the dict) |
| `db` / `pg` / `domain_id` / `project_id` | via `_backend_kwargs` → `{"db_path": ...}` or `{"pg_conninfo": ..., "domain_id": ...}` | Backend selection, with env-var fallbacks `REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`, `REASONS_PROJECT_ID` |

The `getattr(args, "format", "full")` / `getattr(args, "namespace", None)` pattern is defensive (and `format` shadows a builtin); the remaining attributes are trusted to exist because the subparser defines them.

## Return Value

`None` — always. There are three exit paths, all via `print`:

1. Empty result page → `"No matching nodes."`, early return.
2. `--format names-only` → one node ID per line, early return (**no count footer is printed in this mode**).
3. Full format → per-node annotation lines, then either `\nShowing {shown} of {total} nodes` (page smaller than total, i.e., pagination is truncating) or `\n{total} node(s)` (singular/plural handled).

There is no result object for the caller (`main()`) to inspect; the only observable outputs are the streams and the process exit code.

## Algorithm

1. **Sort normalization**:
   ```python
   sort = args.sort if args.sort != "id" else None
   if args.by_impact:
       sort = "impact"
   ```
   The CLI default `"id"` is mapped to API `sort=None` ("no explicit sort"); `--by-impact` unconditionally overrides whatever `--sort` says. Both `--by-impact` and `--sort impact` produce the identical API call (`by_impact=True, sort="impact"`), making `--by-impact` a legacy alias for the newer generalized `--sort`.
2. **Query**: one `api.list_nodes(...)` call with ~18 kwargs including `**_backend_kwargs(args)`.
3. **Conflicting-flag warning** (*after* the query has already run): if both `--never-reviewed` and `--not-reviewed-since` are set, print to stderr that the former makes the latter a no-op. The precedence itself is enforced inside the API; the CLI only informs.
4. **Empty check**: `if not result["nodes"]` → `"No matching nodes."` and return. Note this checks the *page*, not `result["count"]` — a `--offset` past the end of the result set prints "No matching nodes." even though matches exist.
5. **names-only fast path**: print `node["id"]` per node, return.
6. **Full listing**: `show_review = args.never_reviewed or args.not_reviewed_since is not None` gates review annotations. Per node, the line `  [+|-] {id}{jinfo}{deps}{stype}{review_info}` is assembled from:
   - `marker`: `+` iff `truth_value == "IN"`, else `-` (anything not exactly `"IN"` renders as `-`).
   - `jinfo`: `(N justifications)` with correct pluralization, or `(premise)` when `justification_count` is falsy — this encodes the RMS definition "a node with no justifications is a premise."
   - `deps`: `[N dependents]` only when nonzero.
   - `stype`: `<source_type>` when present.
   - `review_info` (only when `show_review`): `(reviewed: <date>, <result|?>)` if `last_reviewed` is truthy; `(never reviewed)` if the node is derived but unreviewed; nothing for premises.
   Notably, **node text is never printed** — unlike `cmd_status`, which shows `text`. `list` is a compact ID+metadata view.
7. **Footer**: `shown = len(result["nodes"])`, `total = result["count"]` (total matches, not page size). If the page is a strict subset → `Showing X of Y nodes`; else `N node(s)`.

## Side Effects

- **stdout**: the listing/footers/"No matching nodes."
- **stderr**: the `--never-reviewed`/`--not-reviewed-since` warning; possibly the `--domain-id is required with --pg` error from `_backend_kwargs` (which then `sys.exit(1)`s).
- **Reads**: the belief database (via `api.list_nodes`), plus environment variables via `_backend_kwargs`. No writes anywhere.
- No program state is mutated; the function is side-effect-bounded to I/O streams.

## Error Handling

**There is no try/except in `cmd_list`** — a deliberate contrast with siblings like `cmd_show` (which catches `KeyError`/`PermissionError` and exits 1) or `cmd_add` (which catches `ValueError`). Any exception from `api.list_nodes` — missing database, permission problems, unexpected result shape (`KeyError` on `result["nodes"]`/`result["count"]` or on per-node keys like `"id"`, `"truth_value"`, `"justification_count"`, `"dependent_count"`) — propagates up through `commands[args.command](args)` in `main()` and surfaces as a traceback with a nonzero exit code. The only "handled" error is the backend misconfiguration check inside `_backend_kwargs`, which prints to stderr and exits 1 cleanly.

## Usage Patterns

Registered in `main()`'s dispatch dict as `"list": cmd_list` and invoked as `commands[args.command](args)`. Typical invocations:

```bash
reasons list --status IN --premises                    # audit premises
reasons list --never-reviewed --format names-only      # feed a review pipeline
reasons list --by-impact --limit 20                    # highest-impact first
reasons list --not-reviewed-since 30 --premises=false  # stale reviews
```

The `names-only` mode exists for shell composition (`reasons list --format names-only | xargs -n1 reasons show`). Caller obligations are minimal: only `main()` calls it, and it must be given the `list` subparser's namespace.

## Dependencies

- **`reasons.api.list_nodes`** (module-level `from . import api`) — the entire query.
- **Local helpers**: `_parse_visible_to` (comma-split access tags), `_parse_tag_filters` (tag-filter dict, with the `workflow_status` → `"status"` key rename), `_backend_kwargs` (SQLite/Postgres switch, env fallbacks, exit path).
- **`sys`** for stderr.
- **`argparse.Namespace`** as the implicit input contract; **`os.environ`** indirectly via `_backend_kwargs`.

## Assumptions Not Enforced by Types

- `result` is a dict with a `"nodes"` list and an integer `"count"` where count = total matches independent of `limit`/`offset` (the footer logic depends on this).
- Each node dict always carries `id`, `truth_value`, `justification_count`, `dependent_count`; `source_type`, `last_reviewed`, `review_result` are optional (accessed with `.get`).
- `truth_value ∈ {"IN", "OUT"}` — any other value silently renders as `-`.
- `justification_count == 0` ⟺ premise.
- The API, not this function, resolves `never_reviewed` vs. `not_reviewed_since` precedence; the CLI only warns, after the fact.
- `args.sort`'s default is literally the string `"id"` (checked by comparison, not by `is None`).

## Topics to Explore

- [function] `reasons/api.py:list_nodes` — Where the filters, the meaning of `sort=None`, the `never_reviewed` precedence, and the `nodes`/`count` contract are actually implemented; this handler is pure marshalling.
- [function] `reasons/cli.py:_backend_kwargs` — The SQLite/Postgres dispatch, its env-var fallbacks, and the `sys.exit(1)` path that can fire in the middle of any command, including `list`.
- [function] `reasons/cli.py:_parse_tag_filters` — How repeated `--topic`/`--origin`/`--priority`/`--stream`/`--tag`/`--workflow-status` flags become the `tag` dict; note the `workflow_status` → `"status"` rename.
- [function] `reasons/cli.py:cmd_status` — The sibling summary command; it prints node *text* where `cmd_list` prints only IDs, which clarifies the division of labor between the two.
- [file] `tests/test_cli.py` — The test suite referenced for this command; check which filter combinations and output formats are pinned down.

## Beliefs

- `by-impact-overrides-sort` — When `--by-impact` is set, `cmd_list` forces `sort="impact"` regardless of any `--sort` value, and `--by-impact` and `--sort impact` produce identical `api.list_nodes` calls (`by_impact=True, sort="impact"`).
- `default-sort-id-maps-to-api-none` — `cmd_list` translates the CLI default `--sort id` into `sort=None` in the `api.list_nodes` call; the string `"id"` is never passed as the API sort value.
- `list-count-is-total-not-page-size` — `result["count"]` is the total number of matching nodes independent of `limit`/`offset`; the "Showing X of Y nodes" footer is printed only when the returned page is strictly smaller than that total.
- `never-reviewed-dominates-not-reviewed-since` — When both flags are passed, `cmd_list` emits a stderr warning *after* the query has run, and the actual precedence (never-reviewed wins) is enforced inside `api.list_nodes`, not in the CLI.
- `list-full-format-omits-node-text` — In full format, `cmd_list` prints each node's ID, truth marker, and justification/dependent/source/review annotations, but never the node's text.
