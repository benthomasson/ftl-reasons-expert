---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Search downstream projects or docs for `reasons_lib` imports to estimate who still depends on the compatibility alias.

The current evidence shows the compatibility alias is **shipped intentionally**, but it is **not used internally by this repository’s source or tests**. The repo-wide import search for `from reasons_lib|import reasons_lib` returned **0 matches**, and both `source_reasons_lib_dependencies` and `test_reasons_lib_dependencies` returned **0 matches**.

The alias is still present in packaging and docs:

- `pyproject.toml` line 31 includes both packages: `packages = ["reasons", "reasons_lib"]`
- `reasons_lib/__init__.py` line 1 is a shim: `from reasons import *  # noqa: F401,F403`
- `CLAUDE.md` line 24 says `reasons` is “also aliased as reasons_lib for backwards compat”
- `CLAUDE.md` line 35 calls `reasons_lib/` a “backwards-compat shim — re-exports from reasons/”
- `CHANGELOG.md` line 136 mentions `reasons_lib.api` as a historical Python API path

So, within this checkout, there is **no source or test dependency on `reasons_lib`**. The only remaining references are documentation/packaging references. However, these observations **do not estimate external downstream consumers**. The `downstream_docs_references` search for `downstream` returned 0 matches, but that is not the same as searching public or private downstream projects for `import reasons_lib` or `from reasons_lib`. To estimate who still depends on the alias, you would need an external code search or package-consumer audit.

## Topics to Explore

- [file] `pyproject.toml` — Confirm that `reasons_lib` is still shipped in the distribution at line 31 and understand the release implications of removing it.
- [file] `reasons_lib/__init__.py` — Inspect the shim behavior and whether it truly supports paths like `reasons_lib.api`, as mentioned in `CHANGELOG.md` line 136.
- [file] `CHANGELOG.md` — Check the context around line 136 to determine whether `reasons_lib.api` is historical documentation or a still-supported API path.
- [general] `external-code-search` — Search GitHub, internal repos, and customer/project code for `import reasons_lib` and `from reasons_lib` outside this checkout.
- [general] `deprecation-policy` — Decide whether the compatibility alias should remain, be deprecated loudly, or be removed with a migration note.

## Beliefs

- `reasons-lib-import-statements-are-absent-from-repo` — The repository-wide search for `from reasons_lib|import reasons_lib` returned zero matches.
- `reasons-lib-is-packaged-as-backwards-compat-shim` — `pyproject.toml` line 31 packages `reasons_lib`, and `reasons_lib/__init__.py` line 1 re-exports from `reasons`.
- `reasons-lib-references-are-docs-and-packaging-only` — The four `reasons_lib` references are `CHANGELOG.md` line 136, `CLAUDE.md` lines 24 and 35, and `pyproject.toml` line 31.
- `reasons-lib-doc-reference-includes-api-path` — `CHANGELOG.md` line 136 still mentions `reasons_lib.api` as a Python API path.
- `external-consumer-count-is-not-measured` — The observations contain no search results from downstream projects outside the current repository.
