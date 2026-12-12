---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Line 2650 in reasons/cli.py

# `line 2650` — `reset_cost_tracker()` inside `cmd_build_wiki`

The statement on line 2650 is a bare call to `reset_cost_tracker()`, imported one line earlier from `.llm`:

```python
2648      if model:
2649          from .llm import reset_cost_tracker
2650          reset_cost_tracker()
```

It sits near the top of `cmd_build_wiki(args)`, which is the CLI handler for `reasons build-wiki`. Because the call is only meaningful in the context of that handler, the explanation below covers both the statement and the surrounding function.

---

## 1. Purpose

`cmd_build_wiki` renders the belief network as a hierarchy of interlinked markdown pages, optionally using an LLM (`--model`) to write the prose of each page.

`reset_cost_tracker()` zeroes out the process-wide LLM cost/token accumulator in `reasons.llm`. It exists so that the *cost reported at the end of this command* reflects **only this command's** LLM calls — not any earlier calls made by the process (e.g. tests, or `derive` in the same interpreter). It is the "start-of-billing-period" marker for the command.

The lazy import on line 2649 is deliberate: `.llm` pulls in subprocess/LLM client code, and nothing in the wiki build path needs it when no model is configured, so it is imported only inside the `if model:` branch.

---

## 2. Contract

For the line itself:
- **Precondition**: the module-level cost tracker exists (guaranteed by `.llm` import succeeding). No arguments; safe to call any number of times.
- **Postcondition**: the accumulator is reset to zero, and the "start time" / baseline for the ultimate `format_cost_summary()` is this call.

For `cmd_build_wiki`:
- **Precondition**: `args` is a parsed `argparse.Namespace` for the `build-wiki` subcommand, produced by `main()`. `_require_sqlite` has already verified the backend is SQLite (i.e. `args.pg` and `REASONS_PG_CONNINFO` are both unset); otherwise the handler would have exited.
- **Precondition**: `args.output` is a writable directory path (or creatable). `args.model` may be a non-empty string (LLM mode) or falsy (structured-dump mode).
- **Postcondition**: files are written under `args.output`, and a summary is printed on stdout (with the cost summary, if any, on stderr).
- **Invariant**: the sequence is always `reset → work → summary`. Callers of `format_cost_summary()` in every LLM-using command in this file follow the same reset/summarize rhythm.

---

## 3. Parameters

The line itself takes none. The parameters it inherits from `cmd_build_wiki(args)` are:

| Field | Meaning | Notes / edge cases |
|---|---|---|
| `args.model` | LLM model id, e.g. `claude`, `gemini`. | Normalized with `getattr(args, "model", None) or ""` — `None` becomes `""`, treating "no model" uniformly. |
| `args.output` | Output directory (`-o/--output`, default `"wiki"`). | Passed straight to `api.build_wiki`; manifest bookkeeping lives in `DIR/.build-wiki-manifest`. |
| `args.status` | `IN` / `OUT` / `None` to filter which nodes get pages. | Coerced to `None` if falsy. |
| `args.max_topics` | Cap on word-frequency topic groups. | |
| `args.cluster`, `args.n_clusters`, `args.seed`, `args.embedding_model` | Semantic-grouping controls. | All forwarded verbatim; may be `None`. |
| `args.timeout` | LLM per-request timeout (seconds). | |
| `args.parallel` | Concurrency for LLM workers. | Read via `getattr(..., 0) or 0` because some `build-wiki` invocations (or re-used namespaces) may not expose it. |
| `args.db` | SQLite DB path. | Comes from the top-level `--db`. |
| `args.visible_to` | Comma-separated access tags. | Parsed by `_parse_visible_to`. |

`reset_cost_tracker()` itself accepts no arguments and returns `None`.

---

## 4. Return Value

`reset_cost_tracker()` returns `None` and its only observable effect is internal state mutation.

`cmd_build_wiki` returns `None` (it is a handler invoked as `commands[args.command](args)` at the bottom of `main`). It prints to stdout, optionally writes files, and exits non-zero only by way of `_require_sqlite` (i.e. before line 2650 is ever reached) or by raising from `api.build_wiki`.

The caller (`main`) does not inspect the return value; it relies purely on side effects and on exceptions ending the process.

---

## 5. Algorithm

1. `_require_sqlite(args, "build-wiki")` — abort with `sys.exit(1)` if `--pg`/`REASONS_PG_CONNINFO` is in effect. No PG backend for the wiki exporter.
2. `model = getattr(args, "model", None) or ""` — normalize.
3. If `model` is truthy:
   - import `reset_cost_tracker` from `.llm` (lazy).
   - **`reset_cost_tracker()`** — zero the LLM accounting.
4. Call `api.build_wiki(...)` with the full argument set (status, clustering, visibility, model, timeout, parallel, db path). This is where all page generation, manifest diffing, and (if `model`) LLM calls happen.
5. Print `Wiki written to <output_dir>/` and `N beliefs across M pages` on stdout.
6. Print optional cleanup messages: `removed`, `kept`, `left`, `overwritten`. These are the manifest reconciliation outcomes — the same fields the `build-wiki --help` text describes ("never removes a file it did not create", etc.).
7. If `model` is truthy:
   - import `format_cost_summary`.
   - call it; if it returns a non-empty string, print it with two leading spaces **to stderr**.

The `reset`/`summary` pair is asymmetric on purpose: `reset_cost_tracker` is unconditional *within the `if model` block*, whereas `format_cost_summary` returns `""` when nothing was tracked, so printing is guarded by `if cost:`.

---

## 6. Side Effects

`reset_cost_tracker()`:
- Mutates module-level state in `reasons.llm` (accumulated input/output tokens or dollar cost, plus a baseline timestamp/call count).

`cmd_build_wiki`:
- Reads/writes files under `args.output` including `DIR/.build-wiki-manifest`.
- Reads the SQLite DB via `api.build_wiki`.
- If `model` is set: spawns LLM requests (possibly in parallel workers).
- Writes to **stdout**: summary lines and cleanup messages. Writes to **stderr**: the cost summary line (so shell pipelines that grep the wiki summary do not get polluted).
- Possibly exits the process via `SystemExit` from `_require_sqlite` on the PG path.

---

## 7. Error Handling

- `_require_sqlite` calls `sys.exit(1)` — this is the only deliberate abort in the handler.
- `api.build_wiki` can raise: a missing/unwritable `output_dir`, malformed nodes, LLM-timeout/subprocess errors, embedding-model import failures (for `--cluster`). None of these are caught here; the exception propagates and produces a normal Python traceback. Contrast with the surrounding handlers (`cmd_add`, `cmd_supersede`, etc.) which catch `KeyError`/`ValueError` and print a friendly message. `build-wiki` relies on `api` to raise a clear error.
- `reset_cost_tracker()` and `format_cost_summary()` are not expected to raise.

Notably, if `model` is empty (`""`), the `if model:` block is skipped and no cost line is ever printed. If `model` is set but `api.build_wiki` never actually used the LLM (e.g. no beliefs produced pages), `format_cost_summary()` returns `""` and nothing is printed — no false "0 tokens" noise.

---

## 8. Usage Patterns

Invoked once per process, as `reasons build-wiki -o out/ -m claude`. Typical patterns:

- **No model**: `if model:` is false, so `reset_cost_tracker`/`format_cost_summary` never run. The command produces a static markdown dump.
- **With model**: cost is tracked for exactly this build. The stderr cost line lets a CI wrapper keep the markdown diff clean while still capturing spend.
- **Concurrent workers**: when `--parallel N` is set with a model, the tracker must aggregate across threads; the reset guarantees no prior-thread counts leak into this run's summary.

Caller obligation: if you invoke multiple LLM-using `cmd_*` handlers in one interpreter (as tests do), you must accept that each one resets the tracker — the counter is not cumulative across commands. That is by design: the tracker is scoped to one command invocation.

---

## 9. Dependencies

- Internal: `reasons.api` (`build_wiki`), `reasons.cli._require_sqlite`, `_parse_visible_to`, `reasons.llm.reset_cost_tracker` / `format_cost_summary`.
- Standard library: `sys` (for the stderr write of the cost summary via `print(..., file=sys.stderr)`).
- External/optional (indirect, through `api.build_wiki`): SQLite, LLM CLI subprocesses (e.g. `claude`, `ollama`, `gemini`), sentence-transformers for `--cluster`.

The `reset_cost_tracker` import is lazy specifically to avoid importing the LLM/subprocess layer when no model is requested.

---

## Assumptions the types do not enforce

- `getattr(args, "model", None) or ""` assumes `args.model` is either `None` or a `str`. Passing a non-string truthy value (e.g. a list) would propagate into `api.build_wiki(model=...)` and likely blow up further down.
- `_require_sqlite` is responsible for ensuring the DB backend, but the `args` namespace is expected to still contain `args.db` — no assertion checks it exists before line 2651.
- `args.output` is assumed to be a directory path, not a file — the manifest bookkeeping and "kept/removed" logic depends on this, but the CLI parser only gives it the default `"wiki"`, so nothing prevents `-o somefile.txt`.
- `args.parallel` is treated as an `int` (or missing); `getattr(..., 0) or 0` only guards against absence and falsy values, not against a string.
- `api.build_wiki`'s return dict is assumed to always contain `output_dir`, `total_nodes`, and `pages`; the auxiliary keys (`removed`, `kept`, `left`, `overwritten`) are accessed via `.get`, so older API versions are tolerated. A `KeyError` on the first three would crash here unrescued.

---

## Topics to Explore

- [function] `reasons/llm.py:reset_cost_tracker` — Confirms exactly what counter is reset and whether it is thread-safe (needed because `build-wiki --parallel` can call it while workers run).
- [function] `reasons/llm.py:format_cost_summary` — The counterpart to line 2650; understanding its return contract explains why the printer guards with `if cost:`.
- [function] `reasons/api.py:build_wiki` — The real work: manifest reconciliation (`removed`/`kept`/`left`/`overwritten`) and page generation; the CLI is a thin wrapper.
- [file] `reasons/cli.py` — Compare how every other `cmd_*` handler pairs `reset_cost_tracker()` with `format_cost_summary()`; note that some call reset unconditionally and others only under `if model:`.
- [general] `cost-tracking-scope` — How per-command vs process-wide LLM accounting is decided across the codebase, and why the tracker is reset at command entry rather than being injected per call.

---

## Beliefs

- `reset-cost-tracker-runs-only-with-model` — In `cmd_build_wiki`, `reset_cost_tracker()` is invoked only when `args.model` is truthy; without a model the LLM module is never imported.
- `cost-summary-goes-to-stderr` — `cmd_build_wiki` prints the cost summary to `sys.stderr` (via `print(..., file=sys.stderr)`), keeping stdout reserved for the wiki summary.
- `build-wiki-requires-sqlite` — `_require_sqlite(args, "build-wiki")` exits the process before any other work if `--pg` or `REASONS_PG_CONNINFO` is set.
- `build-wiki-output-dict-has-required-keys` — The handler indexes `result['output_dir']`, `result['total_nodes']`, `result['pages']` unguarded; they are hard requirements of `api.build_wiki`'s return value.
- `reset-and-summary-are-paired` — Every code path that calls `reset_cost_tracker()` in this file is paired with a later `format_cost_summary()` call, so relative cost is always scoped to a single command invocation.
