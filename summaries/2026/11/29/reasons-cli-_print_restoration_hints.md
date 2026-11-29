---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: _print_restoration_hints in reasons/cli.py

## `_print_restoration_hints`

### Purpose

A small output-formatting helper used by the CLI to explain **why a multi-premise SL node just went OUT** after a retraction cascade, and to show the user an actionable command to restore it under OR semantics (`--any`). It exists so that retracting a premise doesn't silently cascade into "everything downstream is OUT" without telling the user that the failure may be a mis-encoding (ALL vs ANY) rather than a genuine loss of support.

It is a pure presentation helper — the analysis of *which* nodes went OUT and *which* premises survived lives in `api.retract_node`; this function just renders pre-computed hints.

### Contract

**Preconditions (implicit, not enforced):**
- `hints` is an iterable of dicts.
- Each dict has exactly the keys used below: `"node_id"` (str), `"surviving_premises"` (list of str), `"all_premises"` (str, pre-formatted for display).
- `surviving_premises` is non-empty. If it's empty, `", ".join([])` returns `""` and the printed "restore" command becomes `reasons add-justification <id> --sl  --any` — syntactically broken.
- IDs/antecedent names are assumed to contain no spaces or shell metacharacters, because they are interpolated into a shell command without quoting.

**Postconditions:**
- All hints are written to `sys.stdout`; no return value; no state mutated.
- No caller-visible return.

**Invariant:** For empty `hints`, the function is a no-op. The upstream call site already guards with `if result.get("restoration_hints"):`, so an empty list would not reach here anyway.

### Parameters

| Name | Type | Meaning | Notes |
|---|---|---|---|
| `hints` | `Sequence[dict]` | One entry per multi-premise SL node that just went OUT while retaining at least one IN antecedent. | The dict shape is not a dataclass or `TypedDict`; it's a plain dict produced by `api.retract_node`. The asymmetry between `all_premises` (a string) and `surviving_premises` (a list) is not type-checked anywhere. |

Edge cases that aren't guarded:
- `hint["surviving_premises"]` empty → invalid `--sl` argument printed.
- `hint["surviving_premises"]` containing non-strings → `str.join` raises `TypeError`.
- IDs containing whitespace or shell-special chars → broken CLI command that the user would copy.
- `hints` as a generator → works (single iteration).

### Return Value

`None`. Caller must not depend on output; all effects are prints.

### Algorithm

For each `hint` in `hints`:

1. Build `surviving = ", ".join(hint["surviving_premises"])` — a display/argument-friendly string.
2. Print a 5-line block:
   - Header note identifying the node that went OUT and the reason (ALL-premise justification).
   - The *pre-formatted* `all_premises` string indented under the header.
   - The surviving premises still IN (reuses the joined string).
   - A suggestion line ("If any single premise is sufficient, restore with:").
   - A concrete `reasons add-justification <node> --sl <surviving> --any` command.

No branching, no deduplication, no sorting, no truncation. Order is exactly the list order from the API.

### Side Effects

- Writes to `sys.stdout` only (via `print`). No files, DB, network, or state changes.
- No `file=sys.stderr` overrides, so output is interleaved with the surrounding `cmd_retract` output on the normal success path.

### Error Handling

No try/except. These propagate:
- `KeyError` if any of `"node_id"`, `"surviving_premises"`, or `"all_premises"` is missing.
- `TypeError` if `surviving_premises` is not iterable of strings.
- `AttributeError` if `hints` is `None` (caller's `if result.get(...)` guards against this).

This is deliberate for a "trusted internal output path" — the dict shape is produced once, in `api.retract_node`, so validation is upstream.

### Usage Patterns

Only one call site, in `cmd_retract`:

```python
if result.get("restoration_hints"):
    _print_restoration_hints(result["restoration_hints"])
```

Caller obligations:
- Only call when `restoration_hints` is a truthy list (otherwise noise).
- Call **after** `_print_cascade` so the "went OUT" list context precedes the hint.
- Ensure the API has already computed both `all_premises` and `surviving_premises` (the latter as a list, the former as a display string).

### Dependencies

- Python built-ins only (`print`, `str.join`).
- Implicit contract with `reasons.api.retract_node` (the producer of the hint dicts).
- Implicitly, the printed command assumes the `reasons` CLI has an `add-justification` subcommand with `--sl` and `--any` flags — which it does (see `cmd_add_justification` and its argparse definition).

### Assumptions Not Enforced by the Type System

- `hints` is `Sequence[dict]` — no `TypedDict`, no dataclass. A missing key produces a runtime `KeyError`, not an import-time error.
- `all_premises` is **already joined**, while `surviving_premises` is a **raw list**. The two fields are semantically parallel but structurally different, and this asymmetry is not documented at the type level.
- `surviving_premises` is non-empty and contains shell-safe tokens.
- The `--any` semantics of `add-justification` will correctly OR-expand the `--sl` list into one justification per premise (verify against `api.add_justification`).

## Topics to Explore

- [function] `reasons/cli.py:cmd_retract` — The only caller; shows how `restoration_hints` from the API is gated and ordered after `_print_cascade`.
- [general] `restoration-hints-api` — How `api.retract_node` decides which multi-premise SL nodes get flagged and constructs `all_premises` vs `surviving_premises`.
- [general] `any-mode-justification` — What `--any` actually does in `api.add_justification` and why it's the correct remedy for an over-strong ALL encoding.
- [function] `reasons/cli.py:_warn_multi_premise` — Sibling advisory helper that emits the equivalent warning at *add time* rather than retract time.
- [file] `tests/test_cli.py` — Existing coverage of CLI formatting helpers; check whether `_print_restoration_hints` has direct or only end-to-end test coverage.

## Beliefs

- `restoration-hints-emitted-only-by-cmd-retract` — `_print_restoration_hints` is called from exactly one site, `cmd_retract`, and only when `result.get("restoration_hints")` is truthy.
- `hint-dict-requires-three-keys` — Every hint dict must contain `node_id` (str), `surviving_premises` (list of str), and `all_premises` (pre-formatted str); the function has no fallbacks for missing keys.
- `all-premises-vs-surviving-premises-shape-is-asymmetric` — `all_premises` is printed verbatim as a string, whereas `surviving_premises` is joined with `", "` by this function; the API producer must respect this asymmetry.
- `restoration-command-uses-any-mode` — The emitted command `reasons add-justification <node> --sl <surviving> --any` converts an ALL-semantics justification into per-premise OR justifications.
- `restoration-hints-print-to-stdout` — The function only writes to `sys.stdout` via `print`; it returns `None` and performs no other I/O.
