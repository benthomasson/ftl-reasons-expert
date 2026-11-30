---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: _derive_one_round in reasons/cli.py

# `_derive_one_round` — Explanation

## Purpose

`_derive_one_round` encapsulates **one iterative cycle** of the `reasons derive` workflow: load the current belief network, build a prompt asking an LLM for new logical derivations, invoke the LLM, parse/validate the returned proposals, and then either **apply** them (in `--auto` / `--exhaust` mode) or **write them to a proposal file** (in the default review mode).

It exists to be **the shared unit of work** between two callers in `cmd_derive`:
1. A single derive invocation (non-exhaust).
2. Each iteration of the `--exhaust` fixpoint loop, which stops when the returned count of added beliefs hits `0` (saturation) or the max-round limit is hit.

By factoring this out, clustering caches, prompt templates, and cumulative reporting state can be reused or threaded across rounds without being re-plumbed in both call sites.

---

## Contract

**Preconditions (not type-enforced):**
- `args` is an `argparse.Namespace` carrying **all** derive-related CLI attributes: `db`, `domain`, `topic`, `budget`, `sample`, `seed`, `min_depth`, `max_depth`, `premises`, `has_dependents`, `cluster`, `intra_cluster`, `embedding_model`, `n_clusters`, `dry_run`, `model`, `timeout`, `auto`, `exhaust`, `output`. Missing attributes will raise `AttributeError`.
- `args.timeout` is a numeric value in seconds (used by `invoke_model` and in messages).
- `report_state`, if provided, is a `dict` with keys `report_path`, `ts`, `model`, `timeout`, `exhaust`, `filters`, `rounds` (list). `_write_derive_report` and this function append to `rounds`.
- `cluster_cache`, if provided, is a `.cluster.ClusterCache` instance. Passing `None` is fine if clustering is not requested.
- `args.output` (used when not in `--auto`/`--exhaust`) is a string or `Path`-compatible value.

**Postconditions:**
- The database is **unmodified** unless `args.auto or args.exhaust` is true; in that case, only *valid* proposals are inserted via `apply_proposals`.
- If `report_state is not None`, exactly one round record is appended and `_write_derive_report(report_state, "partial")` is called (whether proposals succeeded, failed, or were empty).
- No state is mutated on the round if preconditions fail (empty network → early return `-1`).

**Invariants:**
- The network is reloaded fresh at the top of each round — no in-memory node cache is carried over (only `cluster_cache` embeddings survive across rounds).
- Every successful code path that reaches "parse proposals" appends **exactly one** entry to `report_state["rounds"]` if a report is being tracked.
- `round_result["added"]` is filled in every report entry (0 when not applied). This is required by `_write_derive_report`, which sums `r["added"]`.

---

## Parameters

| Parameter | Type | Meaning | Edge Cases |
|---|---|---|---|
| `args` | `argparse.Namespace` | Full derive CLI options; drives filter/sampling/apply behavior | Assumed to have ~20 attributes; no validation |
| `round_num` | `int \| None` | 1-based round index for `--exhaust`; `None` for single-round | `0` is treated as falsy in some places (`round_num or 0`, `round_num or 1`) — so `0` behaves like `None` for internal reporting but *is* shown in the prefix |
| `report_state` | `dict \| None` | Cumulative report metadata; caller initializes `rounds: []` and a `report_path` | When `None`, nothing is written to disk |
| `cluster_cache` | `ClusterCache \| None` | Pre-instantiated embedding model for clustering; shared across rounds so the model doesn't reload | Only meaningful when `args.cluster`/`args.intra_cluster` is set |
| `prompt_template` | `str \| None` | Custom prompt override loaded from `--prompt-file` | Passed straight to `build_prompt`; `None` means built-in template |

---

## Return Value

| Value | Meaning | Caller obligation |
|---|---|---|
| `-1` | Fatal error (network load, empty network, model invocation failure, timeout) | `cmd_derive` calls `sys.exit(1)` |
| `0` | Dry-run OR no proposals OR all proposals invalid — "saturated" in exhaust loop | Exhaust loop breaks and reports completion |
| `>0` in `--auto`/`--exhaust` | Number of beliefs **actually written to DB** | Exhaust loop adds to `total_added` |
| `>0` in default review mode | Number of **valid proposals written to `args.output`** | Single-round caller only checks `< 0`; value is effectively "did we propose anything" |

> ⚠️ **Quirk:** The docstring says "Returns number of beliefs added", but in review mode it returns `len(valid)` (proposals *written*), not beliefs *added*. This works only because the review caller (`cmd_derive` non-exhaust) treats the return as a success/failure signal, and exhaust implies `--auto` so that branch never executes in the loop.

---

## Algorithm (step-by-step)

1. **Local imports** — `subprocess` (for `TimeoutExpired`) and `.derive` helpers. These are deferred so that instantiating the CLI parser (in `main`) has no dependency on the derive subsystem until `derive` is actually invoked.
2. **Compute stderr prefix** — `"[round N] "` when `round_num is not None`, else empty. This makes exhaust-mode output easy to interleave.
3. **Load network** — `api.export_network(db_path=args.db)`. Any exception → message + `return -1`. If `nodes` is empty → message + `return -1`.
4. **Build prompt** — `build_prompt(nodes, **filters, round_num=round_num or 0, cluster_cache=..., prompt_template=...)` returns `(prompt_text, stats_dict)`. The `stats` dict is printed to stderr to give the operator feedback: network size, filters applied, clustering mode, budget/sampling, agents in scope.
5. **`--dry-run` shortcut** — print the prompt (first 3000 chars + an elision notice), `return 0`. This intentionally short-circuits *before* model invocation so users can inspect without spending tokens.
6. **Model resolution + invocation** — `model = args.model or "claude"`. `invoke_model(prompt, model=model, timeout=args.timeout)` is wrapped in three specific catch clauses: `FileNotFoundError` (CLI not installed / config wrong), `subprocess.TimeoutExpired`, and a catch-all. All → `return -1`.
7. **Parse** — `parse_proposals(response)` extracts structured proposal dicts from the LLM text.
8. **Empty-proposal fast path** — if the parser found nothing, append a zero-round record and `return 0` (classified as saturated). Note: the appended record **omits** the `proposals_found` count of the parsed result because there wasn't one.
9. **Validate** — `validate_proposals(proposals, nodes)` returns `(valid, skipped)`; skipped entries are printed as `SKIP <id>: <reason>`. This is where ID collisions and malformed references get filtered out before any DB writes.
10. **Build `round_result`** — a dict that will become `report_state["rounds"][-1]`. It contains network stats, proposals found, valid count, skipped list, applied list, and `added: 0` as a default.
11. **No-valid fast path** — append and `return 0`.
12. **Apply branch** (`args.auto or args.exhaust`):
    - `apply_proposals(valid, db_path=args.db)` returns `[(proposal, result), ...]`.
    - `result` is a dict on success (contains `truth_value`) — counted toward `added` and recorded in `round_result["applied"]`. Otherwise it's a string error → printed to stderr as `FAIL`.
    - Appends round record, writes partial report, returns `added`.
13. **Review branch** (otherwise):
    - `write_proposals_file(valid, Path(args.output))` writes markdown proposals to disk.
    - Records `"proposed": len(valid)` in `round_result` and `"added": 0`.
    - Appends round record, writes partial report, returns `len(valid)`.

---

## Side Effects

**I/O — stderr:** many progress lines (network stats, filters, clustering, "Deriving with model…", SKIP lines, per-proposal added/failed lines).

**I/O — stdout:** only in `--dry-run` (the prompt) and in the apply branch (`Added <id> [truth]`). Most other output is stderr to keep the proposal file clean.

**Disk:**
- Reads the SQLite DB via `api.export_network`.
- Writes proposals markdown to `args.output` (review mode only).
- Writes the partial JSON report via `_write_derive_report` (when `report_state` is provided). That helper serializes `report_state["rounds"]` plus metadata into `report_state["report_path"]`.

**Database:**
- Only mutated in `--auto`/`--exhaust` mode via `apply_proposals`. Review mode never writes to the DB.

**External process:** `invoke_model` shells out to an LLM CLI (or API backend). May block for up to `args.timeout` seconds.

**Mutable shared state:** `report_state["rounds"]` grows by one element per invocation (including the two fast-path returns). `cluster_cache` may be lazily populated with embeddings.

**Shadowing:** Inside the apply branch, the loop variable `result` shadows the earlier network-load `result`. The network-load payload was already destructured into `nodes`, so this is safe, but it's easy to misread.

---

## Error Handling

**Errors → `return -1` (fatal):**
- Any exception from `api.export_network` (generic `except Exception`).
- Empty network (`if not nodes`).
- `FileNotFoundError` from `invoke_model` (usually: model CLI not on PATH).
- `subprocess.TimeoutExpired`.
- Any other exception from `invoke_model` (catch-all — the traceback is swallowed, only `str(e)` is printed).

**Errors → continue with graceful degradation:**
- Individual proposal validation failures. `validate_proposals` returns `(valid, skipped)` and skipped items are logged to stderr; if all fail, the function returns `0` without raising.
- Per-proposal DB apply failures. `apply_proposals` yields `(proposal, <string error>)` tuples; these are printed as `FAIL <id>: <msg>` and **not** counted in `added`. Round result is still appended with the partially successful count.
- No proposals parsed at all → treated as successful saturation, not an error.

**Errors NOT caught:**
- `AttributeError` if `args` is missing a required attribute (e.g. custom caller construction).
- `KeyError` in `stats['total_in']`, `stats['agents']`, etc. — `build_prompt` must supply these keys unconditionally.
- `KeyError` on `p["id"]` in the skipped-applied loop if a proposal dict lacks `id`.
- Errors from `_write_derive_report` (e.g. write permission on `report_path`).
- Errors from `write_proposals_file`.

---

## Usage Patterns

Called exclusively from `cmd_derive`:

```python
# Single round:
added = _derive_one_round(args, report_state=report_state,
                          cluster_cache=cluster_cache,
                          prompt_template=prompt_template)
if added < 0:
    sys.exit(1)

# Exhaust fixpoint loop:
for round_num in range(1, max_rounds + 1):
    added = _derive_one_round(args, round_num=round_num,
                              report_state=report_state,
                              cluster_cache=cluster_cache,
                              prompt_template=prompt_template)
    if added < 0:
        sys.exit(1)
    if added == 0:
        break  # saturated
    total_added += added
```

**Caller obligations:**
- Treat `-1` as fatal.
- In the exhaust loop, treat `0` as "stop".
- Ensure `report_state` is finalized by `_write_derive_report(report_state, "complete")` after the loop, not by this function (which only ever writes `"partial"`).
- Load `cluster_cache` **once** before the loop (this function consumes, not constructs, it).

**Combining `--dry-run` with `--exhaust`:** Not guarded. `--dry-run` returns `0` immediately, which the exhaust loop interprets as saturation after round 1. In practice that just means the user sees only the round-1 prompt, but it's an unenforced assumption.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `reasons.api.export_network` | Load current beliefs |
| `reasons.derive.build_prompt` | Serialize nodes + filters + optional clustering into an LLM prompt and stats |
| `reasons.derive.parse_proposals` | Extract structured proposals from model output |
| `reasons.derive.validate_proposals` | Filter proposals against the live node set |
| `reasons.derive.apply_proposals` | Persist proposals to the DB (auto/exhaust only) |
| `reasons.derive.write_proposals_file` | Emit markdown proposals (review mode) |
| `reasons.llm.invoke_model` | Shell out to LLM backend |
| `_write_derive_report` (same module) | Serialize cumulative report to JSON |
| `subprocess` | Catch `TimeoutExpired` |
| `Path` (pathlib, module-level) | Wrap `args.output` |
| `sys` (module-level) | Print to stderr |

---

## Assumptions Not Enforced by Types

1. **`stats` keys.** `stats['total_in']`, `stats['total_derived']`, `stats['max_depth']`, `stats['agents']`, `stats['agent_names']` are accessed with direct indexing — `build_prompt` must always include them, even when the corresponding filter is inactive.
2. **Proposal shape.** `p["id"]` is expected on every proposal dict returned by `parse_proposals`; a missing key raises `KeyError` mid-round.
3. **`apply_proposals` yield contract.** The caller assumes the yielded second item is a `dict` with `truth_value` on success, and *anything else* (typically a `str`) on failure. A silent change to always returning a dict would silently inflate `added`; a change to always returning a string would silently zero out `added`.
4. **`report_state` shape.** `_write_derive_report` assumes `report_state` has `report_path`, `ts`, `model`, `timeout`, `exhaust`, `filters`, `rounds` — all with those exact key names.
5. **`round_num or …` fallback.** Both `round_num or 0` (prompt) and `round_num or 1` (report) rely on `round_num` being `None` for the single-round case; a caller passing `0` will silently be treated as round 1 in the report but round 0 in the prompt.
6. **`nodes` empty check semantics.** `if not nodes` treats an *empty dict* as fatal. This is deliberate, but means a network that has been fully retracted will not be derivable even though the DB isn't corrupt.
7. **Model identifier contract.** `invoke_model` is assumed to understand the `"claude"` string default and whatever prefix scheme `args.model` uses (`ollama:`, `api:`, `vertex:` — see the CLI help).

---

## Topics to Explore

- [function] `reasons/cli.py:_write_derive_report` — How the partial-vs-complete report lifecycle converges; note `total_added` is derived by summing `round["added"]`, which is why the field is always present.
- [function] `reasons/derive.py:build_prompt` — Which keys of `stats` are unconditional vs. optional, and how `round_num or 0` affects intra-cluster rotation across rounds.
- [function] `reasons/derive.py:apply_proposals` — The exact contract for the second yielded element (dict vs string), which controls whether a proposal is counted as "added".
- [function] `reasons/llm.py:invoke_model` — The `model=` prefix dispatch, timeout behavior, and what `FileNotFoundError` implies about the user's environment.
- [general] `derive-exhaust-fixpoint` — The `--exhaust` loop in `cmd_derive` treats `0` as saturation, `>0` as progress, and `-1` as fatal — investigate edge cases (e.g. `--dry-run --exhaust`, `--auto` off in a single round, all-proposals-rejected rounds).

---

## Beliefs

- `derive-one-round-returns-minus-one-on-fatal-error` — `_derive_one_round` returns `-1` for any unrecoverable error (network load, empty network, model invocation, timeout), and callers must treat that as `sys.exit(1)`.
- `derive-one-round-returns-zero-means-saturated` — A return value of `0` from `_derive_one_round` is the exhaust-loops saturation signal (no additions made); it also covers `--dry-run`, empty proposals, and all-invalid proposals.
- `derive-one-round-requires-args-namespace-with-derive-attributes` — The function uses ~20 `args` attributes with direct attribute access; there is no type-checking layer, so a missing attribute is an `AttributeError`.
- `derive-one-round-applies-only-in-auto-or-exhaust-mode` — DB writes happen exclusively under `args.auto or args.exhaust`; the default review mode only writes a markdown proposals file to `args.output`.
- `derive-one-round-appends-exactly-one-report-round` — Every non-`-1` path (dry-run aside) appends exactly one entry to `report_state["rounds"]`, and each entry has an `"added"` key required by `_write_derive_report`'s total calculation.
- `derive-one-round-reloads-network-each-call` — The network is re-exported from SQLite at the start of every round; only `cluster_cache` survives across rounds, so in-memory changes made by `apply_proposals` are visible to the next round's prompt construction.
- `derive-one-round-review-mode-return-is-not-added-count` — In review mode the return value is `len(valid)` (proposals written), not beliefs added, contradicting the docstring's "number of beliefs added" claim.
