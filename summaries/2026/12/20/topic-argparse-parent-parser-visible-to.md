---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Whether `--visible-to` is registered once on a shared parent parser vs. per-subparser; determines whether an unknown command like `list-negative` will silently accept the flag or error.

# `--visible-to` registration: per-subparser, and what that means for `list-negative`

**Short answer:** `--visible-to` is registered individually on each supporting subcommand's parser (`status`, `show`, `explain`, the trace commands, `export`) — there is **no shared parent parser** in `reasons/cli.py`. Combined with strict parsing (`parse_args`, never `parse_known_args`), this means an invocation like `reasons list-negative --visible-to public` **errors, not silently accepts** — but the specific error is worth unpacking, because the flag's registration location and the unknown-command failure are actually two separate mechanisms.

## 1. There is no shared parent parser

The grep for `add_subparsers|parents=|add_parser\(` returned 113 matches, and **every single `parents=` hit is `report_dir.mkdir(parents=True, exist_ok=True)`** (cli.py:1899, 2701, 2929, 3041, 3130) — pathlib calls, not argparse. So there is no `common = ArgumentParser(...)` being passed via `sub.add_parser(..., parents=[common])`.

Instead, there is one flat registry at `reasons/cli.py:3403`:

```python
sub = parser.add_subparsers(dest="command")
p = sub.add_parser("init", ...)   # 3406
p = sub.add_parser("add", ...)    # 3411
...
p = sub.add_parser("status", ...) # 3512
p = sub.add_parser("show", ...)   # 3528
p = sub.add_parser("explain", ...) # 3553
```

~100 subparsers are added one at a time (only 25 of the 113 matches are displayed; `reasons_lib/cli.py` is a 3-line `from reasons.cli import *` shim, so this is the only parser definition in the codebase).

## 2. The test harness pins `--visible-to` to the subparser layer

`tests/test_cli.py`'s `run_cli` helper builds argv as:

```python
argv = ["reasons"]
if db_path:
    argv += ["--db", db_path]   # globals BEFORE the subcommand
argv += list(args)              # command flags AFTER the subcommand
```

This asymmetry is diagnostic. `test_status_visible_to` runs `reasons --db … status --all --visible-to public` and asserts `code == 0`; `test_show_access_denied` runs `show fin --visible-to hr` and asserts `code == 1` with "Access denied" — meaning the flag *parsed successfully* and the denial came from the API layer, not argparse. If `--visible-to` lived only on the root parser (or a parent that didn't reach these subparsers), the trailing flag would surface as `unrecognized arguments` (exit 2) and both tests would fail. Note that argparse never lets the root parser match options placed *after* the subcommand token — subparser leftovers go straight to the "unrecognized arguments" error — so root-level registration is ruled out by the passing tests.

The API surface confirms the per-command shape: each consumer in `reasons/api.py` takes its own `visible_to` parameter — `get_status` (782), `show_node` (942), `explain_node` (1104), `trace_assumptions` (1126), `trace_access_tags` (1151), `export_network` (1886) — 277 `visible[-_]to` matches repo-wide. Repeated plumbing, not one shared path.

## 3. What actually happens with `reasons list-negative --visible-to public`

| Invocation | Failure point | Exit code |
|---|---|---|
| `reasons list-negative --visible-to public` | Subparsers **choice validation** at cli.py:3403: `error: argument command: invalid choice: 'list-negative' (choose from 'init', 'add', …)` | 2 |
| `reasons add x "text" --visible-to public` | Subparser **option matching**: `error: unrecognized arguments: --visible-to public` (the `add` subparser doesn't define it; its handler `cmd_add` reads `access_tags`, not `visible_to`) | 2 |
| `reasons status --all --visible-to public` | Parses fine; filtered by `api.get_status` | 0 |

Two key points:

1. **The first row is registration-independent.** The subparsers action validates the command token against its registered names *before* any subparser option parsing. Even a shared parent parser or root-level `--visible-to` would not rescue an unknown command — the flag is never examined. So the question's premise slightly conflates flag registration with command dispatch.
2. **The second row is where registration location actually matters.** Because `parse_known_args` has **zero matches** repo-wide, the CLI uses strict `parse_args`. With per-subparser registration, an unsupported flag on a *registered* command is a loud, exit-2 error. Had the codebase used `parents=[common]`, every subcommand would parse `--visible-to`, and handlers using the codebase's defensive `getattr(args, …, default)` idiom (see `cmd_add`'s `getattr(args, "namespace", None)`, `getattr(args, "any", False)`) would silently no-op it — the "silent acceptance" scenario. Per-subparser registration trades ~6 repeated `add_argument` lines for fail-loud behavior.

Also note the exit-code contract: argparse usage errors exit **2**, while handler-reported failures use `sys.exit(1)` (e.g., `cmd_add`'s `ValueError` path). `run_cli` captures this via `SystemExit.code`, so the two failure modes are distinguishable in tests.

## What the observations don't show

- **The literal `add_argument("--visible-to", …)` lines.** The cli.py read covered lines 0–300; parser construction starts ~3400. The `locate_visible_to_flag` sample displayed only `api.py` matches (27 of 277). Per-subparser registration is therefore *inferred* from the passing tests plus the absence of `parents=` — a direct read of cli.py lines ~3500–3600 would confirm it (and reveal the flag's `action=`, e.g., `append` vs. comma-split, since `visible_to` is `list[str] | None`).
- **The full command list.** Only 25 of 113 `add_parser` matches are displayed, so "list-negative is unregistered" rests on the question's premise rather than verification.
- **The dispatch tail of `main()`** — whether it uses `set_defaults(func=…)` or if/elif on `args.command`, and whether subparsers are `required`.

## Topics to Explore

- [function] `reasons/cli.py:main` — The parser construction and dispatch live past line 3403; read the literal `--visible-to` `add_argument` calls and the post-`parse_args` dispatch to confirm the per-subparser story directly.
- [function] `reasons/api.py:_is_visible` — The single predicate (`access_tags ⊆ visible_to`) behind every `--visible-to` path; note which callers filter (`get_status`:814) vs. raise `PermissionError` (`show_node`:957, `explain_node`:1118, `trace_assumptions`:1141, `trace_access_tags`:1165).
- [file] `tests/test_cli.py` — `run_cli`'s argv assembly (globals before the command, command flags after) and its `SystemExit.code` capture encode the CLI's option-placement contract; look for explain/trace/export tests using `--visible-to`.
- [general] `argparse-parents-mechanism` — How `parents=[common]` copies actions into each subparser at `add_parser` time, and why it converts unsupported flags into silent no-ops instead of exit-2 errors.
- [general] `cli-exit-code-contract` — Exit 2 (argparse usage errors) vs. 1 (handler-reported errors via `sys.exit(1)`) vs. 0; `run_cli` distinguishes them via `SystemExit.code`.

## Beliefs

- `visible-to-is-registered-per-subparser` — In `reasons/cli.py`, `--visible-to` is added to individual subparsers (`status`, `show`, `explain`, `trace-assumptions`, `trace-access-tags`, `export`); the file contains zero argparse `parents=` usage (all `parents=` hits are `Path.mkdir` at lines 1899–3130).
- `unknown-subcommand-causes-invalid-choice-error` — The `add_subparsers(dest="command")` action at `reasons/cli.py:3403` validates the command token against registered choices, so `reasons list-negative …` exits 2 with "invalid choice" before any option string is parsed, regardless of where `--visible-to` is registered.
- `strict-parsing-prevents-silent-flag-acceptance` — `reasons/cli.py` never calls `parse_known_args` (zero matches repo-wide), so passing `--visible-to` to a registered subcommand that doesn't define it exits 2 with "unrecognized arguments" instead of silently ignoring the flag.
- `cli-visible-to-maps-to-api-visible-to` — Each CLI `--visible-to` flag feeds exactly one api function's `visible_to` parameter (`get_status`:782, `show_node`:942, `explain_node`:1104, `trace_assumptions`:1126, `trace_access_tags`:1151, `export_network`:1886).
- `node-visibility-requires-subset-of-visible-to` — `_is_visible` (`reasons/api.py:36`) requires a node's `access_tags` to be a subset of `visible_to`, and passing `visible_to=None` bypasses the check entirely (guards at api.py:814, 957, 1118, 1141, 1165).
