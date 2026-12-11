---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Decide whether library-style deprecations in this repo should use `FutureWarning` (visible by default) instead of `DeprecationWarning`

## Decision

For **library-style deprecations that are meant to be seen by normal users**, yes: prefer `FutureWarning` over `DeprecationWarning` in this repo. `FutureWarning` is visible by default, while `DeprecationWarning` is ignored by default outside `__main__` and special tooling contexts.

That said, this should be a **policy**, not a blanket replacement:

- Use `FutureWarning` for public API deprecations, backwards-compat shims, deprecated arguments, and aliases that end users are expected to see.
- Use `DeprecationWarning` for internal APIs or deprecations aimed specifically at Python developers who are expected to run tests with warnings enabled.
- For CLI-only deprecations, `FutureWarning` is not a substitute for clear `--help` text or CLI stderr messaging.

## Evidence from the repo

The observed repo currently emits **neither** warning category:

- `find_warning_classes` searched for `DeprecationWarning|FutureWarning` and found **0 matches**.
- `find_warnings_warn_calls` searched for `warnings.warn|warn(` and found **0 matches**.

So there is no existing `warnings.warn(..., DeprecationWarning)` to convert. This is a policy decision before adding warnings.

The only observed “deprecated” text is not Python warning machinery:

- `reasons/api.py:4735` contains `'deprecated'` inside a string list: `'outdated', 'deprecated', 'fragile', ...`. That is vocabulary/data, not a warning.
- `reasons/cli.py:3402` marks `--domain-id` as a “deprecated alias” in argparse help text.
- `reasons/cli.py:4300` marks the `research` subcommand as an alias for `repair` and “deprecated” in help text.

The strongest candidate for a library-style deprecation is the backwards-compat shim:

- `reasons_lib/__init__.py` is a 3-line module whose docstring says: `"Backwards-compatibility shim — use import reasons instead."`
- It currently does `from reasons import *` with no runtime warning.

`pyproject.toml` shows this is both a library and a CLI package:

- `name = "ftl-reasons"`
- `packages = ["reasons", "reasons_lib"]`
- console scripts include `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`

Because `reasons_lib` is explicitly packaged for backwards compatibility, deprecating it is exactly the kind of case where `FutureWarning` is appropriate if the project wants normal users to see the notice.

## Recommended implementation pattern

If adding a deprecation warning to a public API:

```python
import warnings

warnings.warn(
    "reasons_lib is deprecated; use 'import reasons' instead",
    FutureWarning,
    stacklevel=2,
)
```

Use `stacklevel=2` so the warning points at the caller, not at the library implementation. For a module-level shim warning, place it in `reasons_lib/__init__.py` and choose `stacklevel` so the import site is reported.

For CLI aliases such as `reasons/cli.py:3402` and `reasons/cli.py:4300`, the existing help text is appropriate. If runtime warning is desired for deprecated CLI flags/subcommands, it should be deliberate and tested; `FutureWarning` is not automatically the right mechanism for argparse UX.

## What is missing

The observations are insufficient to decide **which specific public APIs** should be deprecated. There is:

- no existing `warnings.warn` call,
- no test coverage for warning categories or filters,
- no documented deprecation policy,
- no deprecation timeline or versioning policy,
- no list of public API surfaces that are considered deprecated.

So the decision is: **adopt `FutureWarning` for user-visible library deprecations, especially the `reasons_lib` shim, but do not mechanically replace `DeprecationWarning` everywhere without defining the audience.**

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The backwards-compat shim is the clearest place to test whether a module-level `FutureWarning` is appropriate and how noisy it is.
- [function] `reasons/cli.py:main` — The CLI entry point declared in `pyproject.toml`; useful for deciding whether deprecated aliases need runtime warnings or only help text.
- [file] `reasons/api.py` — The functional Python API is the likely surface for public-function deprecations and `stacklevel=2` warning placement.
- [general] `deprecation-policy` — The repo needs a written rule for when to use `FutureWarning` vs `DeprecationWarning`, including timelines and version removal targets.
- [file] `tests/conftest.py` — Existing shared test setup is where warning filters and tests for warning behavior would likely be added.

## Beliefs

- `no-warning-emissions` — The observed codebase contains no `warnings.warn` calls and no `DeprecationWarning` or `FutureWarning` references.
- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py` is a three-line shim that star-imports from `reasons` and documents using `import reasons` instead.
- `cli-has-deprecated-aliases` — `reasons/cli.py` marks `--domain-id` at line 3402 and the `research` subcommand at line 4300 as deprecated only in help text.
- `api-deprecation-mention-is-not-warning` — `reasons/api.py:4735` contains the word “deprecated” only inside a string list, not as a warning call.
- `project-exposes-library-and-cli` — `pyproject.toml` declares both `reasons` and `reasons_lib` packages and console scripts including `reasons` and `reasons-mcp`.
