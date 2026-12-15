---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Search issues, PRs, docs, and release notes for `reasons_lib`, `deprecat`, and `shim`, since the CHANGELOG has no removal plan.

## What the local search shows

The supplied data is a local code/docs grep, not a live issue/PR/release-note search. Within that data:

### 1. `reasons_lib` is still shipped as a backwards-compatibility shim

- `pyproject.toml` still packages both packages under `[tool.setuptools]`: `packages = ["reasons", "reasons_lib"]`.
- `reasons_lib/__init__.py:1` describes itself as: `"Backwards-compatibility shim — use import reasons instead."`
- `reasons_lib/__init__.py:2` re-exports with `from reasons import *`.
- There is a broad module-by-module shim set, e.g. `reasons_lib/api.py:1`, `reasons_lib/ask.py:1`, `reasons_lib/cli.py:1`, `reasons_lib/network.py:1`, and `reasons_lib/report_belief.py:1`. Each visible line 1 docstring says to import from the corresponding `reasons.*` module instead.

This is not a hidden internal alias. It is installed as a separate package and will continue to work for external consumers unless removed from `pyproject.toml` and the shim files are deleted.

### 2. Internal Python code does not reference `reasons_lib`

`grep_reasons_lib_py` returned **0 matches** for `reasons_lib` in Python files. That suggests the project’s own Python code has already migrated to `reasons` and does not depend on the shim internally.

That does **not** prove external users do not import it. It only shows the repository itself does not reference it.

### 3. User-facing docs barely mention it

`grep_reasons_lib_docs` found only three matches:

- `CHANGELOG.md:136` — under 0.1.0: “Python API layer (`reasons_lib.api`) returning dicts…”
- `CLAUDE.md:24` — “`reasons/` … also aliased as `reasons_lib` for backwards compat”
- `CLAUDE.md:35` — “`reasons_lib/` … backwards-compat shim — re-exports from `reasons/`”

`README.md` has no `reasons_lib` match. So the public README does not document the shim; the only docs mention is internal developer guidance plus an old changelog line.

### 4. The `deprecat` hits are mostly unrelated to `reasons_lib`

The `deprecat|shim` grep found:

- `reasons/api.py:4735` — a word list containing `'deprecated'`, apparently for text classification or quality heuristics, not a runtime deprecation marker.
- `reasons/cli.py:3402` — CLI help: `"(deprecated alias for --domain-id)"`
- `reasons/cli.py:4300` — `research` parser described as `"Alias for 'repair' (deprecated)"`

Those are real CLI deprecations, but they are **not** about `reasons_lib`. No observed `reasons_lib` hit says “remove in version X,” “will be removed,” or “deprecated since.”

### 5. The CHANGELOG has no removal plan, but it is also stale

The observed `CHANGELOG.md` has 140 lines and its latest entry is `0.18.0` dated 2026-04-25. The only `reasons_lib` mention is at `CHANGELOG.md:136`, from the 0.1.0 era.

Meanwhile, `pyproject.toml` declares version `0.59.0`. So the changelog does not cover the current release line. The correct conclusion is:

> No removal plan appears in the observed changelog, but the observed changelog is not a complete release-note source for the current package version.

That is not enough to say “there is no removal plan.” The missing evidence is issue/PR history, GitHub release notes, and changelog entries after 0.18.0.

## Interpretation

`reasons_lib` looks like a legacy import path kept for external backward compatibility:

- It is still packaged.
- Internal Python code does not reference it.
- Its visible implementation re-exports `reasons`.
- Its documentation exists mainly in `CLAUDE.md`, not in `README.md`.
- The changelog contains no removal schedule, but the changelog is outdated relative to `pyproject.toml`.

So if you are deciding whether it is safe to remove, do not rely on the changelog alone. The repository currently gives the shim no explicit deprecation lifecycle: no observed removal version, no observed migration deadline, and no obvious runtime warning in the fully visible `reasons_lib/__init__.py`. However, the supplied grep does not search for `warnings.warn`, `DeprecationWarning`, or `@deprecated`, so it cannot prove the other shim modules are warning-free.

## Topics to Explore

- [general] `github-issues-prs-reasons-lib` — Search the actual issue/PR tracker for removal or deprecation discussion; the supplied data contains no issue/PR records.
- [file] `CHANGELOG.md` — The observed changelog stops at 0.18.0 while `pyproject.toml` declares 0.59.0, so later release notes are missing.
- [file] `pyproject.toml` — `[tool.setuptools]` currently ships both `reasons` and `reasons_lib`; removing the shim requires changing the package list.
- [general] `runtime-deprecation-warning-search` — Search all Python for `warnings.warn`, `DeprecationWarning`, and `@deprecated`; the supplied grep does not establish whether the shim emits a warning.
- [file] `README.md` — It does not mention `reasons_lib`, so check whether the shim is intentionally undocumented before removing it.

## Beliefs

- `reasons-lib-is-packaged-backwards-compatibility-shim` — `pyproject.toml` ships `reasons_lib`, and `reasons_lib/__init__.py:1` calls it a backwards-compatibility shim.
- `reasons-lib-re-exports-reasons` — `reasons_lib/__init__.py:2` does `from reasons import *`, and module shims such as `reasons_lib/api.py:1` point users to `reasons.api`.
- `internal-python-code-has-no-reasons-lib-references` — The supplied Python grep for `reasons_lib` returned zero matches.
- `changelog-does-not-cover-current-version` — `CHANGELOG.md`’s latest observed entry is 0.18.0, but `pyproject.toml` declares version 0.59.0.
- `deprecated-cli-aliases-are-unrelated-to-reasons-lib` — The actual deprecation text is at `reasons/cli.py:3402` and `reasons/cli.py:4300`, for `--domain-id` and `research`, not for `reasons_lib`.
