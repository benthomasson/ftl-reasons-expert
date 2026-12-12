---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Function: _parse_tag_filters in reasons/cli.py

# `_parse_tag_filters` — Explanation

## Purpose

`_parse_tag_filters` is a small adapter between argparse output and the tag-filter contract of the data API (`reasons.api`). It collects the repeated (multi-value) tag flags from an argparse `Namespace` into a `dict[str, list[str]]` that `api.search` and `api.list_nodes` accept via their `tag=` keyword argument.

It exists because the CLI models each tag-prefix filter as an `action="append"` argument (`--topic X --topic Y`), while the backend expects a single dict keyed by prefix. This function normalizes the two shapes and, critically, returns `None` (not `{}`) when nothing was supplied — the API uses `None` to mean "do not constrain by tag".

## Contract

**Preconditions**
- `args` is an argument container compatible with `getattr` (normally the `argparse.Namespace` produced by `main()`).
- Attributes for the flags correspond to `add_argument(..., action="append")`, so the value is either `None` (flag absent) or a `list[str]` (flag supplied one or more times).

**Postconditions**
- Returns `None`, OR a non-empty `dict[str, list[str]]` where every list is non-empty.
- The returned dict never contains the key `"workflow_status"`; that source key is emitted under `"status"`.
- Keys present in the returned dict are a subset of `{"topic", "origin", "priority", "stream", "tag", "status"}`.

**Invariants**
- Pure function: no I/O, no mutation of `args`, no caching, no environment reads.
- Deterministic key insertion order (topic, origin, priority, stream, tag, status) though Python dicts keep insertion order and callers should not rely on it.

## Parameters

`args` — any object exposing these five attributes (all optional via `getattr(..., None)`):
- `topic` — `list[str] | None` from `--topic` (`cmd_search`, `cmd_list`)
- `origin` — `list[str] | None` from `--origin`
- `priority` — `list[str] | None` from `--priority`
- `stream` — `list[str] | None` from `--stream`
- `tag` — `list[str] | None` from `--tag PREFIX:VALUE`
- `workflow_status` — `list[str] | None` from `--workflow-status`

Edge cases:
- Attribute absent → treated as `None`, skipped. This makes the helper safe to call from tests or older CLI shapes that don't define every flag.
- Empty list → also skipped (via `if vals:`).
- Strings that are empty (`[""]`) are **not** cleaned; they are passed through verbatim. The function does no stripping, splitting, or validating.

## Return Value

- `None` when no attribute was truthy. This signals "no tag filter" to the API. Returning `{}` instead would force the caller/backend to distinguish "empty filter" from "no filter"; `None` is the explicit sentinel.
- Otherwise, a dict mapping tag-prefix string → `list[str]` of values. Callers pass this directly as `tag=_parse_tag_filters(args)`.

The caller must treat `None` and a truthy dict the same as far as structure — the argument is always "tag filter, or absent".

## Algorithm

```
filters = {}
for key in ("topic", "origin", "priority", "stream", "tag"):
    vals = getattr(args, key, None)
    if vals:                     # skips None and empty list
        filters[key] = vals
ws = getattr(args, "workflow_status", None)
if ws:
    filters["status"] = ws       # rename to tag prefix "status"
return filters or None           # {} → None
```

Three things to internalize:

1. **`getattr` with default** makes the function duck-typed: no attribute required, no `AttributeError`.
2. **`if vals:`** rather than `if vals is not None:` — this skips empty lists, so a namespace with `topic=[]` behaves the same as one missing the attribute.
3. **The `workflow_status` → `status` rename** is deliberate. The tag-prefix convention on nodes (see `--tag PREFIX:VALUE` and the user-facing `status:...` tag) uses the bare prefix `status`, not `workflow_status`. The argparse dest name is longer only for CLI ergonomics.

## Side Effects

None. The function does not print, log, read `os.environ`, write files, or mutate `args`. It allocates one dict and possibly one list-reference per present key (it stores the same list object from `args`; it does not copy). Callers should not mutate the returned lists if they still care about `args`.

## Error Handling

No exceptions are raised by the function itself:
- `getattr(args, default)` never fails for a normal object.
- No indexing, arithmetic, or string parsing that could fail.

There is no validation of the returned values — if a user passed `--topic ""`, an empty string lands in `filters["topic"]` and the API call will likely just find nothing. Likewise a caller-provided non-list value (e.g. a plain `str`) is stored unchanged and the backend may iterate it character by character. Neither is caught here.

The downstream `api.search` / `api.list_nodes` call can still fail (e.g. SQL issues), but this function has no role in that.

## Usage Patterns

Two call sites, both inside this file:

- `cmd_search` — `tag=_parse_tag_filters(args)` alongside the other `api.search(...)` kwargs.
- `cmd_list` — `tag=_parse_tag_filters(args)` passed with `status=args.status` (this `status` is the IN/OUT truth-value filter, **not** the tag prefix; the two are unrelated despite the shared word).

Caller obligations:
- Do not modify the returned dict/lists if you want `args` to remain pristine.
- If you need to build a tag filter programmatically (not from argparse), you must supply list-valued attributes; the function is not a general-purpose normalizer for scalar values.

## Dependencies

- **None** at module level. Only builtin `getattr` and `dict`. The function is intentionally dependency-free so it can be imported/unit-tested without any of the heavier helpers in the file.
- Implicitly depends on the argparse declarations in `main()` using `action="append"` for `--topic`, `--origin`, `--priority`, `--stream`, `--tag`, `--workflow-status`. If someone changed one of those to `store`, `getattr` would return a `str`, and while this function would still pass it through, the API would receive the wrong shape.

## Topics to Explore

- [function] `reasons/cli.py:cmd_search` — Shows how `tag=_parse_tag_filters(args)` is threaded into `api.search` alongside other filters; verify how the backend interprets `tag={"status": [...]}` as `status:*`.
- [function] `reasons/cli.py:cmd_list` — Illustrates the potential confusion between `status=args.status` (IN/OUT filter) and the `status` key inside the tag dict; make sure you understand they target different columns.
- [general] `argparse action="append"` — The behavior this helper relies on: absent → `None`, present once → `[value]`, present N times → `[v1, ..., vN]`.
- [file] `tests/test_cli.py` — Any tests that exercise tag filtering end-to-end from the CLI; how `--topic`, `--workflow-status`, and `--tag` are asserted.
- [general] `tag-prefix-convention` — The `PREFIX:VALUE` scheme used by `--tag` and elsewhere in the codebase; it explains why `workflow_status` is renamed to `status` here.

## Beliefs

- `_parse_tag_filters-returns-none-when-empty` — The function returns `None` (not `{}`) when no filter flags are set, so callers can distinguish "no filter" from "empty filter".
- `_parse_tag_filters-renames-workflow-status` — It maps the argparse dest `workflow_status` to the returned key `status`, aligning with the tag prefix `status:*` used elsewhere.
- `_parse_tag_filters-requires-list-values` — It assumes each value comes from `action="append"` (a `list[str]`); scalar or iterable-of-characters inputs are silently passed through and could break downstream iteration.
- `_parse_tag_filters-is-pure` — It performs no I/O, raises no exceptions, and does not mutate `args` (it stores the original list object, not a copy).
- `_parse_tag_filters-feeds-api-search-and-list` — It is used exclusively as the `tag=` argument to `api.search` and `api.list_nodes`.
- `_parse_tag_filters-tolerates-missing-attrs` — Using `getattr(args, key, None)` means namespaces that omit some flags (tests, older CLI shapes) still work without error.
