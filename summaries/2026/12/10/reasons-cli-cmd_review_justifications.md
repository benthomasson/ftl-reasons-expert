---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: cmd_review_justifications in reasons/cli.py

# `cmd_review_justifications`

## Purpose

This is the CLI handler behind `reasons review-justifications`. It runs an LLM-assisted audit over every **multi-antecedent SL justification** in the network to check whether each was originally modeled with the right semantics:

- **ALL** — the classic SL rule: *every* antecedent must be IN for the consequent to be IN.
- **ANY** — the antecedent set was really an OR; each one independently justifies the consequent (typically modeled as multiple SL justifications, one per antecedent).
- **MIXED** — some antecedents are required together, while others are independently sufficient.

The command exists because `reasons add --sl a,b,c` silently creates an ALL justification, and this is a common modeling mistake. Rather than mutating the graph, `review-justifications` produces a **read-only analysis + fix suggestions** (e.g. `reasons add-justification X --sl a --any`), leaving the operator to apply them.

## Contract

**Preconditions**
- `args` is the argparse `Namespace` for the `review-justifications` subcommand, populated with `node`, `model`, `timeout`, `min_antecedents`, `parallel`, `output`, and `db`.
- The backend is SQLite — `_require_sqlite` exits the process otherwise.
- The network has at least one SL justification with `>= args.min_antecedents` premises (otherwise the function early-returns with an informational message).

**Postconditions**
- **No database mutation.** This command is analysis-only; the only "action" is printed text.
- Cost tracker (`from .llm`) is reset at entry and drained at exit; any LLM spend is reported to `stderr`.
- If `args.output` is set, the file is created or truncated with a Markdown report covering **all** reviews, not just misclassifications.

**Invariants**
- `reviews = result["results"]` is the single source of iteration.
- `r.get("classification", "ALL")` defaults to `"ALL"` everywhere, so absent classification implies "nothing to report" on stdout but is still written to the file.

## Parameters (`args`)

| Field | Type | Default | Notes |
|---|---|---|---|
| `node` | `str \| None` | `None` | If truthy, passed as `[args.node]` to `belief_ids`; an empty string is treated as `None`. |
| `model` | `str \| None` | `"claude"` | `getattr(..., None) or "claude"` — empty string also falls back. |
| `timeout` | `int` | `600` | Forwarded to LLM invocation. |
| `min_antecedents` | `int` | `2` | Lower bound on antecedent count for a justification to be reviewed. |
| `parallel` | `int` | `0` | LLM concurrency (0 = sequential; API-driven). |
| `output` | `str \| None` | `None` | If set, opens in `"w"` mode — **overwrites without checking existence**. |
| `db` | `str` | `api.DEFAULT_DB` | SQLite path; unused when PG is configured (which is rejected). |

## Return Value

Returns `None`. All output is via `print()` side effects:
- **stdout**: per-justification findings (`[ANY]`/`[MIXED]` blocks) + summary line + "Wrote findings…" when `--output` given.
- **stderr**: cost summary (`format_cost_summary()`), only if non-empty.

Callers (the `main()` dispatcher) do not use the return value; there is no error signalling other than `sys.exit(1)` from `_require_sqlite` and uncaught exceptions from the API/file writes.

## Algorithm

1. `_require_sqlite(args, "review-justifications")` — exits `1` if `--pg` or `REASONS_PG_CONNINFO` is set.
2. Lazy-import `reset_cost_tracker` and `format_cost_summary` from `.llm` (designed to keep the LLM import cost/cycle out of CLI startup for non-LLM commands).
3. `reset_cost_tracker()` — zero the module-level accumulator.
4. Resolve `model = args.model or "claude"`.
5. Call `api.review_justifications(...)` with the filter and options; get back a dict with `results`, `reviewed`, `keep_all`, `convert_any`, `convert_mixed`.
6. `reviews = result["results"]`. If empty, print `"No multi-antecedent SL justifications to review."` and **return early** — note the cost summary is *not* printed on this path.
7. Loop over `reviews`:
   - `cls = r.get("classification", "ALL")`.
   - Only if `cls in ("ANY", "MIXED")` is anything printed — an `ALL` review produces zero terminal output except the summary that follows.
   - **ANY**: for each `independent_antecedents`, build a copy-paste-ready command `reasons add-justification <id> --sl <comma-list> --any`.
   - **MIXED**: print required-together and independent lists separately, if present.
8. Print the summary: `Reviewed N justifications` + counts of `keep_all`, `convert_any`, `convert_mixed`.
9. If `args.output`, write a `# Justification Review` Markdown file. **Every** review is written (including `ALL`), with `### id`, `- Classification:`, `- Required:`, `- Independent:`, and `- Comment:` lines as available. The file is unconditionally truncated.
10. Call `format_cost_summary()` and print to `stderr` if non-empty (so it never pollutes stdout when piping findings).

## Side Effects

- **Global state**: `llm.reset_cost_tracker()` mutates a module-level counter in `reasons.llm`.
- **Network/LLM I/O**: `api.review_justifications` invokes an external model (this is the cost the tracker monitors).
- **Filesystem**: writes/truncates `args.output` when supplied.
- **No database changes**.

## Error Handling

- `_require_sqlite` prints an error and `sys.exit(1)` on PG. This is the only explicitly handled failure.
- **Uncaught**, unlike most other `cmd_*` helpers in this file: `api.review_justifications` is not wrapped in `try/except`. LLM failures, `TimeoutExpired`, or `KeyError` from a missing `results` key will propagate as tracebacks. (Contrast `cmd_review_beliefs`, which also omits a try/except — the sibling "review" commands trust the API to be well-behaved.)
- **File write**: `open(..., "w")` may raise `FileNotFoundError` / `PermissionError` / `OSError`; those also propagate.
- **Key assumptions not enforced by types**:
  - `r['id']` is accessed directly (`r['id']`), not `.get('id')` — a review dict missing `id` raises `KeyError`.
  - `independent_antecedents` / `required_antecedents`, when present, are `list[str]` (`.join` will fail otherwise).
  - `classification` is assumed to be one of `ALL`/`ANY`/`MIXED`. Any other value is silently dropped from the stdout loop and from the `keep_all`/`convert_any`/`convert_mixed` counters, but still appears verbatim in the Markdown file — a useful "escape hatch" for debugging LLM drift.
  - `result["reviewed"]` may exceed `len(reviews)` if the API pre-counts before applying a filter; the terminal summary reflects the API's number, not the iteration count.

## Usage Patterns

Dispatched from `main()` via `commands["review-justifications"](args)`. Typical invocations:

```bash
# Audit the whole network
reasons review-justifications

# Single belief, more aggressive
reasons review-justifications --node belief-foo --min-antecedents 3

# Save the full report
reasons review-justifications -o reviews/justifications.md --parallel 4
```

Caller obligations: read the printed `Fix:` lines and decide whether to actually run them; the command itself performs **no** repair. When `--output` is used, treat the file as authoritative for `ALL` classifications, since those are omitted from stdout.

## Dependencies

- `reasons.cli._require_sqlite` (local helper)
- `reasons.llm.reset_cost_tracker`, `reasons.llm.format_cost_summary` (lazy import)
- `reasons.api.review_justifications` — the actual review engine
- `sys.stderr`
- Python builtins `open`, `print`

The `tests/test_cli.py` suite (as referenced) exercises this handler — likely with a monkeypatched `api.review_justifications` returning a canned result, so the assertions focus on the formatted output and the `--output` file contents rather than real LLM calls.

## Topics to Explore

- [function] `reasons/api.py:review_justifications` — See how the review prompt is built, what `min_antecedents`/`parallel` actually do, and how the `results[*]` dict is shaped (fields like `required_antecedents`, `independent_antecedents`, `comment`).
- [file] `reasons/llm.py` — Understand the cost tracker lifecycle and how `format_cost_summary` renders its string (its emptiness condition gates the stderr line here).
- [function] `reasons/cli.py:cmd_review_beliefs` — The closest sibling; compare its JSON report generation and `--auto-retract`/`--auto-defeat` phases (which this command intentionally lacks).
- [general] `sl-all-vs-any-semantics` — The underlying TMS modeling distinction: why `--any` produces multiple single-antecedent SL justifications rather than a disjunctive SL rule, and how MIXED cases must be manually split.
- [file] `tests/test_cli.py` — See which properties of `cmd_review_justifications` are guarded (e.g. output formatting, early-return path, PG rejection) and which are left unchecked.

## Beliefs

- `review-justifications-rejects-postgres` — The handler calls `_require_sqlite`, which prints an error and `sys.exit(1)` whenever `--pg` or `REASONS_PG_CONNINFO` is set.
- `review-justifications-is-read-only` — The command never mutates the database or graph state; it only prints fix suggestions and optionally writes a report file.
- `any-classification-produces-fix-command` — For each `ANY` review, the handler emits a runnable `reasons add-justification <id> --sl <comma-list> --any` suggestion.
- `markdown-output-lists-all-classifications` — The `--output` file includes every reviewed justification (including `ALL`), while stdout only prints `ANY` and `MIXED` entries.
- `review-justifications-has-no-try-except` — Unlike most `cmd_*` handlers in this file, `api.review_justifications` and the file-write are not wrapped, so API/file errors propagate as tracebacks.
