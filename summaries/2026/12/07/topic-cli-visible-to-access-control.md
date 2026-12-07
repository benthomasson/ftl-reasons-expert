---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: How `--visible-to` is propagated across the CLI and where commands (like `cmd_get_metadata`) skip it entirely.

## How `--visible-to` is propagated

### 1. CLI registration is command-specific, not global

`reasons/cli.py` is described as “Thin wrappers around `reasons.api`” at the top of the file. The actual `--visible-to` flag is registered with repeated `p.add_argument("--visible-to", metavar="TAG,TAG", ...)` calls:

- First observed at `reasons/cli.py:3382`
- Last observed at `reasons/cli.py:4135`
- 21 total `add_argument` registrations in that block

Examples:

- `reasons/cli.py:3382` — `"Only show nodes whose access_tags are a subset of these tags"`
- `reasons/cli.py:3678` — `"Only publish nodes whose access_tags are a subset of these tags"`
- `reasons/cli.py:3698` — `"Only export nodes whose access_tags are a subset of these tags"`
- `reasons/cli.py:3770` — `"Only include nodes whose access_tags are a subset of these tags"`

This means `--visible-to` is added to selected command parsers, not as a single global flag. If a subcommand’s parser does not call `add_argument("--visible-to", ...)`, argparse will not accept that flag for that subcommand and `args.visible_to` will not exist for that command.

Tests confirm the flag is accepted by several commands:

- `tests/test_cli.py:205` — `status --all --visible-to public`
- `tests/test_cli.py:287` — `show fin --visible-to hr`
- `tests/test_cli.py:334` — `explain fin --visible-to hr`
- `tests/test_cli.py:360` — `trace fin --visible-to hr`
- `tests/test_cli.py:1310` — `trace-access-tags fin --visible-to hr`
- `tests/test_check_quotes.py:504` — `check-quotes --visible-to public`

### 2. Expected propagation path

The intended chain is:

```text
argparse parser
  -> p.add_argument("--visible-to", ...)
  -> args.visible_to  (likely a TAG,TAG string from the metavar)
  -> cmd_* handler calls an api function
  -> api function calls a reasons.pg method with visible_to=...
  -> pg method filters with _is_visible(meta, visible_to)
  -> filtered output
```

The `reasons/pg.py` side clearly supports this propagation. Many methods accept `visible_to=None` and filter when it is set:

- `reasons/pg.py:649` — `def get_status(self, visible_to=None):`
- `reasons/pg.py:678` — `def show_node(self, node_id, visible_to=None):`
- `reasons/pg.py:736` — `def search(self, query, visible_to=None, format="markdown", include_out=False):`
- `reasons/pg.py:940` — `def lookup(self, query, visible_to=None, include_out=False):`
- `reasons/pg.py:1082` — `def list_negative(self, visible_to=None, model="claude", skip_llm=False):`
- `reasons/pg.py:1258` — `def list_gated(self, visible_to=None):`
- `reasons/pg.py:1342` — `def export_network(self, visible_to=None):`
- `reasons/pg.py:1830` — `def compact(self, budget=500, truncate=True, visible_to=None, include_out=False):`
- `reasons/pg.py:2125` — `def explain_node(self, node_id, visible_to=None):`
- `reasons/pg.py:2132` — `def trace_assumptions(self, node_id, visible_to=None):`
- `reasons/pg.py:2142` — `def trace_access_tags(self, node_id, visible_to=None):`

The repeated filtering pattern is:

```python
if visible_to is not None and not self._is_visible(meta, visible_to):
    ...
```

Examples:

- `reasons/pg.py:666` in `get_status`
- `reasons/pg.py:696` in `show_node`
- `reasons/pg.py:775` in `search`
- `reasons/pg.py:986` in `lookup`
- `reasons/pg.py:2157` in `trace_access_tags`

Additional propagation inside `pg.py`:

- `reasons/pg.py:791` — `search` passes `visible_to` into `_expand_neighbors(cur, matched_ids, visible_to)`
- `reasons/pg.py:1856-1868` — `compact` filters nogoods based on visible node IDs
- `reasons/pg.py:2129` — `explain_node` passes `visible_to` into `_explain_recursive(cur, node_id, visible_to, set())`
- `reasons/pg.py:3428` — `_explain_recursive(..., visible_to, ...)` continues recursive filtering

So on the backend side, `visible_to=None` means “no visibility filtering,” while a non-`None` value means “hide/deny anything whose metadata is not visible to those tags.”

However, the exact CLI-to-API wiring is **not shown** in the observations. We do not see a call like:

```python
api.some_function(..., visible_to=args.visible_to)
```

or any conversion of the comma-separated `TAG,TAG` string into a list before passing it downward. That part is missing.

### 3. Where `cmd_get_metadata` skips `--visible-to` entirely

`cmd_get_metadata` is defined at:

- `reasons/cli.py:760` — `def cmd_get_metadata(args):`

But all observed `--visible-to` registrations begin much later, at:

- `reasons/cli.py:3382`

There is no observed `add_argument("--visible-to", ...)` associated with `cmd_get_metadata`. Therefore, based on the provided observations, the parser for `get-metadata` does not expose `--visible-to`.

Because argparse only creates `args.visible_to` for parsers that define that argument, `cmd_get_metadata` has no flag value to propagate. In that sense it skips `--visible-to` entirely: the command cannot receive it from the CLI, so it cannot pass it into the API or `reasons.pg`.

This is the key structural difference:

```text
status/show/explain/trace/export/... parsers:
    define --visible-to
    -> args.visible_to exists
    -> command may forward it

cmd_get_metadata parser:
    no observed --visible-to registration
    -> args.visible_to is not created for that command
    -> cmd_get_metadata cannot forward it
```

The observations do not include the body of `cmd_get_metadata`, so we cannot prove that it never reads `getattr(args, "visible_to", None)`. But since the flag is not registered for that parser, such a read would almost always be `None` unless some other mechanism injected it. No such mechanism appears in the observations.

### What is missing

To fully verify the exact propagation, we would need:

- The body of `cmd_get_metadata` at `reasons/cli.py:760`
- CLI callsites showing `visible_to=args.visible_to`
- The relevant `reasons/api.py` function signatures
- Any helper that parses `TAG,TAG` into a list
- The implementation of `_is_visible`
- The parser-to-command mapping for the `add_argument("--visible-to", ...)` calls at lines `3382-4135`

The current observations are sufficient to show that `--visible-to` is registered on selected command parsers and that `reasons.pg` methods implement optional filtering, but not to trace every exact CLI callsite.

## Topics to Explore

- [function] `reasons/cli.py:cmd_get_metadata` — Inspect the body to confirm exactly which API call it makes and whether it ever reads or forwards `visible_to`.
- [file] `reasons/api.py` — Find the API functions called by the CLI wrappers and verify which accept `visible_to` and how they pass it into `reasons.pg`.
- [function] `reasons/pg.py:_is_visible` — Review the actual subset check that implements `access_tags are a subset of visible_to`.
- [file] `tests/test_cli.py` — See which commands have `--visible-to` coverage and whether `get-metadata` has any equivalent tests.
- [general] `visible-to-argument-parsing` — Determine whether `TAG,TAG` is parsed in the CLI, API layer, or `pg.py`, and whether malformed tags are validated.

## Beliefs

- `visible-to-registrations-are-command-scoped` — `--visible-to` is registered through 21 `add_argument` calls in `reasons/cli.py` from line 3382 to 4135, not through a single observed global flag.
- `pg-visible-to-defaults-to-none` — All observed `reasons/pg.py` methods that accept `visible_to` default it to `None`, and `None` disables the visibility check.
- `pg-visible-to-enables-metadata-filtering` — Methods such as `get_status`, `show_node`, `search`, `lookup`, `compact`, `explain_node`, and `trace_access_tags` call `_is_visible(meta, visible_to)` when `visible_to` is not `None`.
- `cmd-get-metadata-has-no-observed-visible-to-registration` — `cmd_get_metadata` is defined at `reasons/cli.py:760`, while no `--visible-to` registration appears before line 3382, so its parser does not expose the flag in the provided observations.
- `cli-to-api-visible-to-wiring-is-unobserved` — The observations show CLI flag registration and `pg.py` filtering, but do not show the `cmd_* -> reasons.api -> reasons.pg` callsite that passes `visible_to` through.
