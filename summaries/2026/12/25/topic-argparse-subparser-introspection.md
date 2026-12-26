---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Evaluate `parser._subparsers._group_actions[0].choices` versus `parser._actions` stability across supported Python versions.

# `parser._subparsers._group_actions[0].choices` vs `parser._actions`

## TL;DR

Neither expression is a stable API — both reach into `argparse` internals that CPython documents nowhere and reserves the right to change in any minor release. Between the two, `parser._actions` (scanned, never indexed) is the lesser evil: it touches one private attribute instead of a three-layer private chain with a hard-coded index. But the right answer for this repo is **neither**, because `reasons/cli.py:3403` already holds the stable reference: `sub = parser.add_subparsers(dest="command")`. The return value of `add_subparsers()` *is* the subparsers action, and `sub.choices` gives you the exact same dict both private idioms dig for.

## First: what the repo actually does (and doesn't do)

Nothing in this codebase currently uses either private attribute. The grep results are substring false positives:

- The `_subparsers` hits at `reasons/cli.py:3403` and `tests/test_hf_default_org.py:230` are just the **public** `add_subparsers(dest="command")` calls — the pattern `_subparsers` matches inside the method name `add_subparsers`.
- The `_actions` hits at `tests/test_api.py:1446` and `tests/test_api.py:1513` (`test_different_actions_dont_stale_each_other`, `test_different_actions_independent`) are about the RMS domain concept of actions on nodes — unrelated to argparse.
- `argparse._SubParsersAction`: zero matches. `sys.version_info` guards: zero matches.

So this evaluation is prospective — it becomes relevant the moment someone adds shell completion, a command-listing feature, or a test that pins the CLI surface.

## The two idioms, mechanically

### `parser._subparsers._group_actions[0].choices`

This chains three private assumptions:

1. `parser._subparsers` is `None` until `add_subparsers()` runs (set in the constructor), so the expression raises `AttributeError` on `None` if evaluated before registration.
2. Once populated, what it holds is undocumented — an internal group-style container whose `_group_actions` list carries the `_SubParsersAction` in current CPython. Its shape has never been specified and is sensitive to internal wiring (the group machinery exists to support the `title=`/`description=` kwargs).
3. `[0]` hard-codes "the subparsers action is the first — and only — member of that container."

Each link can break independently, and breakage is a runtime `AttributeError`/`TypeError`/`IndexError`. In a CLI, that's a user-facing crash.

### `parser._actions`

- A flat, registration-ordered list of every action on that parser: `-h/--help` first (given the default `add_help=True`), the `_SubParsersAction` appended exactly where `add_subparsers()` was called, one entry per user `add_argument`.
- It does **not** include actions inside subparsers — each subcommand is its own `ArgumentParser` with its own `_actions`.
- Structurally identical across CPython 3.10–3.13, and it's the structure argparse's own formatters walk, so it's de-facto load-bearing.

To get the subcommand dict from it you must *find* the action. Indexing (`_actions[1]`) is a landmine in this repo: `add_subparsers()` sits at line 3403 of a 4,468-line module whose command handlers read `args.db`, `args.pg`, etc. (`_backend_kwargs(args)` in `cmd_init`), so backend options are likely registered on the parent parser *before* the subparsers — the index is unknowable without reading that section and silently shifts whenever someone adds an option above line 3403. Scanning is the robust form, and it's the pattern battle-tested completion libraries (argcomplete-style) use:

```python
import argparse

def find_subparsers_action(parser):
    for action in parser._actions:
        if isinstance(action, argparse._SubParsersAction):   # one private symbol
            return action
        # or duck-typed without importing the private class:
        # if action.nargs == argparse.PARSER

choices = find_subparsers_action(parser).choices   # {name: ArgumentParser}
```

### Side by side

| | `_subparsers._group_actions[0].choices` | `_actions` + scan |
|---|---|---|
| Private layers | 3 + hard-coded index | 1 (+ private class or duck check) |
| Fails when | subparsers not yet added; container shape differs; index shifts | only if there are no subparsers to find |
| CPython 3.10–3.13 | happens to resolve for the bare `dest=`-only calls used here — an accident of implementation, not a contract | works, also without contract |
| Yields | the name→parser dict | the *same* dict, plus every other action if needed |
| Survives registration reordering | no (`[0]`) | yes |
| Covers subparser-internal options | no — you must recurse into each `choices` value | same |

Both routes deliver the identical object: the subparsers action's `choices` is the same dict as its internal `_name_parser_map`, mapping each registered name (aliases included) to a sub-`ArgumentParser`. The difference is purely how many undocumented rungs you climb to reach it.

## "Supported versions" is the real risk multiplier

- `pyproject.toml` floors at `requires-python = ">=3.10"` — **open-ended** — and the core package has `dependencies = []`, so the argparse you get is exactly the interpreter's argparse; nothing pins or patches it.
- CI (`.github/workflows/tests.yml:14`) exercises exactly 3.10/3.11/3.12/3.13 via `uv python install`. Within that window these internals didn't change, so an introspection helper would pass CI today.
- But 3.14+ is *supported yet untested*, and argparse has been under active development again in recent CPython releases. That's precisely where private-attribute drift surfaces as an out-of-band `AttributeError`.
- There are no `version_info` guards anywhere in the repo, so nothing would shim or detect a break — it would just crash at runtime.

## What I'd actually do here

1. **Registration-time bookkeeping (fully public).** `reasons/cli.py` already enumerates every command when it calls `sub.add_parser(...)`; build the canonical list/dict at that point. Zero introspection, version-proof, and reusable for help text, completion, and tests.
2. **Use the reference you already hold.** `sub` at `reasons/cli.py:3403` (and the mirror at `tests/test_hf_default_org.py:230`) is the subparsers action; `sub.choices` is the mapping. It's one attribute on a publicly-returned object instead of a three-layer private chain.
3. **If you must introspect an arbitrary parser:** the `_actions` scan above, wrapped in a helper, with a test pinning `sorted(sub.choices)` across the whole CI matrix. If anyone ever writes `_group_actions[0]`, guard every link and pin it with tests too.

One extra caution: `tests/test_hf_default_org.py:230` builds a *mirror* of the CLI parser. If introspection is meant to power a command-surface test, assert against the real parser built in `reasons/cli.py`, or the two constructions can drift.

## What the observations don't show

- The parser-construction code around `reasons/cli.py:3403` (only lines 1–200 were returned): we can't see `ArgumentParser(...)` kwargs (`add_help`?) or how many options are registered before `add_subparsers()`. That determines whether *any* positional indexing into `_actions` could be stable.
- The `sub.add_parser(...)` call sites and whether `aliases=` are used — aliases appear as extra keys in `choices`, which matters for any command-counting validation.
- The purpose the introspection would serve (completion, docs, test assertions) — the right design depends on it.

## Topics to Explore

- [function] `reasons/cli.py:main` — Console entry point per `[project.scripts]` (`reasons = "reasons.cli:main"`); read how the parser is assembled before `add_subparsers()` at line 3403 — global option count and `add_help` decide whether any `_actions` index could ever be stable.
- [file] `.github/workflows/tests.yml` — The 3.10–3.13 matrix at line 14; consider adding 3.14 since `requires-python = ">=3.10"` leaves future interpreters supported-but-untested.
- [file] `tests/test_hf_default_org.py` — Mirrors CLI parser construction at line 230; decide whether command-surface assertions should target the real `reasons/cli.py` parser to prevent drift.
- [general] `argparse-internals-stability` — How argparse has evolved in recent CPython releases and how completion libraries (argcomplete, shtab) defensively locate subparsers.
- [general] `cli-command-registry` — Designing a registration-time command registry in `reasons/cli.py` so completion, help, and tests never need argparse introspection at all.

## Beliefs

- `cli-holds-subparsers-reference` — Both `add_subparsers(dest="command")` call sites (`reasons/cli.py:3403`, `tests/test_hf_default_org.py:230`) bind the returned subparsers action to `sub`, making the command→parser mapping reachable as `sub.choices` without any private-attribute chain.
- `repo-avoids-argparse-internals` — No code in the repo reads `parser._subparsers`, `parser._actions`, or `argparse._SubParsersAction` (all grep hits are substring matches on `add_subparsers` or unrelated test names in `tests/test_api.py`), and there are no `sys.version_info` guards anywhere.
- `supported-versions-exceed-tested-versions` — `pyproject.toml` sets `requires-python = ">=3.10"` (open-ended) while `.github/workflows/tests.yml:14` tests only 3.10–3.13, so future CPython argparse changes fall outside CI coverage.
- `actions-list-flat-registration-ordered` — In CPython 3.10–3.13, `parser._actions` is a flat, registration-ordered list per parser: `-h/--help` first (default `add_help=True`), the subparsers action at the position where `add_subparsers()` was called, and no actions from inside subparsers.
- `subparsers-attr-none-before-add-subparsers` — `parser._subparsers` is `None` until `add_subparsers()` runs, so `parser._subparsers._group_actions[0].choices` raises unless evaluated after subparser registration.
