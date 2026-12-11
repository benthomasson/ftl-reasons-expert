---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Function: cmd_contradictions in reasons/cli.py

# `cmd_contradictions` — Explanation

## Purpose

Implements the `reasons contradictions` CLI subcommand. It runs LLM-based contradiction detection over the belief network (turning contradictions into nogoods — sets of beliefs that cannot all be IN) and can *also* apply a previously reviewed plan file of detected contradictions via dependency-directed backtracking.

It exists so that belief network integrity work has a two-phase workflow: (1) run detection, which produces a *reviewable* markdown plan file, and (2) run again with `--accept <plan>` to actually apply the detected nogoods. This prevents the LLM from silently modifying the network.

## Contract

**Preconditions**
- Caller passes an `argparse.Namespace` (from `main()`) with attributes: `accept`, `ids`, `model`, `timeout`, `sample`, `auto_apply`, `semantic`, `embedding_model`, `output`, `db`, plus backend kwargs these helpers read (`pg`, `domain_id`, `project_id`).
- Backend **must be SQLite** — enforced by `_require_sqlite(args, "detect-contradictions")`, which calls `sys.exit(1)` if `--pg`/`REASONS_PG_CONNINFO` is set. This is because `api.detect_contradictions` / `api.apply_contradiction_plan` are SQLite-only.
- If `args.accept` is set, the path must exist or the command exits with code 1.

**Postconditions**
- Either (a) the plan file has been parsed and applied (may register nogoods, cascade beliefs OUT, retract nodes), or (b) the detection routine has run and — if not `--auto_apply` — a plan file has been written to `args.output`.
- Cost summary is emitted to **stderr** if the LLM was used (never stdout).

**Invariants**
- The two modes are mutually exclusive: with `--accept`, detection is **not** run.
- Errors returned by the API are printed to stderr; the process still exits 0 for *partial* failure (see below).

## Parameters

| Attribute | Meaning |
|---|---|
| `args.accept` | Path to a reviewed contradiction plan file. Presence switches the function into **apply mode**. `None` = detection mode. |
| `args.ids` | List of belief IDs to restrict detection to. Empty list is coerced to `None` (means "all IN beliefs"). |
| `args.model` | LLM identifier, default `"claude"`. Passed through unchanged to `api.detect_contradictions`. |
| `args.timeout` | Integer seconds; forwarded to the LLM call. Default 600. |
| `args.sample` | Optional `int`; sample N beliefs instead of all. `None` = no sampling. |
| `args.auto_apply` | Bool. When `True`, detected contradictions are applied immediately and **no plan file is written** (`output_path=None`). |
| `args.semantic` | Bool. Cluster beliefs by embedding before sending to LLM. |
| `args.embedding_model` | Optional model name for semantic clustering (defaults handled in `api`). |
| `args.output` | Plan file path (default `"proposed-contradictions.md"`). Used only when `--auto_apply` is false. |
| `args.db` | SQLite path (default `api.DEFAULT_DB`) — only relevant because `_require_sqlite` rejected PG. |

## Return Value

Returns `None` in all cases. Results are printed to stdout/stderr. Exit code is normally 0, but:
- `sys.exit(1)` from `_require_sqlite` if `--pg` is set.
- `sys.exit(1)` if `--accept` file does not exist.

## Algorithm

### Phase 0: Backend guard
`_require_sqlite(...)` prints an error and exits 1 if `args.pg` (or env var) is truthy. `cmd_contradictions` is explicitly SQLite-only.

### Phase 1a — Apply mode (`--accept`)
1. Build a `Path` from `args.accept`; exit 1 if missing.
2. `api.parse_contradiction_plan(text)` returns a `plan` — a list of `APPLY` entries. If falsy (empty), print `"No APPLY entries found in plan file."` and return (exit 0).
3. `api.apply_contradiction_plan(plan, db_path=args.db)`:
   - For each `err` in `result["errors"]`, print `  ERROR: <err>` to **stderr**.
   - If `result["nogoods"]` is non-empty, print each applied nogood with `id`, `nogood_id`, and number of `changed` nodes.
   - Otherwise, print `"No nogoods to apply."`.
4. **Return** — detection is skipped.

Note: application errors are printed but the process still exits 0. Callers must inspect stderr to know whether the plan *fully* applied.

### Phase 1b — Detection mode
1. `from .llm import reset_cost_tracker, format_cost_summary`; `reset_cost_tracker()` zeroes any per-process LLM cost counters.
2. `model = args.model or "claude"`.
3. `output = args.output` (e.g. `proposed-contradictions.md`).
4. Invoke `api.detect_contradictions(...)`:
   - `output_path` is `None` when `--auto-apply` — because auto-apply should not also produce a review file.
   - Otherwise it's `output`.
5. The return dictionary is expected to contain at least: `contradictions`, `checked`, `total_in`, `found`, `applied` (and optionally `applied_details`).

### Phase 2 — Reporting detection results
- If `contradictions` is empty: print `"No contradictions detected among N IN beliefs."` and return.
- Else, iterate contradictions. For each:
  - Print `  [NOGOOD] <id>` with optional `(<severity>)`.
  - Print `    Claims: a, b, c` — joins `c["claims"]`.
  - Print `    Analysis: <analysis>` if present.
- Print summary lines:
  ```
  Checked X of Y IN beliefs
    Found: F  Applied: A
  ```
- Then branch:
  - `args.auto_apply` **and** `result["applied_details"]` was returned → iterate `applied_details`, print `id`, `nogood_id`, and `len(changed)` — mirrors the shape of apply-mode reporting.
  - `not args.auto_apply` → print the review handoff:
    ```
    Wrote <output> — review, then run:
      reasons contradictions --accept <output>
    ```
  - `args.auto_apply` **without** `applied_details` → print nothing (a deliberate no-op; no file was written to mention).
- Finally, `format_cost_summary()`; if truthy, print to stderr.

## Side Effects

- **DB mutations** (apply mode and auto-apply): nogoods recorded, dependent beliefs can cascade OUT via `api.apply_contradiction_plan` / `api.detect_contradictions`.
- **Filesystem reads**: the plan file (`--accept`).
- **Filesystem writes** (detection mode, non-auto-apply): plan markdown at `args.output`.
- **LLM subprocess/network calls**: via `api.detect_contradictions` (cost tracked).
- **stdout**: formatted results.
- **stderr**: error messages, cost summary.
- **`sys.exit`**: for the SQLite guard and missing `--accept` file.

## Error Handling

- **Backend mismatch** (`--pg`): hard exit via `_require_sqlite`.
- **Missing plan file**: `sys.exit(1)` after printing to stderr.
- **Empty plan file** (no `APPLY` entries): soft return — exit 0, prints a message.
- **Plan application errors**: `result["errors"]` entries printed to stderr but **not** raised. Only a partial-success signal. This means applying a plan can silently leave the network partially updated; callers should grep stderr for `ERROR:`.
- **Missing keys on the `result` dict**: not defended. E.g. `result["contradictions"]`, `result["checked"]`, `result["total_in"]`, `result["found"]`, `result["applied"]` — a `KeyError` would propagate if `api.detect_contradictions` ever changed its return shape. `analysis` on individual contradictions is defended with `.get("analysis")`; `severity` likewise; `applied_details` likewise. `c['id']` and `c['claims']` are **not** defended.
- **LLM failures**: not caught here — `invoke_model` is deeper inside `api.detect_contradictions`, which is where exceptions surface.

## Usage Patterns

```
# Detect, produce plan file
reasons contradictions --timeout 900 -m claude

# Detect on a subset, sample, semantic clustering
reasons contradictions id-a id-b id-c --sample 50 --semantic --embedding-model all-MiniLM-L6-v2

# One-shot: detect and apply (no plan file)
reasons contradictions --auto-apply

# Apply a previously reviewed plan
reasons contradictions --accept proposed-contradictions.md
```

**Caller obligations**
- When using `--accept`, review the plan file before applying — this path bypasses all validation that detection mode would have performed.
- When using `--auto-apply`, inspect stderr, not just exit code, to confirm application succeeded.
- Do not combine `--accept` with detection-only flags (`--semantic`, `--auto-apply`, etc.) — they're ignored when `--accept` is present.
- Only SQLite backends are supported; the command will exit before touching a PostgreSQL connection string.

## Dependencies

- `reasons/api.py`:
  - `parse_contradiction_plan(text) -> list[dict]`
  - `apply_contradiction_plan(plan, db_path=...) -> {"errors": list, "nogoods": list[dict], "applied": int}`
  - `detect_contradictions(belief_ids=..., model=..., timeout=..., sample=..., auto_apply=..., semantic=..., embedding_model=..., output_path=..., db_path=...) -> dict`
  - `DEFAULT_DB`
- `reasons/llm.py`: `reset_cost_tracker()`, `format_cost_summary()` — used to report LLM cost spent during detection.
- `pathlib.Path`, `sys` (stdlib).
- Helpers defined in `reasons/cli.py`: `_require_sqlite`.
- Argparse wiring lives under the `contradictions` sub-parser block in `main()`, which defines `ids`, `-m/--model`, `--timeout`, `--sample`, `--auto-apply`, `--semantic`, `--embedding-model`, `-o/--output`, `--accept`.

## Assumptions Not Enforced by the Type System

1. **Result dict shape** — `detect_contradictions` and `apply_contradiction_plan` are duck-typed; any required key missing from the returned dict will surface as a `KeyError` in the CLI rather than a `ValueError` with a helpful message.
2. **`args.output` is meaningful in detection mode** — but when `--auto-apply` is on, the caller supplies it anyway (it comes from the argparse default); the function simply ignores it by passing `output_path=None`.
3. **`contradictions[*]['claims']` is an iterable of strings** — `.join(c['claims'])` fails if it's `None` or holds non-strings; not validated here.
4. **`args.timeout` / `args.sample` are integers** — no coercion in this function; relies on argparse type conversion.
5. **`args.model` is an accepted model identifier** — `"claude"` is the default; `api.detect_contradictions` is the only place this is validated/mapped to a concrete invokable.
6. **The plan file is UTF-8 readable** — `accept_path.read_text()` with the default encoding; a binary or non-UTF-8 file would raise `UnicodeDecodeError`, unhandled here.

## Topics to Explore

- [function] `reasons/api.py:detect_contradictions` — The actual contradiction-discovery pipeline (sampling, semantic clustering, LLM prompting, auto-apply loop) that `cmd_contradictions` wraps.
- [function] `reasons/api.py:parse_contradiction_plan` — Defines the plan-file grammar; needed to understand what the CLI is accepting before `apply_contradiction_plan`.
- [function] `reasons/api.py:apply_contradiction_plan` — Performs dependency-directed backtracking; the source of the `{"errors", "nogoods", "applied"}` shape this function prints.
- [file] `reasons/llm.py` — `reset_cost_tracker` / `format_cost_summary` token-accounting semantics; explains why cost is stderr-only.
- [file] `tests/test_cli.py` — Test cases that pin the CLI's output/exit-code behavior for both modes.

## Beliefs

- `cmd-contradictions-requires-sqlite` — `cmd_contradictions` exits with status 1 whenever `--pg` or `REASONS_PG_CONNINFO` is set, via `_require_sqlite(args, "detect-contradictions")`.
- `cmd-contradictions-has-two-mutually-exclusive-modes` — When `args.accept` is truthy the function performs only plan application; detection mode is unreachable in that branch.
- `cmd-contradictions-auto-apply-suppresses-output-file` — With `--auto-apply`, `output_path=None` is passed to `api.detect_contradictions`, so no plan file is written.
- `cmd-contradictions-accept-swallows-apply-errors` — Errors returned from `apply_contradiction_plan` are printed to stderr but do not change the process exit code; partial application still exits 0.
- `cmd-contradictions-prints-cost-to-stderr` — LLM cost summary from `format_cost_summary()` is emitted to stderr, never stdout, so it is safe to pipe stdout into a parser.
