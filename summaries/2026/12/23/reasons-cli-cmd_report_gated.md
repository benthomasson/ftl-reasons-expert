---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Function: cmd_report_gated in reasons/cli.py

# `cmd_report_gated`

## 1. Purpose

`cmd_report_gated` is the CLI handler for the `report-gated` subcommand. In this reason-maintenance system (a Doyle-style TMS), a derived belief can carry an "unless" outlist: the belief is OUT whenever any outlist member is IN. Such a belief is **gated**, and the IN outlist node is its **blocker**. The system exploits this structure as a built-in issue tracker: a blocker is a currently-believed problem, and the gated belief is the claim it blocks.

`report-gated` renders that structure as a human-readable "problems / open issues" report — either a structured dump (default) or an LLM-synthesized narrative when `-m/--model` is given. True to the module docstring ("thin wrappers around reasons.api"), this function contains no business logic; it marshals arguments, calls `api.report_gated`, and formats the result dict for the terminal.

Its sibling `cmd_list_gated` shows the raw blocker→gated pairs; this command produces the polished report form.

## 2. Contract

**Preconditions**
- `args` is an `argparse.Namespace` produced by the `report-gated` subparser (plus global flags): `model` (str|None, default None), `timeout` (int, default 300), `output` (str|None), `visible_to` (str|None), `db` (str), and optionally `pg`/`domain_id`.
- The belief database exists and is initialized.
- If `--pg`/`REASONS_PG_CONNINFO` is set, a domain id must also be available (`_backend_kwargs` exits 1 otherwise).
- If `--model` is given, the corresponding LLM backend must be reachable within `timeout` seconds.

**Postconditions**
- The report text is either printed to stdout or written verbatim to the `--output` file.
- A counts footer (blockers, gated beliefs, retracted premises) is printed to stderr.
- The belief network is **not modified** — the command is read-only with respect to the database.

**Invariants**
- stdout carries only report content (or the one-line "Report written to …" confirmation); all diagnostics go to stderr, so `reasons report-gated | …` is safe.
- The global LLM cost tracker is zeroed at start and reflects only this command's usage when a model is supplied.

## 3. Parameters

The function takes a single `args` namespace (never called with explicit kwargs):

| Attribute | Type | Meaning / edge cases |
|---|---|---|
| `model` | str\|None | LLM for narrative synthesis. `None` (or `""`) means "structured report, no LLM". `getattr(args, "model", None) or ""` normalizes both. Names like `claude`, `ollama:<model>`, `api:<model>` are resolved downstream. |
| `timeout` | int | LLM timeout in seconds (default 300). Read directly as `args.timeout` — an AttributeError if missing; passed to the API *even when no model is set* (harmlessly ignored). |
| `output` | str\|None | File path for the report; falsy → stdout. Note `-o -` does **not** mean stdout here (unlike `cmd_export`); it creates a literal file named `-`. |
| `visible_to` | str\|None | Comma-separated access tags, parsed by `_parse_visible_to` into a list of stripped non-empty tags or `None` (no access filter). |
| `db` / `pg` / `domain_id` | str | Resolved by `_backend_kwargs` into either `{"db_path": args.db}` or `{"pg_conninfo": ..., "domain_id": ...}`. |

## 4. Return Value

The function returns `None` implicitly (it is invoked as `commands[args.command](args)` in `main()`, which discards the result). All "output" is side effects: stdout/stderr writes and an optional file write. On success the process exits 0. Callers must not expect a result dict — the `result` from `api.report_gated` is consumed entirely within the function.

## 5. Algorithm

1. **Normalize model**: `model = getattr(args, "model", None) or ""` — defensive read that collapses `None`/`""` into "no LLM".
2. **Reset cost tracking**: if a model is set, lazily import and call `reset_cost_tracker()` from `reasons.llm` so the end-of-run summary reflects only this command's LLM spend.
3. **Delegate to API**: call `api.report_gated(visible_to=…, model=model, timeout=args.timeout, **_backend_kwargs(args))`. The API queries gated beliefs/blockers and, when `model` is non-empty, invokes the LLM to synthesize a narrative. It returns a dict with at least: `report` (str), `blocker_count`, `gated_count`, `retracted_count`.
4. **Emit report**: if `args.output` is truthy, `open(output_path, "w")` and `f.write(report)` (no trailing newline added), then print the confirmation to stdout. Otherwise `print(report)` (trailing newline added by `print`).
5. **Emit counts footer** to stderr: `"  N blocker(s), M gated belief(s), K retracted premise(s)"` — always, whether or not a file was written.
6. **Emit cost summary**: if a model was used, import `format_cost_summary()`; if it returns a truthy string, print it to stderr. (Empty/None means nothing was tracked or the tracker is empty.)

## 6. Side Effects

- **stdout/stderr writes** (the split is deliberate — see invariant above).
- **Filesystem write** to `args.output` when given — truncating, with platform-default encoding (no `encoding=` argument; non-ASCII report content could misbehave under a non-UTF-8 locale on Windows).
- **Database read** (SQLite file or PostgreSQL).
- **External LLM call** when `model` is set — the only expensive, non-deterministic, network/subprocess-touching side effect, bounded by `timeout`.
- **Global state mutation**: `reset_cost_tracker()` zeroes module-level state in `reasons.llm`.
- No writes to the belief network.

## 7. Error Handling

Notably, **this handler has no try/except at all** — unlike most siblings (`cmd_show`, `cmd_report`-adjacent handlers) that catch `KeyError`/`ValueError`/`PermissionError` and `sys.exit(1)` with a clean message. Consequences:

- An access-tag violation (`PermissionError` from `api.report_gated` under `--visible-to`) surfaces as a raw traceback here, where `cmd_show` would print `"Access denied: …"` and exit 1.
- `OSError` from `open(output_path, "w")` (missing directory, permissions) propagates uncaught.
- Any API exception propagates to `main()`'s `commands[args.command](args)` call and crashes with a traceback.
- The one graceful exit path lives in `_backend_kwargs`: `--pg` without a domain id prints an error to stderr and `sys.exit(1)`s before the API call.
- A `KeyError` would occur if `api.report_gated` ever omitted a result key — the CLI blindly trusts the contract.

## 8. Usage Patterns

Invoked exclusively via the dispatch table in `main()`: `"report-gated": cmd_report_gated`. Typical invocations:

```bash
reasons report-gated                        # structured report to stdout
reasons report-gated -m claude              # LLM narrative + cost summary
reasons report-gated -o problems.md         # report to file, confirmation on stdout
reasons report-gated --visible-to internal -m ollama:llama3
```

Caller obligations: none beyond providing the parsed namespace; the function owns all output. Because it returns `None` and communicates only via streams/exit codes, it is not composable as a library function — programmatic consumers should call `api.report_gated` directly. `cmd_report` is a near line-for-line duplicate of this function (differing only in the API call, the counts line, and the `sources_db` arg) — a candidate for extraction into a shared `_emit_report(result, args)` helper.

## 9. Dependencies

- **`reasons.api`** (module-level import) — `report_gated`, the single source of report logic.
- **`reasons.llm`** (lazy, in-function import) — `reset_cost_tracker`, `format_cost_summary`. Lazy import keeps LLM machinery (and its dependencies) unloaded when no model is passed, and keeps `cli.py`'s import cost low.
- **`reasons.cli` helpers** — `_parse_visible_to` (tag filtering), `_backend_kwargs` (SQLite/PG backend selection, env-var fallbacks `REASONS_PG_CONNINFO` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID`, can exit the process).
- **stdlib** — `sys.stderr`, `open`/`print`.

## Assumptions not enforced by the type system

- `args` is duck-typed; `getattr` defaults cover `model`/`output`/`visible_to`, but `args.timeout` and `args.db` are accessed bare — a namespace missing them raises `AttributeError`.
- The API result dict always contains all four keys and `report` is a `str`.
- `model=""` is understood downstream as "no LLM" (empty-string sentinel, not a typed optional).
- `format_cost_summary()` returns `str|None`; truthiness is the only check.
- The cost tracker is process-global — in-process reuse (e.g., tests calling handlers repeatedly) without `-m` will show costs accumulated by *previous* commands.
- `open(output_path, "w")` uses the locale's default encoding and `-o -` is a filename, not a stdout sentinel (inconsistent with `cmd_export`/`cmd_export_markdown`).

---

## Topics to Explore

- [function] `reasons/api.py:report_gated` — Where the report is actually built: how gated beliefs and blockers are queried, how `retracted_count` is computed, and how the optional LLM narrative path differs from the structured one.
- [function] `reasons/cli.py:cmd_report` — The near-duplicate sibling for single-belief reports; comparing the two shows exactly which lines vary and how much could be extracted into a shared helper.
- [file] `reasons/llm.py` — The module-global cost tracker and `invoke_model` machinery; its reset/format semantics determine whether cost summaries are accurate when handlers are called in-process.
- [general] `tms-outlist-semantics` — Gating is defined by "unless" outlists: a belief is gated exactly when an outlist member is IN. Understanding Doyle-style truth maintenance (SL/CP justifications, IN/OUT labels) explains why gated beliefs map to open issues.
- [file] `tests/test_cli.py` — How these handlers are tested: stdout/stderr assertions, LLM mocking strategy, and whether the missing try/except in this handler is a deliberate trust of the API contract.

## Beliefs

- `report-gated-is-read-only` — `cmd_report_gated` never writes to the belief database; its only outputs are stdout/stderr text and an optional `--output` file.
- `report-gated-splits-streams` — The report goes to stdout (or the `--output` file) while the blocker/gated/retracted counts and any cost summary always go to stderr.
- `report-gated-requires-model-for-cost-tracking` — `reset_cost_tracker()` and `format_cost_summary()` are invoked only when `--model` is non-empty; without a model no LLM is called and no cost line is printed.
- `report-gated-swallows-nothing` — Unlike most `cmd_*` handlers, `cmd_report_gated` catches no exceptions; API, permission, and OS errors surface as raw tracebacks, with the sole graceful exit living in `_backend_kwargs` (`--pg` without a domain id).
- `report-gated-supports-both-backends` — The command passes `_backend_kwargs(args)` straight through and lacks a `_require_sqlite` guard, so it works against both SQLite and PostgreSQL backends.
