---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Audit all mutating CLI commands for a consistent `--apply` / dry-run / confirmation convention.

# Audit: `--apply` / Dry-Run / Confirmation Convention in Mutating CLI Commands

## Headline finding

Within the portion of `reasons/cli.py` we can actually inspect — **lines 1–250 of 4,468** — there is **no `--apply`, dry-run, or confirmation convention at all**. Every mutating command handler is a "fire immediately" wrapper: it calls its `api.*` function unconditionally and prints the consequences *after* the fact. The only pre-mutation guard anywhere in the visible code is `init`'s `--force` flag.

**Important caveat before anything else:** this audit is incomplete, and the search evidence gathered is invalid (see "Evidence quality" below). The conclusion above holds only for the lines actually read.

## Inventory of mutating commands (visible portion)

| Command | Handler (line) | API call | Pre-mutation guard |
|---|---|---|---|
| `init` | `cmd_init` (cli.py:17) | `api.init_db(force=args.force, ...)` | ✅ Fail-closed: raises `FileExistsError` unless `--force` (handled at lines 28–31) |
| `add` | `cmd_add` (cli.py:41) | `api.add_node(...)` | ❌ None |
| `add-justification` | `cmd_add_justification` (cli.py:70) | `api.add_justification(...)` | ❌ None |
| `remove-justification` | `cmd_remove_justification` (cli.py:92) | `api.remove_justification(...)` | ❌ None |
| `retract` | `cmd_retract` (cli.py:138) | `api.retract_node(...)` | ❌ None |
| `mark-duplicate` | `cmd_mark_duplicate` (cli.py:154) | `api.mark_duplicate(...)` | ❌ None (hard-fails on `--pg`) |
| `mark-superseded` | `cmd_mark_superseded` (cli.py:176) | `api.mark_superseded(...)` | ❌ None (pg-blocked) |
| `defeat-justification` | `cmd_defeat_justification` (cli.py:198) | `api.defeat_justification(...)` | ❌ None (pg-blocked) |
| `defeat-with-scope` | `cmd_defeat_with_scope` (cli.py:229, truncated at line 249) | call not visible | ❌ Input validation only (lines 234–249) |

None of these handlers reads an `apply`/`dry_run`/`confirm` attribute off `args`, and none calls `input()` to prompt. (Line numbers are counted within the 250-line excerpt starting at line 1.)

## The existing safety model, such as it is

The codebase's philosophy is **"mutate first, explain after, help you undo"** — the opposite of "preview, confirm, apply":

- **Post-hoc cascade reporting.** `_print_cascade` (cli.py:113) prints `went_out`/`went_in` lists *after* `retract` commits; `cmd_add_justification` (lines 84–85), `cmd_remove_justification` (106–107), `cmd_mark_duplicate` (170–173), `cmd_mark_superseded` (192–195), and `cmd_defeat_justification` (221–226) all print the `changed` list after the fact.
- **Restoration hints.** `_print_restoration_hints` (cli.py:127) prints ready-to-paste recovery commands (`reasons add-justification <id> --sl <surviving> --any`, line 135) when a multi-premise SL node goes OUT. This is an implicit acknowledgment that mutations can have surprising blast radius — exactly what a dry-run would prevent.
- **One fail-closed precedent.** `cmd_init` (line 17) is the lone example of the convention being audited for: without `--force`, `api.init_db` raises `FileExistsError`, and the CLI exits 1 with "Use --force to reinitialize." The codebase knows how to write an opt-in-to-destructive pattern; it applies it to exactly one command.
- **Backend gating instead of confirmation.** Four commands (cli.py:154, 176, 198, 229) hard-fail when `--pg` or `REASONS_PG_CONNINFO` is set, while the add/retract family routes through `_backend_kwargs(args)` for both backends. The mutating surface is already inconsistent along this axis — and along error handling, which varies per command (`ValueError` only in `cmd_add`, `KeyError` only in `cmd_retract`, etc.).

## Evidence quality: why the zero-match searches prove nothing

All six grep-style observations returned `total_count: 0` — including `find_all_argparse_entry_points` searching for `ArgumentParser|argparse`. But `import argparse` is plainly visible at **cli.py:6** in the excerpt we read. The search tooling is therefore demonstrably broken or mis-scoped, and the zero counts for `apply`, `dry[-_]?run`, `confirm|--yes`, `input(`, and `add_argument` **cannot be treated as evidence of absence**. The only trustworthy evidence is the direct read of lines 1–250.

## What's missing to close the audit

1. **Lines 250–4468 of `reasons/cli.py` (~94% of the file).** The argparse construction — subparsers, all `add_argument` calls, `main()` — lives in this unread region, which is precisely where any `--apply`/`--dry-run`/`--yes` flags would be defined. `_backend_kwargs` is also referenced throughout but never defined in the excerpt.
2. **The tail of `cmd_defeat_with_scope`**, cut off at line 249. We see its pre-flight validation of the scope JSON (file exists, `scope_findings` non-empty, `missing_property` non-empty) but not the mutation itself. It's the only command that validates a *batch* input before acting — the natural template for a dry-run.
3. **`reasons/api` signatures.** The handlers are thin wrappers; the cascade results (`changed`, `went_out`, `went_in`, `restoration_hints`) are computed inside the api. A dry-run requires api-level support (e.g., running the truth-maintenance cascade inside a rolled-back transaction) — the CLI cannot fake a preview.
4. **Other entry points.** Whether console scripts or a divergent second CLI exist (the `check_lib_cli_duplicate_divergence` observation hints at a lib/CLI duplication concern) is unverified because its search also returned zero matches.

## If you were to introduce the convention

Two coherent designs — pick one polarity:

- **Default-dry-run + `--apply`** (matches `init`'s fail-closed spirit): mutating commands print the would-be cascade via the existing `_print_cascade` machinery and exit without writing unless `--apply` is passed.
- **Default-apply + `--dry-run` / `--yes`** (matches current behavior, lower migration cost): add a preview flag and an interactive prompt with a `--yes` bypass.

Rollout at the handler layer is mechanically cheap because handlers already read optional flags defensively via `getattr(args, "flag", default)` (e.g., `any_mode=getattr(args, "any", False)` at cli.py:56, `namespace` at line 55) — adding `apply=getattr(args, "apply", False)` degrades gracefully for subparsers that don't define the flag. The hard part is the api layer: producing `went_out`/`went_in` *without committing*.

---

## Topics to Explore

- [file] `reasons/cli.py` — Lines 250–4468 contain the argparse parser construction (`add_argument` calls, subparsers, `main()`) and `_backend_kwargs`, where any existing `--apply`/`--dry-run` flags would be defined; the audit cannot be closed without reading them.
- [function] `reasons/cli.py:cmd_defeat_with_scope` — Truncated at line 249; its pre-flight JSON validation is the closest existing analogue to a dry-run and reveals how batch mutations are performed.
- [file] `reasons/api.py` — Determines whether a preview is even implementable: check whether mutation functions (`init_db`, `add_node`, `retract_node`, etc.) accept transaction or simulation hooks, since cascade results are computed in the api, not the CLI.
- [general] `search-tooling-reliability` — All six grep observations returned zero matches despite `import argparse` existing at cli.py:6; re-run searches with a verified scope before concluding any flag is absent.
- [general] `pg-backend-parity` — Four mutating commands hard-fail on `--pg` while four others support it via `_backend_kwargs`; a uniform confirmation convention must decide how it spans both backends.

## Beliefs

- `cli-mutating-commands-execute-immediately` — Every mutating handler visible in `reasons/cli.py` lines 1–250 (`cmd_init` through `cmd_defeat_justification`) invokes its `api.*` mutation unconditionally, with no `--apply`, dry-run, or interactive confirmation check in the handler body.
- `init-requires-force-to-reinitialize` — `api.init_db` raises `FileExistsError` when the target exists unless `cmd_init` passes `force=True` from `--force`, making `init` the only fail-closed mutating command observed (cli.py:17–31).
- `cli-reports-cascades-only-after-mutation` — Cascade consequences (`changed`, `went_out`, `went_in`) are printed only after the api call commits, via `_print_cascade` (cli.py:113) and `_print_restoration_hints` (cli.py:127); no pre-mutation preview exists.
- `cli-handlers-are-thin-wrappers-over-api` — Each command handler calls exactly one `api` function and formats the returned dict, so implementing a dry-run requires api-level support (e.g., transaction rollback), not CLI changes alone.
- `pg-unsupported-mutators-fail-closed` — `cmd_mark_duplicate` (cli.py:154), `cmd_mark_superseded` (cli.py:176), `cmd_defeat_justification` (cli.py:198), and `cmd_defeat_with_scope` (cli.py:229) exit 1 under `--pg`/`REASONS_PG_CONNINFO`, while the add/retract family routes through `_backend_kwargs` supporting both backends.
