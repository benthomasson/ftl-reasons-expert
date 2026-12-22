---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Line 1684 in reasons/cli.py

# `_derive_one_round` — `reasons/cli.py:1680`

Line 1684 falls inside this function's docstring ("Used by cmd_derive for both single-round and --exhaust mode"), which is the key design fact about it: it is the single-round workhorse extracted from `cmd_derive` so the same logic serves one-shot derivation and the iterative `--exhaust` loop.

## 1. Purpose

Runs **one round of LLM-driven belief derivation**: it snapshots the current belief network, builds a prompt from it, sends that prompt to an LLM (default: the `claude` CLI), parses the model's response into proposed derived beliefs, validates them against the existing graph, and then either:

- **applies** them directly to the database (`--auto` or `--exhaust` mode), or
- **writes** them to a proposals file (`proposed-derivations.md` by default) for human review via `reasons accept`.

It exists as a separate function because `cmd_derive` needs the identical pipeline in two control-flow shapes: a single invocation, and a loop that repeats until saturation. The return value is the loop's control signal.

## 2. Contract

**Preconditions** (none enforced by the type system — all are implicit):

- `args` is an argparse `Namespace` from the `derive` subparser carrying ~20 attributes: `db`, `domain`, `topic`, `budget`, `sample`, `seed`, `min_depth`, `max_depth`, `premises`, `has_dependents`, `cluster`, `intra_cluster`, `embedding_model`, `n_clusters`, `dry_run`, `model`, `timeout`, `auto`, `exhaust`, `output`. Missing attributes → `AttributeError`.
- `cmd_derive` has already called `_require_sqlite(args, "derive")` and validated flag mutual-exclusivity (`--cluster` vs `--intra-cluster` vs `--sample`). This function does **not** re-validate.
- The SQLite DB at `args.db` exists and is a valid reasons database.
- `report_state`, if provided, matches the dict `cmd_derive` constructs: keys `report_path`, `ts`, `model`, `timeout`, `exhaust`, `filters`, `rounds` (list). A malformed dict → `KeyError`.

**Postconditions:**

- On return ≥ 0, the network has either been mutated (`apply_proposals` in auto/exhaust mode) or a proposals file written (review mode) — except for `dry_run` and saturation paths.
- If `report_state` is provided, a round entry has been appended to `report_state["rounds"]` **and** a JSON report with `"status": "partial"` written to disk — *except* on the `dry_run` path and the `-1` error paths, which skip report appends entirely.

**Invariants:**

- The network is re-exported **fresh at the top of every call**, so beliefs applied by round *N* are visible as antecedent candidates in round *N+1*.
- The function never raises from network loading or model invocation (both wrapped); it **can** raise from `build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file`, and report file I/O.

## 3. Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `args` | argparse Namespace | Full derive CLI options. `args.output` is only read in review mode; `args.model` defaults to `"claude"` internally if falsy. |
| `round_num` | `int \| None` | `None` → single-round mode (no `[round N]` stderr prefix, `build_prompt` gets `0`, report entry gets `"round": 1`). Integers ≥ 1 in exhaust mode. Passing `0` is a subtle trap: prefix becomes `"[round 0] "`, `build_prompt` gets `0`, report gets `"round": 1` (via `round_num or 1`). |
| `report_state` | `dict \| None` | Mutable accumulator shared across rounds. This function appends and triggers partial-report writes; `cmd_derive` owns construction and the final `"complete"` write. |
| `cluster_cache` | `ClusterCache \| None` | Pre-loaded sentence-transformers model, built once in `cmd_derive` when clustering flags are set — hoisted out of the loop so the embedding model isn't reloaded per round. Passed through to `build_prompt`. |
| `prompt_template` | `str \| None` | Contents of `--prompt-file`, read once by `cmd_derive`. Overrides the built-in `DERIVE_PROMPT` inside `build_prompt`. |

## 4. Return Value

The return value is a **tricode control signal**, not just a count:

| Value | Meaning | Caller behavior (`cmd_derive`) |
|---|---|---|
| `-1` | Error: DB load failure, empty network, model CLI missing (`FileNotFoundError`), timeout, or any model-invocation exception. | `sys.exit(1)` (exhaust prints "stopped: error in round N" first). |
| `0` | Dry run completed; **or** model returned no proposals ("saturated"); **or** all proposals were invalid; **or** (auto mode) all applications failed. | Exhaust loop prints "saturated" and breaks. |
| `> 0`, auto/exhaust | Number of proposals **successfully applied** to the DB. Failures don't count. | `total_added += added`; loop continues. |
| `> 0`, review mode | Number of **valid proposals written to the file** — nothing was added to the DB. `round_result["added"]` is still `0`; the count lives under `"proposed"`. | Value otherwise unused. |

**Subtle conflation:** in auto mode, "all applications failed" and "model found nothing new" both return 0, so the exhaust loop reports "saturated" in either case.

## 5. Algorithm

1. **Lazy imports**: `subprocess` (needed only for the `TimeoutExpired` exception type) and the five pipeline functions from `.derive`. Keeps CLI cold-start fast.
2. **Prefix**: `"[round N] "` for stderr messages, empty in single mode.
3. **Load network**: `api.export_network(db_path=args.db)`; any exception → stderr message + `return -1`. Empty `nodes` → `return -1`.
4. **Build prompt**: `build_prompt(nodes, ...)` with every filter (domain, topic, budget/sample/seed, min/max depth — note the rename `max_depth` → `max_depth_filter` — premises-only, has-dependents, cluster/intra-cluster with cache, embedding model, n_clusters, custom template, `round_num` for cluster rotation). Returns `(prompt, stats)`.
5. **Log stats to stderr**: totals, then an `elif` chain where cluster info takes precedence over sample info, which takes precedence over a non-default budget.
6. **Dry-run exit**: print the first 3000 chars of the prompt (plus a truncation note), `return 0`. **Exits before model call, DB writes, and report appends.**
7. **Invoke model**: `invoke_model(prompt, model=args.model or "claude", timeout=args.timeout)`. Three catch clauses → all return `-1`.
8. **Parse**: `parse_proposals(response)`. Empty → saturation message, append a zeroed round entry to the report (if enabled), `return 0`.
9. **Validate**: `validate_proposals(proposals, nodes)` → `(valid, skipped)`. Each skip reason goes to stderr. Build the `round_result` dict (`"round": round_num or 1`).
10. **No valid proposals** → append + write partial report → `return 0`.
11. **Branch on mode**:
    - `args.auto or args.exhaust`: `apply_proposals(valid, db_path=args.db)` → iterable of `(proposal, result)`. A `dict` result (with `truth_value`) = success, printed to **stdout**; anything else = failure, printed as `FAIL` to **stderr**. `added` counts successes. Return `added`.
    - Otherwise: `write_proposals_file(valid, Path(args.output))`, set `round_result["proposed"]`, return `len(valid)`.
12. Both branches append `round_result` to `report_state["rounds"]` and call `_write_derive_report(report_state, "partial")` — crash-resilient: a mid-exhaust crash leaves a `"partial"` report on disk.

## 6. Side Effects

- **DB reads**: `export_network` each call.
- **DB writes**: `apply_proposals` adds nodes with justifications, which triggers the TMS truth-maintenance cascade (auto/exhaust only).
- **Filesystem writes**: proposals file in review mode; the JSON report (`reviews/derive-<timestamp>.json`) after every terminal branch when reporting is on.
- **External process**: `invoke_model` shells out to a model CLI (prefixes `ollama:`, `api:`, `vertex:` per parser help) — a potentially long network call bounded by `args.timeout` (default 600s).
- **stdout vs stderr discipline**: added-node lines and dry-run prompt go to stdout; all progress, skips, and errors go to stderr.

## 7. Error Handling

- `export_network` is wrapped in a bare `except Exception` → `-1`. This swallows *everything* — DB corruption, missing file, even bugs in the api layer — into a one-line stderr message.
- `invoke_model` has three clauses: `FileNotFoundError` (missing CLI binary), `subprocess.TimeoutExpired`, and catch-all `Exception`. The catch-all means programming errors in `.llm` (e.g., a `NameError`) surface as `"Error: name 'x' is not defined"` and `-1` rather than a traceback.
- Per-proposal failures from `apply_proposals` are non-fatal: printed as `FAIL`, excluded from the count, never abort the round.
- **Not handled**: exceptions from `build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals` itself, `write_proposals_file`, and `_write_derive_report`'s file I/O propagate to `main()` and crash with a traceback. The "returns -1 on error" contract covers only steps 3 and 7.

## 8. Usage Patterns

Exactly one caller: `cmd_derive`.

- **Single round**: `_derive_one_round(args, report_state=..., cluster_cache=..., prompt_template=...)` — `round_num` omitted; `added < 0` → exit 1; the positive return is ignored.
- **Exhaust**: a `for round_num in range(1, max_rounds + 1)` loop with `added < 0` → exit, `added == 0` → break (saturated), otherwise accumulate; the loop's `else` clause reports "hit max rounds". Note `--exhaust` forces auto-apply via the `args.auto or args.exhaust` branch — the parser help confirms "--exhaust ... (implies --auto)".
- **Caller obligations**: construct `report_state`, load `ClusterCache` once, read `--prompt-file` once, run `_require_sqlite`, and validate flag exclusivity *before* calling. Combining `--dry-run` with `--exhaust` "works" but misleads: round 1 returns 0 and the loop reports "saturated after 1 rounds."

## 9. Dependencies

- `reasons.api` (module-level): `export_network`.
- `reasons.derive` (lazy): `build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file`.
- `reasons.llm` (lazy): `invoke_model`.
- `subprocess` (lazy, exception type only), `pathlib.Path`, `sys` (module-level).
- Sibling `_write_derive_report` in this file.
- Structural coupling: assumes `build_prompt` always returns `stats` containing `total_in`, `total_derived`, `max_depth`, `agents` (direct indexing — `KeyError` if absent), and that `apply_proposals` returns `(proposal, dict|other)` pairs where dict means success. None of this is type-checked.

---

## Topics to Explore

- [function] `reasons/cli.py:cmd_derive` — The orchestrator: exhaust-loop control flow, `report_state` construction, and the `for/else` that distinguishes saturation from hitting max rounds.
- [function] `reasons/derive.py:build_prompt` — How the network becomes a prompt: budget truncation vs. sampling, depth/topic filters, cluster rotation via `round_num`, and custom template substitution.
- [function] `reasons/derive.py:apply_proposals` — What a proposal must look like to be applied, what a failure result contains, and how the TMS cascade fires when derived beliefs land.
- [file] `reasons/llm.py` — How `invoke_model` dispatches model prefixes (`ollama:`, `api:`, `vertex:`) to subprocesses, and why `FileNotFoundError` signals a missing CLI binary.
- [function] `reasons/cli.py:cmd_accept` — The review-mode counterpart that re-parses and re-validates the proposals file this function writes, against a possibly-changed network.

## Beliefs

- `derive-one-round-converts-load-and-model-errors-to-minus-one` — Exceptions from `export_network` or `invoke_model` are caught, logged to stderr, and converted to a `-1` return; they never propagate to the caller.
- `exhaust-implies-auto-apply` — The branch `if args.auto or args.exhaust` makes `--exhaust` apply proposals directly to the database without requiring `--auto`.
- `derive-one-round-reloads-network-fresh-each-round` — Every call re-exports the network from the DB, so beliefs applied in earlier exhaust rounds are visible as antecedents in later rounds.
- `derive-one-round-dry-run-skips-report-append` — When `args.dry_run` is set, the function returns 0 before appending to `report_state["rounds"]`, so dry runs leave no round entries in the JSON report.
- `derive-one-round-review-mode-returns-proposed-not-added` — In non-auto mode the return value is the count of proposals written to the output file, while `round_result["added"]` remains 0 and the count is recorded under `"proposed"`.
