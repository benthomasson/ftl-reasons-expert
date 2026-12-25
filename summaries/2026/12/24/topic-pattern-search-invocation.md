---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The exact tool, command, and flags are required to establish recursive scope.

# Establishing Recursive Scope in `ftl-reasons`

**Short answer up front:** The tool is the **`reasons` CLI** (package `ftl-reasons`). The only command that *establishes* scope is **`reasons defeat-with-scope`**, handled by `cmd_defeat_with_scope` (`reasons/cli.py:230`). Best reconstruction of the invocation — flag spellings are *inferred* from the handler's `args.*` accesses, because the argparse block was never observed (see gaps below):

```bash
reasons defeat-with-scope NODE_ID JUSTIFICATION_INDEX \
  --scope-file scope.json \      # required — JSON, must exist
  [--type invalid-inference] \   # defeater type; this is the default
  [--defeater-id ID] \
  [--reason-type TYPE] \         # falls back to the file's defeat_reason_type
  [--db PATH]                    # SQLite path; --pg is refused outright
```

Two caveats before the detail:

1. **Nothing in the observed code shows `defeat-with-scope` itself recursing.** The recursion in this codebase lives in the graph-traversal layer (`reasons/pg.py`) and in Merkle hashing (`reasons/merkle.py:5`) — and every recursive function we can see is in the **PostgreSQL** backend, which `defeat-with-scope` refuses to run against (`cli.py:232`). "Recursive scope" is really a two-stage pipeline: recursive tracing establishes what a belief rests on; the review → defeat pipeline establishes scope *over* that structure.
2. **The argparse definitions were not observed.** `cli.py` is 4,468 lines; we only have lines 0–299. Everything about exact flag names below is reconstructed from attribute accesses, not from parser definitions.

## The tool

The `reasons` executable, installed via `pip install ftl-reasons` / `uv tool install` / `uvx ftl-reasons` (README). Handlers in `reasons/cli.py` are thin wrappers over `reasons.api`; `reasons_lib/cli.py` is a 3-line backwards-compatibility shim (`from reasons.cli import *`).

## The command's full contract

From `cmd_defeat_with_scope` (`cli.py:230–275`):

| Input | Attribute | Required | Default / fallback | Evidence |
|---|---|---|---|---|
| Node ID | `args.node_id` | yes | — | cli.py:256 |
| Justification index | `args.justification_index` | yes | — | cli.py:256 |
| Scope file | `args.scope_file` | yes | must exist | cli.py:236–238 |
| Defeater type | `args.type` | no | `"invalid-inference"` | cli.py:257 |
| Defeater ID | `args.defeater_id` | no | `None` | cli.py:258 |
| Defeat reason type | `args.reason_type` | no | file's `defeat_reason_type` | cli.py:250 |
| DB path | `args.db` | no | — | cli.py:259 |

Hard preconditions — each prints to stderr and exits 1:

- `--pg` passed **or** `REASONS_PG_CONNINFO` set → "defeat-with-scope is not supported with --pg" (`cli.py:231–233`). Note the `getattr(args, "pg", None)` defensive style and the env-var check — the subparser may not even register `--pg`, but the env var still blocks it.
- Scope file missing (`cli.py:237–238`); `scope_findings` empty (`cli.py:245–246`); `missing_property` empty (`cli.py:247–248`).

The API call (`cli.py:255–259`) passes `db_path=args.db` directly — no `**_backend_kwargs(args)` like the other commands — confirming SQLite-only at the call level. The result's `scope_belief_ids` are then printed as "Scope beliefs: N" (`cli.py:274–275`): **this list is the established scope.**

`defeat-with-scope` belongs to a family of SQLite-only commands sharing the identical PG-refusal guard in the first 300 lines: `mark-duplicate`, `mark-superseded`, `defeat-justification`, `migrate-defeaters`.

## The required input: the scope file

The JSON file is produced by the review pipeline:

- **`scope_findings`** — array; initialized empty in the review schema (`reasons/review.py:45`), required populated whenever a derivation is judged invalid (`review.py:60`). The key finding type is **`scope-mismatch`**: "antecedents cover a narrower scope than conclusion claims" (`review.py:78`, restated at 92 and 107).
- **`missing_property`** — non-empty string; the property the antecedents fail to establish.
- **`defeat_reason_type`** — optional; used only when `--reason-type` is absent.

The concept traces back to the derive prompt: "Only include load-bearing antecedents — if a belief was in scope during your reasoning…" (`reasons/derive.py:54`), with a parallel `well_scoped` field in premise review (`reasons/review_premises.py:42`, `105`).

There is also an **automated second entry point** that bypasses the subcommand: a batch flow around `cli.py:2822` prints "Defeating N invalid belief(s) with scope beliefs...", pulls `scope_findings` from each review result (`cli.py:2824`), and calls `api.defeat_with_scope(r["id"], 0, scope_findings, missing_property, ...)` directly (`cli.py:2829–2830`) — hardcoding justification index 0. The enclosing command is not in the observations.

## Where the "recursive" half actually lives

The user-facing recursive commands are `reasons trace ID` ("Trace backward to find all premises a node rests on") and `reasons explain ID` (README). In the PG backend these are Python-level recursion with a `visited` set:

| Function | Definition | Call sites | Recursion |
|---|---|---|---|
| `_explain_recursive(cur, node_id, visible_to, visited)` | pg.py:3430 | seeded with `set()` at pg.py:2131 | per antecedent at pg.py:3489 |
| `_trace_assumptions_recursive(cur, node_id, premises, visited)` | pg.py:3375 | pg.py:2140, 3307 | per antecedent at pg.py:3397 |
| `_trace_access_tags_recursive(cur, node_id, all_tags, visited)` | pg.py:3399 | pg.py:2166, 3427 | — |

`_trace_access_tags_recursive` is the most literal "recursive scope" mechanism in the code: it accumulates a node's effective **access-tag scope** across all antecedents. `_explain_recursive` threads `visible_to`, filtering explanations by visibility scope. Separately, `reasons/merkle.py:5` hashes "all antecedents" recursively so any text mutation is detectable.

**The mismatch to hold in mind:** every observed recursive function lives in `reasons/pg.py` — the backend `defeat-with-scope` refuses. Either the SQLite path has its own unobserved recursive trace, or `api.defeat_with_scope` shares traversal code we haven't seen.

## What the observations cannot tell you

1. **Exact flag spellings.** The argparse subparsers are in the unobserved region of `cli.py` (~lines 300–4468). Whether `--scope-file` is a flag or positional, and whether `node_id`/`justification_index` are positional, are inferences.
2. **`api.defeat_with_scope` internals.** How `scope_findings` + `missing_property` become `scope_belief_ids`, and whether that computation recurses at all, is unobserved.
3. **What writes the scope file.** `review.py` defines the schema; the command/workflow that runs the review and writes the JSON is unobserved (the batch flow at `cli.py:2822` hints it exists).
4. **SQLite-side trace/explain implementations.** Only the PG versions appear.
5. **Documentation.** `grep_scope_in_docs` found **zero** matches for "scope", and the README command table omits `defeat-with-scope` entirely (along with `defeat-justification`, `mark-duplicate`, `mark-superseded`). There is no documented usage to validate the reconstruction against.

## Topics to Explore

- [file] `reasons/api.py` — The `defeat_with_scope` implementation: how `scope_findings` and `missing_property` become `scope_belief_ids`, and whether it walks antecedents recursively.
- [file] `reasons/cli.py` — The argparse section beyond line 300, where `defeat-with-scope`'s exact flags are defined, plus the batch command around line 2822 that calls the API directly.
- [file] `reasons/review.py` — The review prompt and schema that produce the scope file's `scope_findings`, including the `scope-mismatch` finding type.
- [function] `reasons/pg.py:_trace_access_tags_recursive` — The closest single mechanism to "recursive scope": recursive accumulation of access tags across all antecedents.
- [file] `reasons/merkle.py` — Recursive Merkle hashing of antecedents; how content-integrity checking interacts with the traced dependency structure.

## Beliefs

- `defeat-with-scope-requires-sqlite-backend` — `cmd_defeat_with_scope` exits 1 if `--pg` is passed or `REASONS_PG_CONNINFO` is set (`reasons/cli.py:231–233`).
- `defeat-with-scope-requires-non-empty-scope-file` — The scope JSON must exist and contain non-empty `scope_findings` and `missing_property`; missing or empty either exits 1 (`reasons/cli.py:236–248`).
- `defeat-with-scope-defaults-to-invalid-inference` — When the type flag is absent, the defeater type is `"invalid-inference"` (`reasons/cli.py:257`).
- `reason-type-flag-overrides-file-field` — `args.reason_type` takes precedence; the file's `defeat_reason_type` is used only as a fallback (`reasons/cli.py:250`).
- `observed-recursion-lives-in-pg-backend` — All three recursive traversal functions (`_explain_recursive`, `_trace_assumptions_recursive`, `_trace_access_tags_recursive`) are defined in `reasons/pg.py` (lines 3430, 3375, 3399) — the backend that `defeat-with-scope` refuses to use.
