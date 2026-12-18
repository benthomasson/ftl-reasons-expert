---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: _print_cascade in reasons/cli.py

# `_print_cascade` — Explanation

```python
def _print_cascade(result):
    """Print cascade results, splitting went_out from went_in."""
    went_out = result.get("went_out", [])
    went_in = result.get("went_in", [])
    if went_out:
        print(f"  Went OUT ({len(went_out)}):")
        for nid in went_out:
            print(f"    [-] {nid}")
    if went_in:
        print(f"  Went IN ({len(went_in)}):")
        for nid in went_in:
            print(f"    [+] {nid}")
```

## 1. Purpose

A small **stdout formatter** for the result of a truth-maintenance cascade operation (retract or assert). After a node is retracted or asserted, the reason-maintenance system propagates the change, potentially flipping many other nodes between `IN` and `OUT`. The API returns those two groups separately (`went_out` and `went_in`); this helper renders them in the CLI's conventional `[-]` / `[+]` markers with indentation, headers, and counts.

It exists to avoid duplicating this formatting in both `cmd_retract` and `cmd_assert` (and it is deliberately *not* used elsewhere — other commands like `_print_what_if_results` have richer per-item output with depth grouping and text).

## 2. Contract

- **Preconditions (assumed, not asserted)**: `result` is dict-like (has `.get`). The values under `"went_out"` / `"went_in"`, if present, are iterables of node-ID-ish values.
- **Postconditions**: Nothing is mutated. Output is written to `stdout`; no `stderr`, no return value.
- **Invariant**: Orders of `went_out` and `went_in` are preserved exactly as passed (no sorting, no dedup).
- **Empty behavior**: If both keys are absent or resolve to empty lists, the function prints **nothing at all** — no header, no blank line.

## 3. Parameters

- `result: dict` (informally) — typically the return value of `api.retract_node(...)` or `api.assert_node(...)`. Expected shape includes `"went_out": [id, ...]`, `"went_in": [id, ...]`, and (in `cmd_retract`) `"changed": [...]` / `"restoration_hints": [...]`.
  - **Edge case — missing keys**: `.get(k, [])` makes absence safe.
  - **Edge case — present-but-`None`**: `result.get("went_out")` returning `None` *would* make `if went_out:` falsy and skip it, so `None` is tolerated there. But if a truthy non-iterable (e.g., an `int`) were passed, `if` would pass and `for nid in went_out` would raise `TypeError`. Similarly `len()` on a truthy value requires `__len__`.
  - **Edge case — element types**: Assumes each `nid` "works" with f-string interpolation and is a node ID string. Non-strings are stringified, not validated.

## 4. Return Value

Returns `None`. All observable effect is I/O on `stdout`.

## 5. Algorithm (step by step)

1. `went_out = result.get("went_out", [])` — fetch the "went OUT" list, defaulting to `[]`.
2. `went_in = result.get("went_in", [])` — fetch the "went IN" list, defaulting to `[]`.
3. If `went_out` is truthy:
   - Print `"  Went OUT (N):"` with `N = len(went_out)`.
   - For each `nid` in order, print `"    [-] {nid}"`.
4. If `went_in` is truthy:
   - Print `"  Went IN (N):"`.
   - For each `nid` in order, print `"    [+] {nid}"`.
5. Return implicitly.

Notice the two-space indent on section headers and four-space indent on items — matching the CLI's general style (e.g. `cmd_retract` prints `"Retracted X"` with no indent, then calls this so headers appear nested under it).

## 6. Side Effects

- Writes to `stdout` (via `print`).
- **No** mutations of `result`, **no** DB/API access, **no** exception-catching, **no** flushing logic.
- Purely presentational; safe to call in tests where stdout is captured.

## 7. Error Handling

No `try/except`. Failure modes it does **not** guard:

- `AttributeError` if `result` is `None` or lacks `.get`.
- `TypeError` if a truthy non-iterable is stored under a key, or `len()` fails.
- Silent no-op for empty/absent keys.

Errors that *can* arise at the call site are unrelated (`cmd_retract` accesses `result["changed"]` with bracket lookups, which raises `KeyError` if the API omits the key — that's not this function's concern).

## 8. Usage Patterns

Called only inside `cmd_retract` and `cmd_assert`, and only on the "something changed" branch:

```python
# cmd_retract
if not result["changed"]:
    print(f"{args.node_id} is already OUT")
else:
    print(f"Retracted {args.node_id}")
    _print_cascade(result)
    if result.get("restoration_hints"):
        _print_restoration_hints(result["restoration_hints"])
```

```python
# cmd_assert
if not result["changed"]:
    print(f"{args.node_id} is already IN")
else:
    print(f"Asserted {args.node_id}")
    _print_cascade(result)
```

**Caller obligations**:
- Print the human action header ("Retracted X" / "Asserted X") *before* calling — this helper never emits it.
- Hand it the **result dict**, not just a list of changed IDs — the split between OUT and IN matters.
- Do not assume the function prints *something*; when there are no cascaded effects, callers are responsible for the resulting UX (in practice they always reach here with non-empty `changed`, and typically one of the two lists is non-empty, but that correlation isn't enforced).

Contrast with `cmd_accept_proposal`, which *parses the same shape manually* instead of reusing this helper:

```python
went_out = r["retract_result"].get("went_out", [])
print(f"  Cascade: {len(went_out)} node(s) went OUT")
```

so `_print_cascade` is one of several duplicative renderers — a hint that if you change the `[-]`/`[+]` convention you must touch only the retract/assert path here.

## 9. Dependencies

- **Builtins only** (`print`). No imports, no references to `api`, no format strings from elsewhere.
- Kept private (leading `_`), so not part of the CLI's public surface; safe to change its format as long as `cmd_retract`/`cmd_assert` outputs remain consistent.

## Assumptions Not Enforced

1. `result` is a mapping with `.get` — will `AttributeError` on non-dict input.
2. Each element of the two lists is a printable node ID (usually a `str`); no type check.
3. `wend_out` and `went_in` are disjoint when produced by the API — this function would print a node in both sections if the API ever put it in both (it does not dedupe or cross-check).
4. Semantics of the keys are provided by the API contract; the formatter trusts the naming (`went_out` = newly `OUT`, `went_in` = newly `IN`) but does not verify truth values.

## Topics to Explore

- [function] `reasons/cli.py:cmd_retract` — The primary caller; shows the "Retracted X" header pattern and how `restoration_hints` are printed right after `_print_cascade`.
- [function] `reasons/api.py:retract_node` — Produces the `{changed, went_out, went_in, restoration_hints}` result shape this formatter consumes; worth confirming which nodes land in each list.
- [function] `reasons/cli.py:_print_restoration_hints` — Sibling formatter called immediately after `_print_cascade` in `cmd_retract`; together they define the retraction UX.
- [file] `tests/test_cli.py` — Tests exercising the CLI output format; useful for seeing the exact expected strings (indentation, brackets, counts).
- [general] `truth-maintenance-cascade-semantics` — Why `changed` differs from `went_out`/`went_in` in this API, and how propagation decides which nodes flip.

## Beliefs

- `_print_cascade-requires-dict-like-result` — `_print_cascade` assumes its argument has a `.get()` method; a non-mapping argument raises `AttributeError`.
- `_print_cascade-tolerates-missing-keys` — Absent `went_out`/`went_in` keys default to empty lists and produce no output rather than raising.
- `_print_cascade-does-not-print-action-header` — Callers (`cmd_retract`, `cmd_assert`) must print the "Retracted X"/"Asserted X" line themselves before invoking this formatter.
- `_print_cascade-is-a-pure-formatter` — The only side effect is `stdout` writes; the result dict is not mutated and no API/DB call is made.
- `_print_cascade-preserves-input-order` — Items are printed in the exact order found in `went_out`/`went_in`; no sorting or deduplication occurs.
