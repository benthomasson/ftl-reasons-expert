---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Search generated `.rst` stubs or build artifacts for `reasons_lib` references.

## Summary

Based on the provided observations, there are **no generated `.rst` stubs or documentation artifacts that reference `reasons_lib`**.

- The dedicated `find_rst_references` search for `reasons_lib` returned **0 matches**.
- The documentation-generation config search for `sphinx|apidoc|autodoc|rst|docs` returned **0 matches**.
- The broader artifact search found only **4 references**, all in human-maintained files: changelog, internal docs, and packaging config.
- The source-reference search returned **0 matches** for `reasons_lib`.

So this is not a docs-stub problem. The only actionable build-related reference is `pyproject.toml`, which explicitly packages `reasons_lib`.

## Reference Evidence

| File | Line | Content |
|---|---:|---|
| `CHANGELOG.md` | 136 | `- Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers` |
| `CLAUDE.md` | 24 | `reasons/                # importable as `import reasons` (also aliased as reasons_lib for backwards compat)` |
| `CLAUDE.md` | 35 | `reasons_lib/            # backwards-compat shim — re-exports from reasons/` |
| `pyproject.toml` | 31 | `packages = ["reasons", "reasons_lib"]` |

The root listing also shows a real `reasons_lib/` directory with mirrored shim files such as `reasons_lib/__init__.py`, `reasons_lib/api.py`, `reasons_lib/cli.py`, etc. Those are source/package files, not generated `.rst` docs.

## Interpretation

There is no evidence in this snapshot that generated `.rst` stubs exist for `reasons_lib`. No Sphinx, apidoc, autodoc, or docs config was detected, so there is no visible generated-doc pipeline that would produce such stubs.

However, **build artifacts will still include `reasons_lib`** because `pyproject.toml:31` explicitly lists it in `[tool.setuptools] packages`. If the goal is to remove `reasons_lib` from built distributions, the relevant changes are:

1. Remove `"reasons_lib"` from `pyproject.toml` line 31.
2. Remove or stop shipping the `reasons_lib/` shim directory.
3. Update human-facing references in `CHANGELOG.md` and `CLAUDE.md` if the compatibility alias is being retired.

The observations are sufficient to conclude there are no `.rst` references in this snapshot. To be fully certain about external build artifacts, one would still need to inspect any generated `dist/` wheels or sdists, but the build configuration itself confirms `reasons_lib` is intentionally packaged.

## Topics to Explore

- [file] `pyproject.toml` — Contains the only build-configuration reference to `reasons_lib` at line 31; this controls package inclusion.
- [file] `reasons_lib/__init__.py` — Shows what the backwards-compatibility shim actually re-exports from `reasons`.
- [general] `rst-doc-generation` — No Sphinx/apidoc/autodoc config was found; determine whether docs are generated elsewhere or not at all.
- [file] `CLAUDE.md` — Documents that `reasons_lib` is an alias/shim for backwards compatibility.
- [general] `built-wheel-contents` — Inspect any generated wheel or sdist outside the repo to confirm whether `reasons_lib/` is present in shipped artifacts.

## Beliefs

- `no-rst-stubs-reference-reasons-lib` — The `find_rst_references` search for `reasons_lib` returned zero matches.
- `no-doc-generation-config-detected` — Searches for `sphinx|apidoc|autodoc|rst|docs` returned zero matches.
- `pyproject-packages-includes-reasons-lib` — `pyproject.toml` line 31 lists `reasons_lib` in the setuptools package list.
- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md` line 35 describes `reasons_lib/` as a backwards-compat shim re-exporting from `reasons/`.
- `source-references-to-reasons-lib-are-absent` — The source-reference search returned zero `reasons_lib` matches.
