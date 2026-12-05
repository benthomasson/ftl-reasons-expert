---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Decide whether to remove immediately, warn in release notes, or keep a deprecation window.

## Recommendation

**Keep a deprecation window; do not remove immediately.** A release-notes warning alone is not enough for these surfaces because they are public API/CLI contracts and are currently silent at runtime.

The current state looks like **soft deprecation**: help text labels two CLI aliases as deprecated, but there is no documented deprecation policy, no changelog entry, and no runtime warning.

| Surface | Evidence | Decision |
|---|---|---|
| Deprecated CLI flag alias | `reasons/cli.py:3211` says `"(deprecated alias for --domain-id)"` | Keep deprecation window; add runtime warning + changelog |
| `research` command alias | `reasons/cli.py:4027` says `"Alias for 'repair' (deprecated)"` | Keep deprecation window; add runtime warning + changelog |
| `reasons_lib` compatibility package | `reasons_lib/__init__.py:1` is a backwards-compatibility shim; `pyproject.toml` packages `reasons_lib` | Keep; warn/document; remove only at a major/breaking boundary |
| `reasons/api.py:4351` match | Contains the word `deprecated` in a metadata vocabulary list, not an actual deprecation marker | No deprecation action without verifying context |

## Why not remove immediately

These are not safe-to-delete internal symbols:

- `pyproject.toml` exposes `reasons = "reasons.cli:main"`, so the CLI aliases in `reasons/cli.py` are public entry-point behavior.
- `pyproject.toml` also packages `reasons_lib`, and `reasons_lib/__init__.py` explicitly exists as a backwards-compatibility shim. That is an external import path even if `find_reasons_lib_usage` found no internal references.
- `find_reasons_lib_usage` only proves there are **no in-repo content matches** for `reasons_lib`. It does not prove external users are not importing it.

Removing immediately would be a breaking change with no recorded migration window.

## Why release-notes-only is also insufficient

The observations show:

- `find_deprecation_docs` found **0** matches.
- `CHANGELOG.md` has no `Deprecated` section and no mention of the two CLI aliases.
- `find_runtime_warnings` found **0** matches for `warnings.warn`, `DeprecationWarning`, or `FutureWarning`.

So today users only learn about deprecation if they inspect CLI help text for those specific commands. That is not a real deprecation lifecycle. A release note alone would be the first explicit warning for surfaces that may have been used silently for many versions.

There is also a documentation/versioning gap: `pyproject.toml` says version `0.59.0`, while `CHANGELOG.md` stops at `0.18.0`. We cannot tell from these observations when the aliases were deprecated or whether a deprecation window has already elapsed.

## Suggested action

For `reasons/cli.py:3211` and `reasons/cli.py:4027`:

1. Keep the aliases working.
2. Emit a runtime CLI warning when the deprecated alias is used.
3. Add `CHANGELOG.md` entries under `Deprecated` with the replacement:
   - flag alias → `--domain-id`
   - `research` → `repair`
4. State a removal version or policy, e.g. “remove no earlier than the next major release.”
5. Keep the aliases until that window has passed.

For `reasons_lib/__init__.py`:

- Keep the shim.
- Add a documented deprecation warning or changelog note.
- Remove only on a deliberate breaking-release boundary.

For `reasons/api.py:4351`:

- Treat this as a likely false positive until the surrounding code confirms it is an actual deprecation mechanism.

## What’s missing

To make a fully evidence-based removal decision, we would still need:

- The exact deprecated flag name around `reasons/cli.py:3211`.
- The surrounding parser code to see whether the aliases are hidden or tested.
- `CHANGELOG.md` history between `0.18.0` and `0.59.0`.
- Any deprecation policy or semver commitment.
- External usage data or downstream consumer checks.
- Tests covering the deprecated aliases.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect parser construction around lines 3211 and 4027 to identify the exact alias names, destinations, and whether warnings are feasible.
- [file] `CHANGELOG.md` — Reconcile the stale changelog with `pyproject.toml` version `0.59.0` and add a `Deprecated` section.
- [file] `reasons_lib/__init__.py` — Decide how and when to warn on the backwards-compatibility import path.
- [general] `deprecation-policy` — Define the project’s deprecation lifecycle: warning mechanism, changelog format, minimum window, and removal boundary.
- [general] `external-consumer-usage` — Check PyPI/downstream/telemetry evidence before removing public CLI aliases or the `reasons_lib` package.

## Beliefs

- `reasons-cli-has-deprecated-aliases` — `reasons/cli.py` defines a deprecated `--domain-id` alias at line 3211 and a deprecated `research` alias for `repair` at line 4027.
- `deprecation-runtime-warnings-are-absent` — The codebase has no `warnings.warn`, `DeprecationWarning`, or `FutureWarning` matches, so deprecated CLI aliases are currently silent at runtime.
- `reasons-lib-is-packaged-backwards-compatibility-shim` — `pyproject.toml` packages `reasons_lib`, and `reasons_lib/__init__.py` re-exports `reasons` as a compatibility shim.
- `deprecation-documentation-is-absent` — `find_deprecation_docs` found zero matches and `CHANGELOG.md` contains no `Deprecated` entries for the CLI aliases.
- `reasons-api-deprecated-match-is-vocabulary` — `reasons/api.py:4351` contains the word `deprecated` in a metadata vocabulary list, not an actual deprecation declaration.
