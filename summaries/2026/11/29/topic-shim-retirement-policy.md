---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Whether `reasons_lib` is scheduled for removal in a future version, which would make a guard-then-delete sequence concrete

# Is `reasons_lib` Scheduled for Removal?

**Short answer: No — not based on the observations provided. `reasons_lib` is presented as a permanent backwards-compatibility shim, not as a deprecated package with a scheduled removal.** That means a "guard-then-delete" plan is *not* concretely grounded in anything in this codebase yet.

## What the evidence shows

### 1. `reasons_lib` is a passive re-export shim, not a deprecated module
`reasons_lib/__init__.py` (all 3 lines):
```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```
There is no `DeprecationWarning`, no `FutureWarning`, and no `warnings.warn(...)` call. `find_warning_emissions` returned **0 matches across the codebase**. So importing `reasons_lib` produces no runtime signal that it is on its way out.

### 2. No deprecation or removal language applies to `reasons_lib`
The `find_deprecation_or_removal_language_in_python` results all point at unrelated places:
- `reasons/api.py:4349` and `:4357` — entries in a word-list (dedup similarity vocabulary: "deprecated", "legacy", etc.).
- `reasons/cli.py:3211` — `"deprecated alias for --domain-id"` (a CLI flag, not `reasons_lib`).
- `reasons/cli.py:4027` — `"Alias for 'repair' (deprecated)"` (a subcommand, not `reasons_lib`).
- Test files — legacy JSON fixtures and removal-behavior tests for the TMS engine, not the shim.

None of these touch `reasons_lib`.

### 3. Documentation treats it as “backwards compat,” not “deprecated”
From `CLAUDE.md`:
- Line 24: `reasons/ # importable as \`import reasons\` (also aliased as reasons_lib for backwards compat)`
- Line 35: `reasons_lib/ # backwards-compat shim — re-exports from reasons/`

The word is "backwards compat," not "deprecated." The `CHANGELOG.md` line 136 reference (`reasons_lib.api` returning dicts, in **v0.1.0**) is historical context, not a removal notice.

### 4. It is actively shipped
`pyproject.toml`:
```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```
Both packages are installed together, so `reasons_lib` is still part of the public distribution surface.

### 5. Nothing in the repo imports it
`find_reasons_lib_references` returned **0 matches**. This is consistent with it being a purely external-compatibility layer: no first-party module depends on it, but outside callers (`import reasons_lib` in old user code or `reasons_lib.api` per the v0.1.0 changelog note) might.

## What a concrete guard-then-delete sequence would require

Because none of the above is present, the sequence has no trigger today. Making it concrete would need at least one of:

1. A `DeprecationWarning` (or `FutureWarning`) emitted from `reasons_lib/__init__.py` on import.
2. A `CHANGELOG.md` entry such as “`reasons_lib` deprecated, will be removed in 0.X.0.”
3. A stated deprecation policy (not present in the docs surfaced here).
4. A removal of `reasons_lib` from `pyproject.toml`'s `packages` list in a follow-up release.

Absent those, deleting `reasons_lib` would be a silent break of the documented “backwards compat” contract in `CLAUDE.md`, and there is no deprecation window in evidence.

## Caveats / what’s missing

- No `README.md` content was returned — it might contain a roadmap or deprecation section.
- No contributor/PR history was queried to see if a removal PR has been opened.
- `pyproject.toml` declares `version = "0.58.0"` but `CHANGELOG.md` only goes to `0.18.0`. That gap means recent releases are undocumented here; a removal notice could plausibly live in an un-surfaced section — but nothing in the provided slice suggests one exists.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire shim; confirm it stays a no-op re-export and watch for any added warning call
- [file] `pyproject.toml` — `packages` list is where `reasons_lib` would be dropped to actually stop shipping the shim
- [file] `CLAUDE.md` — Documents the “backwards compat” contract that any removal would have to update
- [general] `deprecation-policy` — Whether the project has a stated policy (e.g., N-version warning window) that a guard-then-delete plan could anchor to
- [general] `version-discrepancy` — `pyproject.toml` says 0.58.0 while `CHANGELOG.md` stops at 0.18.0; recent release notes may hold a removal notice

## Beliefs

- `reasons-lib-is-a-passive-alias` — `reasons_lib/__init__.py` does `from reasons import *` with no warning or version gate
- `reasons-lib-not-marked-deprecated-in-repo` — No `DeprecationWarning`, `FutureWarning`, or `warnings.warn` call exists anywhere in the codebase
- `reasons-lib-has-no-internal-callers` — `find_reasons_lib_references` returns 0 matches, so only external users can import it
- `reasons-lib-is-shipped-by-setuptools` — `pyproject.toml` `packages = ["reasons", "reasons_lib"]` installs both packages together
- `reasons-lib-requires-reasons` — The shim only functions because `reasons/__init__.py` exports the `Justification`, `Node`, and `Nogood` dataclasses (and any other public symbols) that `from reasons import *` pulls in
