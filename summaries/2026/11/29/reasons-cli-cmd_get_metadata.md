---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: cmd_get_metadata in reasons/cli.py

# `cmd_get_metadata` — explained

## Purpose

`cmd_get_metadata` is the CLI handler for the `reasons get-metadata` subcommand. It fetches a single node's `metadata` dict via `api.show_node()` and either:

- prints the value of a single requested key (`reasons get-metadata <node> <key>`), or
- prints every key/value pair in sorted order (`reasons get-metadata <node>`).

It exists as a thin read-only counterpart to `cmd_set_metadata`, so users can inspect the auxiliary metadata bag that the belief graph stores on each node (provenance, `retract_reason`, `source_type`, `pinned_sha`, `duplicate_of`, `superseded_by`, etc.) without the noise of the full `show` output.

## Contract

**Preconditions**
- `args.node_id` is a string identifying an existing node (otherwise `show_node` must raise).
- `args.key` is `None` or a string (from `nargs="?", default=None` in the parser).
- `_backend_kwargs(args)` must be able to resolve a backend — it can `sys.exit(1)` itself if `--pg` is set without a domain ID.

**Postconditions**
- On success, at least one line has been written to stdout:
  - one line containing just the value if `--key` was supplied and present,
  - one line per sorted key/value pair otherwise, or
  - a single `No metadata on <node>` line if no key was requested and the metadata dict is empty.
- On the "specific key missing" path, the function terminates the process with exit code 1.
- If `api.show_node` fails with `KeyError` or `PermissionError`, the process exits with code 1.

**Invariants / non-guarantees**
- `Visible_to` filtering is **not** applied here — `cmd_show` passes `_parse_visible_to(args)` to `show_node`, but this function does not. Access control depends entirely on the backend raising `PermissionError`.
- Mutating commands are not invoked; this is a read-only wrapper around `api.show_node`.

## Parameters

`args` is an `argparse.Namespace` produced by the CLI parser (`reasons get-metadata <node_id> [key]`):

| Attribute | Type | Source | Notes |
|---|---|---|---|
| `args.node_id` | `str` | positional, required | Passed straight through to `api.show_node`. |
| `args.key` | `str \| None` | positional, `nargs="?"`, default `None` | If truthy, performs a single-key lookup. **An empty-string key is treated as "no key"** because of `if args.key:`. |
| (everything else) | — | argparse + `_backend_kwargs` | `--db`, `--pg`, `--domain-id`, `--project-id`, `REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`: consumed by `_backend_kwargs(args)`. |

Edge cases not caught by the type system:
- If a user has a metadata key that happens to be the string `""`, they cannot retrieve it via this command (falls through to "print all").
- Passing `--` and then an empty key would be silently ignored.

## Return Value

Implicit `None`. All observable behavior is via:
- stdout writes (`print`),
- `sys.exit(1)` on error paths (raises `SystemExit`),
- `return` on the "no metadata, no key" path (also returns implicit `None`).

The caller (the CLI dispatch table in `main()`) does not inspect a return value; only the process exit code matters.

## Algorithm

1. `node = api.show_node(args.node_id, **_backend_kwargs(args))` inside a `try`.
2. If `show_node` raises `KeyError` (unknown node) or `PermissionError` (access-tag restriction in the backend), print `Error: ...` to stderr and `sys.exit(1)`.
3. Defensive read: `metadata = node.get("metadata") or {}`. Two cases collapse to `{}`:
   - `node` has no `"metadata"` key at all, or
   - `node["metadata"]` is `None`/empty.
4. **Specific key branch** — if `args.key` is truthy:
   - If the key is not present → stderr message `No metadata key '<key>' on <node_id>` and `sys.exit(1)`. This is deliberate: a missing key is a distinct outcome from a missing metadata dict, and gets a distinct exit code (1) vs the "no metadata at all, no key requested" path (0).
   - Otherwise print `metadata[args.key]` — uses Python `str()` formatting, **not** JSON, so dicts/lists print as their Python repr.
5. **List-all branch** — no key supplied:
   - If `metadata` is empty → print `No metadata on <node_id>` and `return` (exit code 0 — informational, not an error).
   - Otherwise iterate `sorted(metadata.items())` and print `f"{k}: {v}"` for each pair. Sorting is alphabetical on the **string key**, not on insertion order.

## Side Effects

- **Network/IO**: one call to `api.show_node(...)`, which may hit SQLite or a PostgreSQL backend.
- **stdout**: privileged channel for actual values.
- **stderr**: only for the error paths (`Error: ...`, `No metadata key ...`).
- **Process exit**: raises `SystemExit(1)` from within the function on three distinct paths:
  1. `show_node` raised `KeyError`/`PermissionError`;
  2. `_backend_kwargs` rejected the `--pg` config (`sys.exit(1)` inside that helper);
  3. `args.key` was specified but missing from the node's metadata.
- **No mutation** of the database, no writes to any resource besides stdout/stderr.

## Error Handling

| Condition | Behavior |
|---|---|
| `show_node` → `KeyError` (node not found) | `Error: '<node_id>'` to stderr; exit 1 |
| `show_node` → `PermissionError` | Same — `Error: ...` to stderr; exit 1 |
| `--pg` set but no `--domain-id`/`--project-id`/env var | `_backend_kwargs` itself prints `Error: --domain-id is required with --pg` and `sys.exit(1)` |
| `args.key` specified, key not in metadata | `No metadata key '<key>' on <node_id>` to stderr; exit 1 |
| `metadata` empty dict, no key | `No metadata on <node_id>` to stdout; exit 0 |

Notable *uncaught* failure modes:
- Any other exception from `show_node` (e.g. `ConnectionError`, `OSError` on SQLite) propagates out and will produce a Python traceback. This function assumes the underlying API only raises the two anticipated error types.
- If `node` is not a `dict` (violating the implied contract), `.get` will raise `AttributeError`.

## Usage Patterns

Typical invocations:
```
reasons get-metadata my-belief                 # list all metadata
reasons get-metadata my-belief retract_reason  # single value
reasons --pg "host=..." --domain-id abc get-metadata my-belief
```

Caller obligations:
- Read exit code (0 = success/informational, 1 = error). Callers relying on `cmd_get_metadata` should not depend on `args.key` being truthy vs `None` to distinguish error handling — both "missing key" and "unknown node" surface as exit 1.
- Don't rely on values being parseable — they are `str()`-coerced. If you need JSON, use `export`.

## Dependencies

- `api.show_node` — the only network/DB operation.
- `_backend_kwargs(args)` — decides between SQLite (`db_path`) and PostgreSQL (`pg_conninfo` + `domain_id`), and can short-circuit with an error/exit.
- `sys.stderr`, `sys.exit` — standard error surface.
- Nothing else from `reasons/` is used directly.

## Assumptions the type system does not enforce

1. `api.show_node` returns a mapping supporting `.get("metadata")`.
2. `node["metadata"]` is either a `dict` or `None` — if it were, say, a string, `.items()` in the list-all branch would raise `AttributeError`.
3. Metadata keys are strings, so `sorted(metadata.items())` sorting is well-defined.
4. Metadata values are printable — any object works via `str()`, but `set`/`dict` orderings could be surprising.
5. `args.key`, when present via `-` or similar, is routed to stderr rather than stdout. Split-stream callers must be aware.
6. `show_node` enforces access-control itself (raising `PermissionError`); if a backend implementation silently returns data, this command provides no gating.

## Topics to Explore

- [function] `reasons/cli.py:cmd_show` — Sibling command that already passes `visible_to` and renders the same metadata in a richer format; compare access-control handling.
- [function] `reasons/cli.py:_backend_kwargs` — The backend-selection helper invoked by every CLI command; the source of the `--pg` + `--domain-id` invariant.
- [function] `reasons/api.py:show_node` — The actual fetch, metadata shape, and `PermissionError` semantics this command depends on.
- [function] `reasons/cli.py:cmd_set_metadata` — The write side; shares the `(node_id, key, value)` shape but calls `api.set_metadata` directly.
- [general] `cli-visible-to-access-control` — How `--visible-to` is propagated across the CLI and where commands (like `cmd_get_metadata`) skip it entirely.

## Beliefs

- `cmd-get-metadata-uses-show-node` — Metadata is fetched exclusively via `api.show_node`, not through any dedicated metadata API.
- `cmd-get-metadata-missing-key-exits-1` — Requesting a nonexistent key raises `SystemExit(1)` and prints to stderr, unlike the empty-metadata path which exits 0.
- `cmd-get-metadata-empty-metadata-is-clean-exit` — When no key is requested and the metadata dict is empty, the command prints `No metadata on <node>` and returns normally (exit 0).
- `cmd-get-metadata-lacks-visible-to` — `cmd_get_metadata` does not accept or pass `--visible-to`, unlike `cmd_show`; access gating relies on `api.show_node` raising `PermissionError`.
- `cmd-get-metadata-prints-str-not-json` — Values are emitted via `print(metadata[key])` / `f"{k}: {v}"`, so nested values render as Python `str()` representations rather than JSON.
- `cmd-get-metadata-backend-kwargs-may-exit` — `_backend_kwargs(args)` can itself call `sys.exit(1)` before the `try` block runs, when `--pg` is set without a domain ID.
