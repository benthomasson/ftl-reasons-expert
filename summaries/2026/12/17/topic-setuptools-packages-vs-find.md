---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Compare explicit `packages = [...]` (line 31) against `[tool.setuptools.packages.find]` for verifying whether future subpackages would be silently dropped.

## Short answer

`pyproject.toml:31` uses an explicit allowlist:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

There is no `[tool.setuptools.packages.find]` section in the observed `pyproject.toml`. The grep results show only `[tool.setuptools]` at line 30 and `packages = ...` at line 31; line 33 starts pytest config.

That means setuptools will package exactly `reasons` and `reasons_lib`. If a future subpackage such as `reasons/foo/__init__.py` or `reasons_lib/bar/__init__.py` is added, it will **not** be included unless line 31 is updated to list it. The build will not fail just because an unlisted package directory exists; it will simply be omitted from the built wheel/sdist. That is the “silent drop” risk.

The current directory observations show no subdirectories under `reasons/` or `reasons_lib/`; both listings contain only files and both have `__init__.py`. So there is no current missing subpackage visible from these observations. The concern is future additions.

## Explicit `packages = [...]` vs `packages.find`

| Concern | `packages = [...]` line 31 | `[tool.setuptools.packages.find]` |
|---|---|---|
| Discovery model | Static allowlist | Dynamic package discovery |
| Future subpackages | Omitted unless manually added | Included if they match the find config |
| Failure mode | Silent omission | Silent omission if `where`/`include`/`exclude`/namespace settings are wrong |
| Verification | Must compare recursive package dirs or wheel contents against the list | Can inspect discovery patterns, but still should verify built artifact |
| Current config | Active | Not present |

For avoiding future silent drops, `packages.find` is generally the better mechanism **if configured broadly and correctly**. For example, replacing line 31 with something like:

```toml
[tool.setuptools.packages.find]
where = ["."]
include = ["reasons*", "reasons_lib*"]
exclude = ["tests*"]
```

would cause future subpackages under those roots to be discovered automatically, subject to setuptools package-discovery rules.

Important: this is an alternative to `packages = [...]`, not an additional layer you normally enable alongside it. Both express the same `tool.setuptools.packages` configuration in different TOML shapes, so keeping line 31 and adding `[tool.setuptools.packages.find]` is not the right comparison setup.

`pyproject.toml:2` requires `setuptools>=68.0`, which is new enough for pyproject-based package discovery.

## Why current code makes this easy to miss

`reasons_lib/__init__.py:1` does:

```python
from reasons import *  # noqa: F401,F403
```

So `reasons_lib` depends on the `reasons` top-level package being installed. But `reasons/__init__.py` currently defines dataclasses and does not import submodules. That means a future missing subpackage under `reasons` or `reasons_lib` may not fail at top-level import time; it may only fail when that specific submodule is imported. This increases the chance that a packaging omission is not caught by a quick source-tree import test.

The robust check is not just reading the config. Build a wheel and inspect it, or add a packaging test that compares declared packages against discovered package directories or against wheel contents.

The observations are sufficient to reason about the current config. They do **not** include a built wheel, installed-package import test, or recursive package manifest, so actual artifact verification would require building/installing the package.

## Topics to Explore

- [file] `pyproject.toml` — Packaging configuration; line 31 is the explicit package allowlist and there is no `packages.find` section.
- [file] `reasons_lib/__init__.py` — Re-exports from `reasons`, showing why both top-level packages must ship together.
- [file] `reasons/__init__.py` — Top-level package initializer; currently does not import submodules, so missing future subpackages can remain latent.
- [general] `setuptools-package-discovery` — How `where`, `include`, `exclude`, and namespace-package settings affect which subpackages are found.
- [general] `wheel-contents-verification` — Build and inspect the wheel to catch packages that were silently omitted.

## Beliefs

- `pyproject-uses-explicit-packages` — `pyproject.toml:31` declares exactly `reasons` and `reasons_lib`, and no `[tool.setuptools.packages.find]` section is present.
- `explicit-packages-omits-unlisted-subpackages` — Any future subpackage under `reasons` or `reasons_lib` that is not added to line 31 will be absent from the built distribution.
- `reasons-lib-imports-reasons` — `reasons_lib/__init__.py:1` re-exports from `reasons`, so `reasons` must be installed when `reasons_lib` is imported.
- `observed-packages-have-no-subdirectories` — The provided top-level listings for `reasons` and `reasons_lib` contain only files, including each package’s `__init__.py`.
- `packages-find-replaces-explicit-packages` — `[tool.setuptools.packages.find]` is an alternative configuration to `packages = [...]`, not an additional verification layer to enable alongside it.
