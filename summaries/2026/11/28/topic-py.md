---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Check whether `reasons` and `reasons_lib` ship `py.typed`; missing markers make installed-package consumers much more likely to see `Any` under strict mode.

## Verdict

**No — based on the observations, neither `reasons` nor `reasons_lib` ships a `py.typed` marker.**

Both packages have inline Python sources, but there is no PEP 561 marker in either package root:

- The repository-wide search for `py\.typed` returned **0 matches**.
- The `reasons/` directory listing contains 34 entries, all Python files such as `reasons/__init__.py`, `reasons/api.py`, etc., and **no `reasons/py.typed`**.
- The `reasons_lib/` directory listing contains 33 entries, all Python files such as `reasons_lib/__init__.py`, `reasons_lib/api.py`, etc., and **no `reasons_lib/py.typed`**.
- `pyproject.toml` line 31 declares the packages:
  ```toml
  packages = ["reasons", "reasons_lib"]
  ```
  but the config search found **no `package-data` or `include-package-data` configuration**.

So installed consumers will not see the PEP 561 signal that these packages provide type information. Under strict type-checking, imports from `reasons` or `reasons_lib` are much more likely to be treated as untyped and degrade to `Any` or have their annotations ignored.

## What would be needed

For PEP 561 inline-typed packages, the marker must exist at the package root:

- `reasons/py.typed`
- `reasons_lib/py.typed`

And the build configuration must include those files in the built wheel/sdist. With setuptools, that usually means adding package-data configuration, for example a `[tool.setuptools.package-data]` section, or otherwise ensuring `py.typed` is included as package data.

## Caveat

The provided observations do **not** include the contents of a built wheel/sdist, nor files like `MANIFEST.in` or `setup.cfg`. Therefore, it is possible in principle that some external build step injects the marker, but there is no evidence of that in the observed source tree or `pyproject.toml`.

## Topics to Explore

- [file] `pyproject.toml` — Inspect line 31 and confirm there is no `[tool.setuptools.package-data]` or `include-package-data` setting for `py.typed`.
- [file] `reasons/__init__.py` — Check whether `reasons` has inline annotations that would become visible to consumers once `py.typed` is added.
- [file] `reasons_lib/__init__.py` — Confirm the same for `reasons_lib`, since both packages are explicitly included in the build.
- [general] `pep561-py-typed-packaging` — Understand how `py.typed` affects installed-package type checking and how it must be included in wheels.
- [general] `built-wheel-inspection` — Build the distribution and inspect wheel contents to verify whether `py.typed` is actually present in installed artifacts.

## Beliefs

- `reasons-lacks-py-typed-marker` — The `reasons/` directory listing contains no `py.typed` file.
- `reasons-lib-lacks-py-typed-marker` — The `reasons_lib/` directory listing contains no `py.typed` file.
- `pyproject-packages-reasons-and-reasons-lib` — `pyproject.toml` line 31 explicitly declares `packages = ["reasons", "reasons_lib"]`.
- `pyproject-omits-package-data-config` — The only package-related config match in `pyproject.toml` is the `packages` line; no `package-data` or `include-package-data` configuration is present.
- `missing-py-typed-causes-untyped-package-treatment` — Without PEP 561 markers, installed consumers are more likely to receive `Any` or suppressed type information for imports from these packages under strict mode.
