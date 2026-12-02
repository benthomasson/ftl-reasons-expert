---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Confirm Python version(s) supported (from `pyproject.toml`) since `_SubParsersAction.choices` behavior — including `add_parser` mutating the dict — is version-stable but private-ish.

## Python support and argparse private-ish behavior

`pyproject.toml:11` declares:

```toml
requires-python = ">=3.10"
```

So the package officially supports **Python 3.10 and newer**, with **no upper bound**. The build backend is `setuptools>=68.0` (`pyproject.toml:2`). The observations do **not** include classifiers, a CI matrix, or tox/nox configuration, so we can confirm the declared floor but not the complete set of actually tested Python versions.

For the argparse concern: CPython’s `add_subparsers()` returns an `argparse._SubParsersAction`. In CPython 3.10+ its `choices` attribute is backed by the same internal dict as `_name_parser_map`, and `add_parser()` mutates that dict. That means if someone captures `action.choices` before later `add_parser()` calls, they generally see the new entries afterward. This behavior is stable in CPython for the supported range, but `_SubParsersAction` / `_name_parser_map` are private-ish, and relying on the identity/alias of `.choices` is not a strong public contract.

This codebase does **not** currently appear to rely on that private-ish behavior directly:

- `find_subparsers_action_usage` found **0** matches for `_SubParsersAction`.
- `find_choices_usage` found **0** matches for `.choices`.
- The CLI uses the public `sub.add_parser(...)` API instead, e.g. `reasons/cli.py:3215`, `reasons/cli.py:3220`, `reasons/cli.py:3239`; the search reports 93 `add_parser` occurrences.

So: `pyproject.toml` says **Python >=3.10**. The relevant argparse mutation behavior is stable enough for CPython 3.10+ but private-ish. The current code only uses `add_parser`, not `_SubParsersAction.choices` / `_name_parser_map`, so there is no observed dependency on that private-ish behavior. If future code inspects `sub.choices`, it should be covered by tests across the declared Python range.

Missing from the observations: the bottom of `reasons/cli.py` where `add_subparsers()` is called, plus CI/classifier data that would confirm the actually tested Python versions.

## Topics to Explore

- [file] `pyproject.toml` — Confirm the declared Python floor, optional dependencies, and whether classifiers or upper bounds should be added.
- [function] `reasons/cli.py:main` — Locate `add_subparsers()` and verify how the subparser action is constructed and used.
- [general] `argparse-subparser-registry` — Decide whether to keep relying on `add_parser` only or maintain an explicit command registry for introspection.
- [general] `python-version-ci-matrix` — Confirm which Python versions are actually tested, since `pyproject.toml` only declares `>=3.10`.
- [file] `tests/test_cli.py` — Add a regression test if future code needs to inspect subcommand choices after parser construction.

## Beliefs

- `requires-python-declares-3-10-floor` — `pyproject.toml:11` declares `requires-python = ">=3.10"` with no upper bound.
- `codebase-does-not-directly-use-subparsers-action-choices` — Searches found no `_SubParsersAction` or `.choices` matches in the observed code.
- `cli-uses-public-add-parser-api` — CLI subcommands are registered via `sub.add_parser(...)`, with examples starting at `reasons/cli.py:3215`.
- `subparser-choices-alias-is-private-ish` — The `choices`/`_name_parser_map` mutation behavior is CPython argparse implementation detail, not a strong public contract.
- `observations-lack-tested-python-matrix` — The provided data does not show CI configuration or classifiers confirming tested Python versions.
