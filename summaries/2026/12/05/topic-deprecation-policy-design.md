---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Decide the deprecation window, version-bump signaling given `version = "0.58.0"`, and whether to add `typing_extensions` as the project's first runtime dependency.

## Decision summary

The observations are internally inconsistent on versioning: the question says `version = "0.58.0"`, but `pyproject.toml:6` says `version = "0.59.0"`, while `CHANGELOG.md:5` only goes up to `[0.18.0] - 2026-04-25`. That mismatch is itself the first release-signaling issue to fix.

For the `0.58.0` baseline in the question, I would decide:

| Question | Decision |
|---|---|
| Deprecation window | Warn first in `0.59.0`; keep the deprecated behavior through `0.60.0`; remove no earlier than `0.61.0`. If `0.59.0` already shipped without a warning, start the window at `0.60.0` and remove no earlier than `0.62.0`. |
| Version bump | `0.58.0 -> 0.59.0` is a minor bump for adding deprecation warnings while preserving behavior. Removal is a breaking change in `0.x`, so bump minor again at removal time, e.g. `0.60.0 -> 0.61.0`. |
| `typing_extensions` | Do not add it as the first runtime dependency. There is no current use, Python is `>=3.10`, and stdlib `warnings` is enough for deprecation signaling. |

## Why this window

`CONTRIBUTING.md` only documents setup, tests, and PR flow; it does not define a support or deprecation policy. So this cannot be derived from the repo as-is; it is a maintainer policy decision.

Given the existing code, the safest practical default is a **two-minor-release deprecation window starting from the first visible warning**. The CLI already has deprecated aliases in help text:

- `reasons/cli.py:3211`: `help="(deprecated alias for --domain-id)"`
- `reasons/cli.py:4027`: `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")`

But `grep_warning_signals` found zero matches for `warnings.warn`, `DeprecationWarning`, or `FutureWarning`. That means the deprecation is currently passive: users only see it if they read `--help`. I would not count silent help-text deprecation as a real deprecation window. Start the window when the runtime warning is emitted.

For CLI deprecations, prefer a visible warning such as `FutureWarning` or an explicit stderr message. `DeprecationWarning` is usually hidden by default and is better for Python library APIs. If you later deprecate Python APIs, use `warnings.warn(..., DeprecationWarning, stacklevel=2)`.

## Version-bump signaling

Adding a warning while keeping the alias/command working is backward compatible, so the next minor release is appropriate:

- `0.58.0 -> 0.59.0`: add warning and changelog entry under `### Deprecated`.
- `0.59.0 -> 0.61.0` or later: remove the alias/command and document under `### Removed` / `### Changed`.

Because the project is still `0.x`, a removal can be signaled with another minor bump rather than requiring `1.0.0`. The changelog should be updated explicitly; currently `pyproject.toml:6` says `0.59.0` but `CHANGELOG.md:5` starts at `0.18.0`, so the release signaling is already stale.

Also note `reasons/api.py:4351` is not a deprecation mechanism—it is just a metadata keyword list containing the word `"deprecated"`.

## `typing_extensions`

Do not add `typing_extensions` as the project’s first runtime dependency for this work.

Evidence:

- `grep_typing_extensions` returns zero matches.
- `pyproject.toml:10` declares `requires-python = ">=3.10"`.
- `pyproject.toml:11` has `dependencies = []`, so the project currently has zero mandatory runtime dependencies.
- Deprecation warnings can be emitted with stdlib `warnings`; no backport is needed.
- The deprecated items observed are CLI aliases, not type-annotation-only deprecations.

If you later want PEP 702-style `@deprecated` decorators for type checkers, then `typing_extensions` may be justified, but that is a separate decision. For the current CLI deprecation work, adding it would be unnecessary dependency and packaging surface.

## Topics to Explore

- [file] `pyproject.toml` — Confirm the real current version, Python floor, and whether `dependencies = []` is an intentional zero-runtime-dependency policy.
- [function] `reasons/cli.py:main` — Locate where deprecated aliases are parsed so warnings can be emitted once, with `stacklevel`/stderr behavior that users actually see.
- [file] `CHANGELOG.md` — Reconcile the changelog’s `0.18.0` head with the `pyproject.toml` `0.59.0` version and add `### Deprecated`/`### Removed` entries when appropriate.
- [general] `release-versioning-policy` — Decide whether the project follows SemVer-like `0.x` rules and whether deprecation windows are release-based, time-based, or both.
- [general] `deprecation-warning-implementation` — Choose whether CLI warnings use `FutureWarning`, explicit stderr output, or both, and whether Python API deprecations use `DeprecationWarning`.

## Beliefs

- `pyproject-version-is-0-59-0` — `pyproject.toml` declares the project version as `0.59.0`.
- `runtime-dependencies-are-empty` — `[project].dependencies` in `pyproject.toml` is `[]`.
- `typing-extensions-is-not-referenced` — A grep for `typing_extensions` returns zero matches in the observed codebase.
- `deprecation-warnings-are-not-implemented` — A grep for `warnings.warn`, `DeprecationWarning`, or `FutureWarning` returns zero matches.
- `deprecated-cli-aliases-exist` — `--domain-id` and `research` are marked deprecated in `reasons/cli.py` help text, but only passively.
- `changelog-latest-is-0-18-0` — `CHANGELOG.md` latest visible heading is `[0.18.0] - 2026-04-25`, not `0.58.0` or `0.59.0`.
