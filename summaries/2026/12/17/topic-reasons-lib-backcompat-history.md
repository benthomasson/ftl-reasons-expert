---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Explore when the `reasons_lib` shim was introduced and whether compatibility is promised beyond `reasons_lib.api`.

## Explanation

The observations do **not** establish when `reasons_lib` was introduced. The only changelog hit for `reasons_lib|shim|compat` is `CHANGELOG.md:136`, which mentions:

> Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers

That line does not include the enclosing version/date heading, and the changelog contains no explicit “shim introduced” entry. Determining introduction would require git history/blame or surrounding changelog context not present here.

The shim itself is visible in the package layout:

- `pyproject.toml:31` includes both packages: `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib/__init__.py:1` does `from reasons import *`.
- `reasons_lib/api.py:1` does `from reasons.api import *`.

So technically, the observed shim provides top-level re-exports from `reasons` and a dedicated `reasons_lib.api` re-export from `reasons.api`.

Compatibility promises beyond `reasons_lib.api` are **not clearly documented**. Internal repo docs describe the package as a backwards-compat alias:

- `CLAUDE.md:24`: `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat.”
- `CLAUDE.md:35`: `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/”.

However, public-facing docs do not show a broader promise:

- `README.md` has no matches for `reasons_lib` or `shim`; the only `compat` hits are unrelated (`README.md:187`, `README.md:196`).
- The changelog mentions only `reasons_lib.api` at `CHANGELOG.md:136`.
- Search for `compat|backward|shim|deprecated|alias` inside `reasons_lib` returns zero matches, so the shim files themselves contain no deprecation or compatibility policy markers.

Conclusion: the code works as a wildcard re-export shim, and internal docs call it backwards-compatible, but the observations do **not** show a public compatibility guarantee for arbitrary `reasons_lib.*` paths beyond `reasons_lib.api`. Treat the top-level alias as supported-by-code but not clearly promised-by-documentation unless additional release/API docs confirm it.

## Topics to Explore

- [file] `CHANGELOG.md` — Read around line 136 to identify the enclosing version/date heading and whether the shim is introduced there.
- [general] `git-history-reasons-lib` — Run git log/blame on `reasons_lib/__init__.py` and `reasons_lib/api.py` to find the introduction commit and release tag.
- [file] `reasons_lib/__init__.py` — Inspect the full file for `__all__`, deprecation warnings, or explicit compatibility comments.
- [file] `README.md` — Check the public API documentation to confirm whether `import reasons_lib` is advertised anywhere.
- [general] `compatibility-tests` — Search the test suite for `reasons_lib` imports to see which compatibility paths are exercised.

## Beliefs

- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py:1` uses `from reasons import *`, making top-level `reasons` names available through `reasons_lib`.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py:1` uses `from reasons.api import *`, forwarding the `reasons.api` module.
- `changelog-only-mentions-reasons-lib-api` — The changelog search for `reasons_lib|shim|compat` has exactly one hit, `CHANGELOG.md:136`, referring to `reasons_lib.api`.
- `readme-does-not-document-reasons-lib` — `README.md` has no `reasons_lib` or `shim` matches; only unrelated `-compatible` text appears at lines 187 and 196.
- `reasons-lib-files-have-no-compat-markers` — Search for `compat|backward|shim|deprecated|alias` inside `reasons_lib` returns zero matches.
