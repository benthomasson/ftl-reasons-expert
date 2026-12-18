---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: cmd_search in reasons/cli.py

# `cmd_search` in `reasons/cli.py`

## Purpose

`cmd_search` is the CLI command handler for `reasons search`. It is a thin adapter between parsed argparse arguments and `api.search`. It does not implement search logic itself: it extracts CLI options, builds the backend/access/tag keyword arguments, calls `api.search`, prints the formatted result to stdout, and reports on stderr how many matching OUT nodes were suppressed when `--show-out` is absent.

## Contract

### Preconditions

- `args` is normally an `argparse.Namespace` produced by the `search` subparser in `main`.
- `args.query` must exist. Unlike most other options, it is accessed directly as `args.query`, not via `getattr`, so a missing `query` raises `AttributeError`.
- In non-PostgreSQL mode, `args.db` must exist because `_backend_kwargs(args)` returns `{"db_path": args.db}`.
- In PostgreSQL mode, either `args.domain_id`, `args.project_id`, or an environment domain/project ID must be set; otherwise `_backend_kwargs` exits the process.
- `api.search` must accept the keyword set passed here, including `out_hidden` as a mutable list out-parameter.
- `api.search` is expected to return something printable and already formatted according to `format=fmt`.

### Postconditions

On success:

- `api.search` has been called exactly once.
- The search result has been written to stdout via `print(result)`.
- If `out_hidden` contains entries, a deduplicated count is written to stderr via `_print_out_hidden`.
- `cmd_search` returns `None`.
- The local `out_hidden` list is discarded after reporting.

### Invariants / assumptions not enforced by the type system

- `api.search` is assumed to append matching OUT node IDs to `out_hidden` only when OUT nodes were hidden, i.e. when `include_out` is false-ish. `cmd_search` does not verify this.
- `api.search` must mutate the provided `out_hidden` list. If it returned a new list instead, `cmd_search` would not see it.
- `format` and `sort` values are assumed valid by `api.search`; this function does not validate them, though argparse restricts them from the CLI.
- `_parse_tag_filters` assumes tag-filter attributes are lists (from `action="append"`) or falsy values. Passing a plain string programmatically would violate its `dict[str, list[str]] | None` signature.
- `_parse_visible_to` assumes `args.visible_to`, when present and not `None`, is a comma-separated string.
- `out_hidden` entries are assumed hashable strings because `_print_out_hidden` calls `set(out_hidden)`.
- The search backend is assumed to be read-only from this wrapper’s perspective, though `api.search` may perform arbitrary database or network access.

## Parameters

`cmd_search(args)` takes a single argparse-like namespace.

| Argument attribute | Meaning | Default in `cmd_search` | Notes |
|---|---|---:|---|
| `args.query` | Search query string | required, no default | Accessed directly; missing value raises `AttributeError`. CLI help says FTS5 all-terms matching, with pipes for OR, unless `--regex` is used. |
| `args.format` | Output format | `"markdown"` | Passed as `format=fmt` to `api.search`. CLI choices are `markdown`, `json`, `minimal`, `names-only`. |
| `args.show_out` | Include OUT/retracted nodes | `False` | Mapped to `include_out=include_out`. |
| `args.sort` | Result ordering | `"relevance"` | CLI choices are `relevance`, `newest`, `oldest`. |
| `args.namespace` | Namespace filter | `None` | Passed as `namespace=namespace`. CLI alias is `-n`. |
| `args.limit` | Maximum matched results | `None` | Passed through; backend must interpret `None` as unlimited or a sentinel. |
| `args.offset` | Number of matched results to skip | `0` | Passed through for pagination. |
| `args.regex` | Treat query as regex | `False` | Passed as `regex=regex`; the wrapper does not validate or compile it. |
| `args.visible_to` | Access-tag visibility filter | `None` via `_parse_visible_to` | Converted from comma-separated string to list of trimmed non-empty tags, or `None`. |
| `args.topic`, `args.origin`, `args.priority`, `args.stream`, `args.tag`, `args.workflow_status` | Tag filters | `None` via `_parse_tag_filters` | Built into a dict passed as `tag=...`. `workflow_status` is stored under the key `"status"`. |
| `args.pg` / `REASONS_PG_CONNINFO` | PostgreSQL connection info | handled by `_backend_kwargs` | If present, PostgreSQL backend is used instead of `args.db`. |
| `args.domain_id` / `args.project_id` / env equivalents | PostgreSQL domain/project ID | handled by `_backend_kwargs` | Required when PostgreSQL mode is active. |
| `args.db` | SQLite database path | handled by `_backend_kwargs` | Required in non-PostgreSQL mode. |

## Return Value

`cmd_search` returns `None` on success.

Failure behavior:

- If PostgreSQL mode is active and no domain/project ID is available, `_backend_kwargs` prints an error to stderr and calls `sys.exit(1)`.
- If `api.search` raises, `cmd_search` does not catch it. The exception propagates out of the command handler.
- If `args.query` is missing, `AttributeError` propagates.
- If `print(result)` fails, e.g. due to a closed pipe, that exception propagates.

## Algorithm

1. Extract optional values with defaults:
   - `fmt = getattr(args, "format", "markdown")`
   - `include_out = getattr(args, "show_out", False)`
   - `sort = getattr(args, "sort", "relevance")`
   - `namespace = getattr(args, "namespace", None)`
   - `limit = getattr(args, "limit", None)`
   - `offset = getattr(args, "offset", 0)`
   - `regex = getattr(args, "regex", False)`

2. Create an empty mutable list:
   ```python
   out_hidden: list[str] = []
   ```

3. Call `api.search` with:
   - `args.query`
   - parsed visibility tags from `_parse_visible_to(args)`
   - `format=fmt`
   - `include_out=include_out`
   - `sort=sort`
   - `namespace=namespace`
   - parsed tag filters from `_parse_tag_filters(args)`
   - `limit=limit`
   - `offset=offset`
   - `regex=regex`
   - `out_hidden=out_hidden`
   - backend keyword arguments from `_backend_kwargs(args)` expanded via `**`

4. Print the returned result to stdout:
   ```python
   print(result)
   ```
   This adds a newline. The result is expected to already be a string formatted by `api.search`; `cmd_search` does not call `json.dumps` or otherwise format it.

5. Call `_print_out_hidden(out_hidden)`:
   - Deduplicate with `set(out_hidden)`.
   - If count is zero, print nothing.
   - If count is 1, print approximately:
     ```
     1 matching node is OUT; add --show-out
     ```
   - If count is greater than 1, print approximately:
     ```
     N matching nodes are OUT; add --show-out
     ```
   - This message goes to stderr, not stdout.

## Side Effects

- Calls `api.search`, which reads from the configured SQLite database or PostgreSQL backend.
- Writes the formatted search result to stdout via `print`.
- May write a hidden-OUT count to stderr via `_print_out_hidden`.
- Mutates the local `out_hidden` list through the out-parameter convention; the mutation is performed by `api.search`, not directly visible in the body of `cmd_search`.
- `_backend_kwargs` may read environment variables:
  - `REASONS_PG_CONNINFO`
  - `REASONS_DOMAIN_ID`
  - `REASONS_PROJECT_ID`
- `_backend_kwargs` may terminate the process with `sys.exit(1)` if PostgreSQL mode is selected but no domain/project ID is available.
- No explicit file writes or database writes occur in `cmd_search` itself.

## Error Handling

- `cmd_search` has no `try/except` around `api.search`. Exceptions such as invalid query syntax, invalid regex, backend errors, or permission failures propagate to the caller.
- This differs from several other CLI commands such as `cmd_show` and `cmd_explain`, which catch `KeyError` and/or `PermissionError`.
- The only explicit error path in this command’s call graph is `_backend_kwargs`, which prints:
  ```
  Error: --domain-id is required with --pg
  ```
  to stderr and exits with status 1 when PostgreSQL is configured without a domain/project ID.
- `_print_out_hidden` assumes every item in `out_hidden` is hashable. A malformed backend result containing unhashable items would raise `TypeError`.
- `print(result)` can raise `BrokenPipeError` if stdout is closed, e.g. when piping into a program that exits early; there is no handling for this.

## Usage Patterns

Typical CLI usage:

```bash
reasons search "authentication failure" \
  --format markdown \
  --sort relevance \
  --limit 20 \
  --offset 0 \
  --show-out
```

Filtering and pagination:

```bash
reasons search "cache invalidation" \
  --topic caching \
  --origin code-review \
  --workflow-status active \
  --limit 10 \
  --offset 20
```

Machine-readable stdout:

```bash
reasons search "deadlock" --format json > results.json
```

When `--show-out` is omitted, matching OUT nodes are not included in stdout. The stderr message gives only a deduplicated count, so stdout remains clean for piping or JSON parsing.

Programmatic-style usage would look like:

```python
cmd_search(argparse.Namespace(
    query="some terms",
    db="reasons.db",
    # optional: format, show_out, sort, namespace, limit, offset, regex,
    # visible_to, topic, origin, priority, stream, tag, workflow_status,
))
```

The caller should not expect a return value and should account for stdout/stderr output and possible `SystemExit`/backend exceptions.

## Dependencies

- `reasons.api` — specifically `api.search` and, indirectly, the configured backend.
- `reasons.cli._parse_visible_to` — parses `--visible-to TAG,TAG`.
- `reasons.cli._parse_tag_filters` — builds the dict passed as `tag=` from repeated tag-filter CLI flags.
- `reasons.cli._backend_kwargs` — selects SQLite vs PostgreSQL and validates PostgreSQL domain configuration.
- `reasons.cli._print_out_hidden` — prints the stderr notice for hidden OUT matches.
- `sys` — used by `_print_out_hidden` and `_backend_kwargs` for stderr and process exit.
- `os` — used by `_backend_kwargs` to read PostgreSQL/domain environment variables.
- `argparse` — supplies the `args` namespace, though `cmd_search` itself does not import or inspect parser structure directly.
- The `search` subparser definition in `main` — defines the accepted CLI options and defaults.

## Topics to Explore

- [function] `reasons/api.py:search` — Implements the actual search, formatting, and `out_hidden` mutation contract that `cmd_search` delegates to.
- [function] `reasons/cli.py:_print_out_hidden` — Deduplicates hidden OUT node IDs and writes the count-only stderr message.
- [function] `reasons/cli.py:_parse_tag_filters` — Converts repeated CLI tag filters into the dict passed as `tag=` to `api.search`.
- [file] `tests/test_cli.py` — Exercises CLI behavior around search output, hidden OUT reporting, and argument handling.
- [general] `search-filtering-and-pagination` — How FTS/regex matching, tag filters, sort order, visibility, and limit/offset combine in the backend.

## Beliefs

- `cmd-search-delegates-to-api-search` — `cmd_search` contains no search algorithm itself; it builds kwargs and calls `api.search` once.
- `cmd-search-has-no-api-error-handling` — `cmd_search` does not catch exceptions from `api.search`; search errors propagate out of the command handler.
- `cmd-search-uses-out-hidden-as-out-param` — `cmd_search` initializes `out_hidden` and relies on `api.search` mutating that list with hidden OUT node IDs.
- `cmd-search-preserves-stdout-for-results` — Hidden OUT matches are reported only as a deduplicated count on stderr, leaving stdout for the formatted search result.
- `cmd-search-requires-db-or-pg-domain-config` — In non-PostgreSQL mode `_backend_kwargs` requires `args.db`; in PostgreSQL mode it exits if no domain/project ID is available.
