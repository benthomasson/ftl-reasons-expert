---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Enumerate `reasons.cli` argparse subparsers to get the full command-name search list before grepping tests.

## What "enumerate subparsers before grepping tests" means here

The workflow is: derive the authoritative list of CLI command names from the argparse registration code in `reasons/cli.py`, and only *then* search `tests/test_cli.py` for those names. Two properties of this codebase make the order matter:

**1. Tests couple to commands only as string literals.** Every invocation in `tests/test_cli.py` goes through the `run_cli` helper (~line 17): it builds `argv = ["reasons", ...]`, patches `sys.argv`/`stdout`/`stderr`, calls `main()`, and catches `SystemExit` (~lines 18–30). Commands appear as bare strings, e.g. `run_cli("add-justification", "b", "--sl", "a", db_path=db_path)` (~line 99). There is no shared constant between the CLI and the tests, so renaming a command breaks tests at *runtime*, not at import/collection time.

**2. Handler names ≠ command names.** The handler is `cmd_add_justification` (underscore, `reasons/cli.py` ~line 70), but the command is `add-justification` (hyphen) — proven by the usage string printed in `_print_restoration_hints` (~line 135): `reasons add-justification {hint['node_id']} --sl {surviving} --any`. Grepping tests with the wrong spelling gives misleading results: `add_justification` matches the class `TestAddJustification` (~line 93) but not the invocation; `add-justification` matches the invocation but not the class.

The consequence: if you grep the tests first, you only discover commands that are *already tested* — an untested subcommand is invisible. Starting from the `add_parser(...)` calls turns "what do the tests cover?" into a diffable question: full command list minus tested list = coverage gap.

## What the observations establish

From the captured head of `reasons/cli.py` (lines 1–150 of 4,468; the module docstring declares it "thin wrappers around reasons.api"), five handlers are visible. Line numbers below are counted from the start of each captured excerpt:

| Handler (line ~) | Inferred command | Confirmed by |
|---|---|---|
| `cmd_init` (~17) | `init` | `tests/test_cli.py` ~line 36 |
| `cmd_add` (~41) | `add` | `tests/test_cli.py` ~line 57 |
| `cmd_add_justification` (~70) | `add-justification` | hint string ~line 135; test ~line 99 |
| `cmd_remove_justification` (~92) | `remove-justification` | hyphenation inferred by analogy only |
| `cmd_retract` (~138) | `retract` | handler only; no test hit in the captured head |

Additional structural facts:

- **`--db` is a top-level flag, not per-subcommand.** `run_cli` inserts it *before* the subcommand: `argv = ["reasons", "--db", db_path] + args` (~lines 18–21). So `main()` must register it on the main parser, and it's shared by every subcommand.
- **Every handler passes `**_backend_kwargs(args)`** to its `api.*` call — a shared helper not yet captured. Combined with `cmd_init`'s dual output ("Initialized RMS database: {db_path}" vs "Initialized PostgreSQL domain: {domain_id}"), this implies a global backend selector (SQLite vs PostgreSQL).
- **The enumeration is definitely incomplete.** Five handlers cannot fill 4,468 lines; there are certainly more `cmd_*` handlers and subcommands beyond line 150. The `_pkg_version` import (~line 12) also hints at a `--version` flag on the main parser.
- `reasons_lib/cli.py` is a one-line star-import shim (`from reasons.cli import *`); the CLI is defined once in `reasons/cli.py`, which is the only file needed for enumeration. Note that star-import excludes underscore helpers (`_backend_kwargs`, `_print_cascade`, `_warn_multi_premise`, `_print_restoration_hints`) unless `__all__` says otherwise.

## The blocker: the registration block wasn't captured — and the searches are false negatives

The observations are **insufficient to complete the enumeration**, and the pattern-search results must not be taken at face value:

- Searches for `add_parser`, `add_subparsers`, and `^def ` all returned `total_count: 0`. But `^def ` returning zero is provably wrong — `def cmd_init(args):` is visible in the captured head (~line 17), and a 4,468-line argparse CLI necessarily contains `add_subparsers` and many `add_parser` calls. These are tooling false negatives (likely a regex-anchoring/multiline or scope problem), **not** evidence that subparsers are absent.
- One zero is believable: `cli.main` genuinely doesn't appear, because the tests import `main` directly (`from reasons.cli import main`, ~line 9) and call bare `main()`.

What's missing, concretely:

1. **`main()` in `reasons/cli.py`** (somewhere in lines 151–4468, conventionally near the bottom): the top-level `ArgumentParser`, the global `--db`/backend flags, the `add_subparsers()` call, and every `add_parser("<name>")` first argument plus its wiring to a `cmd_*` handler. This *is* the enumeration target.
2. **`_backend_kwargs`** — which global flags every command consumes.
3. **`tests/test_cli.py` lines 101–1807** — the remaining test classes, i.e., the grep targets.
4. **Whether `reasons/cli.py` defines `__all__`** — determines what the `reasons_lib` shim actually re-exports.

## How to finish the enumeration

Cheapest routes first:

1. **Read `main()` directly** — open `reasons/cli.py` near the bottom, or re-grep with working tooling (`grep -n 'add_parser\|add_subparsers\|def main' reasons/cli.py`) and list each `add_parser` first argument. Handler-only grepping (`grep -n '^def cmd_'`) is a useful cross-check but isn't authoritative, since names can diverge from the `cmd_` convention and aliases may exist.
2. **Ask argparse at runtime** — the test harness already makes this trivial: `run_cli("--help")` patches argv, calls `main()`, and catches the resulting `SystemExit`, returning captured stdout. argparse's usage line prints the full choice set: `usage: reasons [--db DB] {init,add,add-justification,...} ...`. An invalid `run_cli("bogus")` produces the same list on stderr with exit code 2.

Then grep the tests against the list:

```bash
grep -oE 'run_cli\(\s*"[a-z-]+' tests/test_cli.py | sort | uniq -c
```

and diff against the `add_parser` names. Any subcommand with zero `run_cli` hits is an untested command — exactly the blind spot that grepping tests first would have hidden.

## Topics to Explore

- [function] `reasons/cli.py:main` — Entry point called by every test; almost certainly contains the top-level parser, global `--db` flag, the `add_subparsers()` call, and the `add_parser`/`set_defaults` wiring that maps command names to `cmd_*` handlers — the authoritative enumeration source.
- [function] `reasons/cli.py:_backend_kwargs` — Spread into every `api.*` call by each captured handler; reveals which global backend flags (`--db`, PostgreSQL options per `cmd_init`'s dual output) all subcommands share.
- [file] `tests/test_cli.py` — Only lines 1–100 of 1,807 were captured; the remaining test classes are the grep targets, and diffing them against the subparser list exposes untested commands.
- [general] `subparser-to-handler-wiring` — How `add_parser("add-justification")` connects to `cmd_add_justification` (e.g., `set_defaults(func=...)`), including aliases and any commands whose names diverge from the `cmd_` convention.
- [file] `reasons_lib/cli.py` — One-line star-import shim over `reasons.cli`; checking whether `reasons/cli.py` defines `__all__` determines what it re-exports (underscore helpers are excluded by default).

## Beliefs

- `cli-wraps-api` — Every `cmd_*` handler in `reasons/cli.py` delegates to a `reasons.api` function and formats the returned dict for terminal output; the CLI layer holds no business logic.
- `command-names-differ-from-handler-names` — Subcommands are registered with hyphenated names (`add-justification`) while their handlers use underscores (`cmd_add_justification`); the mapping exists only in the not-yet-captured subparser registration block.
- `tests-invoke-commands-as-string-literals` — `tests/test_cli.py` references commands exclusively as literal strings inside `run_cli(...)` calls, so a command rename breaks tests at runtime rather than at collection time.
- `db-is-top-level-flag` — `--db` is registered on the main parser before the subcommand (`run_cli` inserts it ahead of the command in argv, ~lines 18–21), so it applies to all subcommands.
- `pattern-searches-returned-false-negatives` — The zero-match results for `^def `, `add_parser`, and `add_subparsers` are tooling artifacts, disproven by the visible `def cmd_init` in the captured head; the subparser registry does exist somewhere in `reasons/cli.py` lines 151–4468.
