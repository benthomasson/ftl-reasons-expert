---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: cmd_build_wiki in reasons/cli.py

# `cmd_build_wiki` — CLI Handler for `reasons build-wiki`

Defined in `reasons/cli.py`, this is the handler bound to the `build-wiki` subcommand in `main()`:

```python
commands = { ..., "build-wiki": cmd_build_wiki, ... }
```

It is a thin adapter: it translates an `argparse.Namespace` into a call to `api.build_wiki`, then formats the returned dict to terminal output.

## 1. Purpose

`reasons build-wiki` exports the belief network as interlinked markdown wiki pages on disk. `cmd_build_wiki` exists so the CLI can:

- Enforce SQLite-only (this feature isn't implemented against the PostgreSQL backend).
- Reset the LLM cost tracker when a model is supplied, so the reported cost reflects only this command.
- Forward all CLI flags to `api.build_wiki` in one call.
- Print a short, human-readable summary plus (optionally) LLM cost.

## 2. Contract

**Preconditions**
- `args` is an argparse `Namespace` returned for the `build-wiki` subparser. It must carry: `output`, `model`, `timeout`, `parallel`, `status`, `max_topics`, `cluster`, `n_clusters`, `seed`, `embedding_model`, `visible_to`, `db`, and optionally `pg`.
- `args.pg` must be falsy and `REASONS_PG_CONNINFO` must be unset — otherwise `_require_sqlite` terminates the process.
- If `args.model` is a non-empty string, a valid LLM backend must be reachable when `api.build_wiki` executes (this function does not validate the model string itself).

**Postconditions**
- A wiki tree is written under `args.output` (performed by `api.build_wiki`).
- Exactly two lines are printed to stdout: the output directory path and the belief/page counts.
- If a model was used and the cost summary is non-empty, one more line is printed to stderr.
- Returns `None`.

**Invariants**
- This function never mutates the database or the network. All change happens by writing markdown files inside `output_dir`.
- The function is synchronous and blocks until `api.build_wiki` completes.

## 3. Parameters (from `args`)

| Attribute | Type / default (from argparse) | Meaning |
|---|---|---|
| `args.output` | `str`, default `"wiki"` | Target directory for generated pages. |
| `args.model` | `str` or `None`, default `None` | LLM model for page generation. `None`/`""` disables LLM and produces structured dumps. |
| `args.timeout` | `int`, default `300` | Per-request LLM timeout in seconds. Ignored when no model. |
| `args.parallel` | `int`, default `0` | Number of concurrent LLM workers; `0` means sequential. |
| `args.status` | `"IN"` / `"OUT"` / `None` | Optional truth-value filter; coerced via `args.status or None`. |
| `args.max_topics` | `int`, default `20` | Cap on topic groups when clustering isn't used. |
| `args.cluster` | `bool`, default `False` | Switch from word-frequency topic grouping to semantic clustering. |
| `args.n_clusters` | `int` or `None` | Override auto cluster count. |
| `args.seed` | `int` or `None` | Seed for reproducible clustering. |
| `args.embedding_model` | `str` or `None` | Sentence-transformers model override. |
| `args.visible_to` | `str` (comma separated) or `None` | Access-tag filter; parsed by `_parse_visible_to`. |
| `args.db` | `str` | Path to the SQLite DB (default `reasons.db` via `api.DEFAULT_DB`). |
| `args.pg` | `str` or `None` | If set (or env var `REASONS_PG_CONNINFO`), the command refuses to run. |

**Edge cases worth noting**
- `model = getattr(args, "model", None) or ""` collapses `None` and `""` into the empty string. This is important: `api.build_wiki` distinguishes "no model" (`""`) from "LLM page generation".
- `args.status or None` normalizes an empty string to `None` so downstream filtering is a no-op regardless of how argparse defaults are set.
- `getattr(args, "parallel", 0) or 0` is defensive: it tolerates `parallel=None` (which arguably shouldn't be possible given the argparse default) and treats it as sequential.

## 4. Return Value

Returns `None`. It does not return the API result dict; callers must not rely on any value. The `result` dict is consumed only to print `result['output_dir']`, `result['total_nodes']`, and `result['pages']`. If `api.build_wiki` omits any of those keys, `KeyError` will surface here.

## 5. Algorithm

1. `_require_sqlite(args, "build-wiki")` — if PostgreSQL mode detected, print an error to stderr and `sys.exit(1)`.
2. Resolve `model = (args.model or "")` so downstream code sees a string.
3. If a model was requested, lazily import `reasons.llm.reset_cost_tracker` and call it to zero out per-command LLM cost counters.
4. Call `api.build_wiki(...)` with all parsed flags. This is the one place where files are actually written.
5. Print `Wiki written to <output_dir>/`.
6. Print `<total_nodes> beliefs across <pages> pages` on the next line, indented two spaces.
7. If a model was requested, lazily import `reasons.llm.format_cost_summary`, fetch the cost string, and — only if non-empty — print it indented to **stderr**.

The "lazy imports" of `.llm` are deliberate: they avoid pulling the LLM subsystem into the module import graph when the user runs commands that don't need it (`import reasons.cli` doesn't require `reasons.llm`).

## 6. Side Effects

- **Filesystem**: Indirectly, via `api.build_wiki`, writes/overwrites markdown pages in `args.output`. This function itself does not touch the disk.
- **Process state**: `reset_cost_tracker()` zeroes module-level cost state in `reasons.llm`.
- **Terminal I/O**: Two lines to stdout, optionally one line to stderr.
- **Process termination**: `sys.exit(1)` through `_require_sqlite` if `--pg` is active or `REASONS_PG_CONNINFO` is set.
- **External calls**: If a model is set, `api.build_wiki` performs LLM API calls (network I/O) and may fan out with `args.parallel` workers.

## 7. Error Handling

- **`sys.exit(1)` on PostgreSQL mode** — handled by `_require_sqlite` (it prints `"Error: build-wiki is not supported with --pg"`).
- **No exception handling around `api.build_wiki`.** Any `FileNotFoundError`, `PermissionError`, `RuntimeError` (e.g. missing LLM binary), model timeout, or `KeyError` on a missing result field will propagate out to `main()`, which itself does not wrap the dispatch in a try/except — so a traceback will reach the shell. This differs from many other commands in the file (e.g. `cmd_export_api`) which do catch `RuntimeError`.
- `format_cost_summary()` is assumed non-raising; the `if cost:` check only suppresses the print when the summary is empty. No comment explains this contract, but consistent with other commands (e.g. `cmd_verify`, `cmd_derive`).

## 8. Usage Patterns

Typical invocations:

```
reasons build-wiki
reasons build-wiki -o docs/wiki --status IN --max-topics 30
reasons build-wiki -m claude --parallel 4 --timeout 600
reasons build-wiki --cluster --n-clusters 12 --seed 42
```

Caller obligations:
- Only call from `main()`'s dispatch table, so `args` has the expected attributes.
- Do not call in PostgreSQL mode unless `--pg` is intentionally allowed (it isn't for this subcommand).
- Do not depend on the return value; parse stdout/stderr if a programmatic result is needed.

## 9. Dependencies

- `_require_sqlite(args, name)` (same file) — rejects `--pg` / `REASONS_PG_CONNINFO`.
- `_parse_visible_to(args)` (same file) — turns `"tag1,tag2"` into `["tag1", "tag2"]` or `None`.
- `api.build_wiki` — defined in `reasons.api`; actual export logic. Contract assumed: returns dict with `output_dir`, `total_nodes`, `pages`.
- `reasons.llm.reset_cost_tracker` and `reasons.llm.format_cost_summary` — module-level cost tracking, imported lazily.
- Standard `argparse`, `sys` (imported at module top).

## Assumptions Not Enforced by Types

- `args` supplies every attribute accessed; type checker sees a bare `argparse.Namespace` with no schema.
- `api.build_wiki` guarantees the three keys used for printing.
- `visible_to=None` is meaningful to `api.build_wiki` (means "no filter"), not an error.
- `args.model` is either absent, `None`, or a string accepted by the LLM dispatcher; no validation here.
- `reset_cost_tracker`/`format_cost_summary` exist when a model is provided; nothing guards against a stale `reasons.llm` interface.
- `args.parallel` is `int`-like; the `or 0` guard is defensive, not a real default.

## Topics to Explore

- [function] `reasons/api.py:build_wiki` — The actual wiki generator; this is where output layout, topic/cluster grouping, and LLM page synthesis live.
- [file] `reasons/llm.py` — Source of `reset_cost_tracker` and `format_cost_summary`; worth understanding what cost state is tracked and when.
- [function] `reasons/cli.py:_require_sqlite` — Explains why this command rejects `--pg` and how the SQLite-only restriction is enforced differently across commands.
- [file] `tests/test_cli.py` — Look for cases around `cmd_build_wiki` to see expected stdout format and the no-model vs. model paths.
- [general] `access-tag-filtering` — How `visible_to` flows from CLI (`--visible-to`) through `_parse_visible_to` into `api.build_wiki` and the underlying SQL filter.

## Beliefs

- `cmd-build-wiki-requires-sqlite` — `cmd_build_wiki` exits with status 1 when PostgreSQL mode is active, via `_require_sqlite(args, "build-wiki")`.
- `empty-model-disables-llm-pages` — An empty `model` string (the result of coercing `None` to `""`) causes `api.build_wiki` to run in non-LLM "structured dump" mode.
- `wiki-result-requires-three-keys` — `api.build_wiki`'s return value must contain `output_dir`, `total_nodes`, and `pages`; any omission raises `KeyError` from this handler.
- `cmd-build-wiki-resets-cost-tracker-conditionally` — `reset_cost_tracker()` is called only when `model` is non-empty, immediately before the API call.
- `cmd-build-wiki-prints-cost-to-stderr` — When a model is used and `format_cost_summary()` returns a non-empty string, that line goes to stderr (not stdout), keeping the two success lines clean for piping.
- `cmd-build-wiki-visible-to-parses-comma-string` — `args.visible_to` is a comma-separated string parsed by `_parse_visible_to` into a list of stripped non-empty tags, or `None` when absent.
