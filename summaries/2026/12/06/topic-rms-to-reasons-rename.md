---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: The 0.3.0 rename in `CHANGELOG.md` is the causal origin of the shim; its release notes may hint at compatibility windows.

## Explanation

The observations support a plausible causal chain, but they do **not** contain the actual rename sentence or a stated compatibility window. The strongest evidence is:

- `CHANGELOG.md:106` is the only `0.3.0` match: `## [0.3.0] - 2026-03-23`.
- Within the changelog search for `shim|compat|deprecat|rename|reasons_lib|reasons.`, the only hit in `CHANGELOG.md` is `CHANGELOG.md:136`: `- Python API layer (\`reasons_lib.api\`) returning dicts for CLI and tool-call consumers`.

That line ties the old `reasons_lib` namespace to the `0.3.0` release notes, but because we do not see the full release-note text around lines 106–136, we cannot verify from the snippet alone whether `0.3.0` explicitly introduced, renamed, deprecated, or merely documented `reasons_lib.api`.

What is clear is the current compatibility design:

- `reasons_lib/__init__.py:1` says: `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
- `reasons_lib/__init__.py:2` re-exports the canonical package: `from reasons import *`
- Individual modules follow the same pattern, e.g. `reasons_lib/api.py:1` says use `from reasons.api`, `reasons_lib/ask.py:1` says use `from reasons.ask`, and so on across the `reasons_lib/*.py` files.
- `pyproject.toml` still packages both namespaces in `[tool.setuptools] packages = ["reasons", "reasons_lib"]`.
- `CLAUDE.md:24` describes `reasons/` as importable as `import reasons` and “also aliased as reasons_lib for backwards compat”; `CLAUDE.md:35` calls `reasons_lib/` a “backwards-compat shim — re-exports from reasons/”.

So the intended architecture is: `reasons` is canonical, while `reasons_lib` remains an import-compatible façade for older consumers. The codebase itself does not appear to depend on the shim: the `reasons_lib` usage search returned `total_count: 0`, so the shim is primarily for external callers.

On compatibility windows: the observations do **not** show explicit deprecation/removal language such as “will be removed in 0.4.0” or “deprecated since 0.3.0.” `CHANGELOG.md:136` is a hint that the old namespace existed around `0.3.0`, but the actual window is not verifiable without the full `0.3.0` section and later changelog entries. Since `pyproject.toml` declares version `0.59.0` and still ships `reasons_lib`, the shim has survived through that release if the rename occurred at `0.3.0`. Missing evidence includes the full changelog text around lines 106–136, later removal/deprecation notes, and the commit/tag diff for `0.3.0`.

## Topics to Explore

- [file] `CHANGELOG.md` — Read the full `0.3.0` section around lines 106–136 and later releases for explicit rename, deprecation, or removal language.
- [diff] `0.3.0` — Inspect the tag/commit diff to verify when `reasons` replaced `reasons_lib` and when the shim files were introduced.
- [file] `reasons_lib/__init__.py` — Confirm whether the shim only re-exports or also emits warnings that signal a compatibility window.
- [file] `pyproject.toml` — Verify that both `reasons` and `reasons_lib` are published and check package metadata for shim status.
- [general] `external-reasons_lib-consumers` — Search downstream projects or docs for `reasons_lib` imports to estimate who still depends on the compatibility alias.

## Beliefs

- `0-3-0-changelog-contains-only-reasons-lib-changelog-mention` — The only observed `reasons_lib` mention in `CHANGELOG.md` is at line 136 within the `0.3.0` release section.
- `reasons-lib-shim-re-exports-from-reasons` — `reasons_lib/__init__.py:2` executes `from reasons import *`, making `reasons_lib` a re-export shim for `reasons`.
- `pyproject-publishes-both-reasons-and-reasons-lib` — `pyproject.toml`’s `[tool.setuptools] packages` list contains both `"reasons"` and `"reasons_lib"`.
- `internal-code-does-not-import-reasons-lib` — The observed `reasons_lib` usage search returned `total_count: 0`, so internal code does not rely on the shim.
- `current-release-still-ships-reasons-lib-shim` — `pyproject.toml` declares version `0.59.0` while still packaging `reasons_lib`.
