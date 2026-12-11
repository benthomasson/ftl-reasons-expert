---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search for a dict literal or registry mapping command strings to `cmd_*` functions, since the provided regex would not catch a differently named mapping.

## Explanation

The goal is to locate the place where CLI command strings such as `"add"`, `"add-justification"`, or `"retract"` are mapped to the corresponding `cmd_*` handler functions.

From the observations, we can already see the handler layer in `reasons/cli.py` lines 1–800. That portion defines many thin wrappers around `reasons.api`, including:

- `cmd_init`
- `cmd_add`
- `cmd_add_justification`
- `cmd_remove_justification`
- `cmd_retract`
- `cmd_assert`
- `cmd_what_if`
- `cmd_status`
- `cmd_stats`
- `cmd_show`
- `cmd_tag`
- `cmd_untag`
- `cmd_tags`
- `cmd_add_source`
- `cmd_explain`
- and others

These functions format API results for terminal output. However, the returned slice does **not** show `main()`, the `argparse` parser construction, or any command registry/mapping. Since `reasons/cli.py` has 4,468 total lines and only lines 1–800 were returned, the actual dispatch code is almost certainly in the unobserved remainder of the file.

The tests confirm the dispatch layer exists. In `tests/test_cli.py`, `run_cli` patches `sys.argv` and calls `main()` imported from `reasons.cli`. For example, tests invoke commands like `"init"`, `"add"`, `"status"`, `"show"`, etc. That means `reasons.cli.main()` must parse the command string and route it to one of the `cmd_*` functions.

The grep observations are not reliable for proving absence of a mapping. In particular, `grep_cmd_references_reasons_cli` reports zero matches for `cmd_[A-Za-z0-9_]+`, but the visible content of `reasons/cli.py` clearly contains `cmd_init`, `cmd_add`, and many other `cmd_*` names. That inconsistency means the grep results should not be trusted as evidence that no mapping exists; they may have been scoped incorrectly, escaped incorrectly, or run against a diff rather than the full file.

Also, `reasons_lib/cli.py` is just:

```python
from reasons.cli import *  # noqa: F401,F403
```

So it contains no command mapping of its own.

To find the mapping, search the remainder of `reasons/cli.py` for patterns such as:

- `def main`
- `ArgumentParser`
- `add_subparsers`
- `add_parser`
- `set_defaults(func=cmd_...)`
- `set_defaults(handler=cmd_...)`
- `args.func(args)`
- `args.handler(args)`
- `getattr(..., f"cmd_{...}")`
- Dictionary literals whose values are `cmd_*` functions

Because the mapping may have a different name, do not search only for `COMMANDS`, `HANDLERS`, `registry`, or `dispatch`. It could be called `_COMMAND_MAP`, `_DISPATCH_TABLE`, `ACTIONS`, `COMMANDS_BY_NAME`, `SUBCOMMANDS`, `_PARSERS`, or something similarly arbitrary.

The likely forms are either an explicit dict:

```python
COMMANDS = {
    "init": cmd_init,
    "add": cmd_add,
    "add-justification": cmd_add_justification,
    ...
}
```

or an argparse-style binding:

```python
subparsers.add_parser("add").set_defaults(func=cmd_add)
...
args.func(args)
```

or even dynamic resolution:

```python
func = getattr(sys.modules[__name__], f"cmd_{args.command.replace('-', '_')}")
```

The key observation is: the handler functions are present in the first 800 lines, but the command-string-to-handler binding is not visible there. The next place to inspect is the rest of `reasons/cli.py`, especially around `main()` and any `argparse` subparser setup.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect lines 801–4468 for `main()`, `argparse.ArgumentParser`, `add_subparsers`, and any command-to-handler registry.
- [function] `tests/test_cli.py:run_cli` — Shows how command strings are passed through `main()` and reveals the expected command names.
- [general] `argparse-subparser-dispatch` — Understand whether the CLI uses `set_defaults(func=...)`, a dict registry, or dynamic `getattr` dispatch.
- [file] `reasons_lib/cli.py` — Confirms the `reasons_lib` package only re-exports `reasons.cli` and does not define its own command mapping.
- [general] `command-registry-pattern` — Search for differently named registry patterns such as `_COMMAND_MAP`, `_DISPATCH_TABLE`, `ACTIONS`, or `SUBCOMMANDS`.

## Beliefs

- `cli-wrappers-call-api` — The observed `cmd_*` functions in `reasons/cli.py` call corresponding functions in `reasons.api`.
- `main-dispatches-command-strings` — `reasons.cli.main` is the entry point used by `tests/test_cli.py` to parse and dispatch CLI command strings.
- `reasons-lib-cli-reexports-reasons-cli` — `reasons_lib/cli.py` is a three-line wildcard re-export of `reasons.cli`.
- `command-mapping-not-in-returned-slice` — The returned first 800 lines of `reasons/cli.py` contain `cmd_*` definitions but do not show the command-string mapping or `main()`.
- `grep-cmd-results-contradict-content` — The grep result reporting zero `cmd_*` matches in `reasons/cli.py` contradicts the visible `cmd_init`, `cmd_add`, and other handler definitions.
