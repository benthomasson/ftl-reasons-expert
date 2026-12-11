---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Check for `add_parser` calls or manual `if args.subcommand` logic that uses names other than `args.command`.

## Answer

The observed code is consistent with a single top-level subcommand attribute: **`args.command`**. There is no observed manual dispatch on `args.subcommand`, `args.subcmd`, `args.cmd`, `args.command_name`, or `args.command_group`.

### Evidence

- **Parser registrations** are made with `sub.add_parser(...)` in `reasons/cli.py`, starting around line 3406:
  - `reasons/cli.py:3406` — `sub.add_parser("init", ...)`
  - `reasons/cli.py:3411` — `sub.add_parser("add", ...)`
  - `reasons/cli.py:3430` — `sub.add_parser("add-justification", ...)`
  - and many more through `reasons/cli.py:3608` for `trace-access-tags`.
  - The observation reports `total_count: 96`, but only a subset of matches is shown, so the full registration block should still be inspected.

- **Top-level dispatch uses `args.command` only**:
  - `reasons/cli.py:4365` — `if not args.command:`
  - `reasons/cli.py:4467` — `commands[args.command](args)`
  
  This means the command handler is selected by a dictionary lookup keyed on `args.command`.

- **No alternative subcommand attribute is used for dispatch**:
  - Search for `args.(subcommand|subcmd|cmd|action|command_name|command_group)` found only one match:
    - `reasons/cli.py:416` — `action = args.action`
  - That line is inside `cmd_what_if`, where `action` selects between `retract`, `supersede`, and assert behavior. It is **not** top-level subcommand dispatch and should not be confused with a parser-level `args.subcommand`.

- **Library wrapper re-exports the same CLI**:
  - `reasons_lib/cli.py:1` — `from reasons.cli import *`
  - So the same `reasons.cli.main` dispatch logic applies to `reasons_lib`.

- **Tests exercise the CLI through `main`**:
  - `tests/test_cli.py` imports `main` from `reasons.cli` and invokes it by patching `sys.argv`, e.g. `run_cli("add", "a", "Premise A", ...)`.
  - This confirms tests are aligned with the normal parser command path, not an alternate subcommand attribute.

### Important nuance

`add_parser("name", ...)` itself does **not** determine the attribute name used for dispatch. The relevant configuration is the `add_subparsers(...)` call, which must set `dest="command"` for `args.command` to exist. That exact `add_subparsers` line is not included in the observations, so it should be checked directly.

### What is missing

To fully verify all 96 parser registrations, inspect:

- The exact `add_subparsers(...)` call and confirm `dest="command"`.
- The complete list of `add_parser` calls, especially any `aliases=[...]` usage.
- The `commands = {...}` dictionary definition near `reasons/cli.py:4467`, to confirm every parser name/alias has a matching key.
- Any non-`args.*` access such as `getattr(args, "subcommand")` or `vars(args)["subcommand"]`, which the reported search pattern would not catch.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect the full `add_subparsers(dest=...)` setup and all 96 `add_parser` registrations around lines 3400–3610.
- [function] `reasons/cli.py:main` — Verify the no-command check and `commands[args.command](args)` dispatch path around lines 4365–4467.
- [function] `reasons/cli.py:cmd_what_if` — Confirm that `args.action` at line 416 is a nested what-if option, not a top-level subcommand attribute.
- [file] `tests/test_cli.py` — See how CLI tests invoke commands through `main` and `sys.argv`, which reflects the expected parser naming contract.
- [general] `argparse-subcommand-dispatch` — Review whether aliases, `dest`, or manually populated command maps could create names that differ from `args.command`.

## Beliefs

- `main-dispatches-via-args-command` — `reasons/cli.py:main` selects handlers using `commands[args.command](args)` at line 4467.
- `parser-command-names-are-add-parser-strings` — Observed subcommands such as `init`, `add`, and `add-justification` are registered via `sub.add_parser(...)` in `reasons/cli.py` starting at line 3406.
- `cmd-what-if-uses-args-action-non-dispatch` — The only observed alternative attribute is `args.action` at `reasons/cli.py:416`, used inside `cmd_what_if` rather than for top-level subcommand dispatch.
- `library-cli-reexports-main-cli` — `reasons_lib/cli.py` re-exports `reasons.cli` with `from reasons.cli import *`.
- `tests-exercise-cli-through-main` — `tests/test_cli.py` imports `main` from `reasons.cli` and invokes it by patching `sys.argv`.
