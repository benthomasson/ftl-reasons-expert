---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: `[tool.setuptools] packages` in `pyproject.toml` enumerates `reasons` and `reasons_lib` explicitly; if lazy submodule resolution were introduced later, this manifest would need verification.

# Why `[tool.setuptools] packages` Enumerates `reasons` and `reasons_lib`

## What the manifest currently says

`pyproject.toml` lines 30–31 declare the shipped package set:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

Two things are worth noting:

1. **This is an explicit list, not `find:` / `include-package-data`.** Setuptools will package only the two directory packages named here (plus the loose `.py` files and submodules that live *inside* those directories — e.g. `reasons/api.py`, `reasons/cli.py`, `reasons/mcp_server.py`, and every `reasons_lib/*.py` shim). Anything not listed — including any future **subpackage** directory (a folder with its own `__init__.py`) — is excluded unless added to this list by hand.
2. **The two packages are architecturally coupled.** `reasons_lib/__init__.py:2` does `from reasons import *`, and each `reasons_lib/<mod>.py` (e.g. `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, `reasons_lib/cli.py:2`, … 293 matches in the grep) is a one-file shim that re-exports the matching `reasons.<mod>`. So both packages must ship together for the backward-compat imports (`import reasons_lib.api`, `from reasons_lib import cli`) to resolve.

That coupling is why the list is short — the only two top-level packages that exist — but it also means every shim file under `reasons_lib/` has to exist physically on disk in the wheel.

## Where the risk lives today

The current codebase has **no lazy submodule resolution** in the packaging-relevant sense:

- `grep_lazy_resolution_patterns` only matched `from importlib.metadata import version` in `reasons/metadata.py:17` and `reasons/cli.py:13`, plus a coincidentally named test (`tests/test_mcp_server.py:56 test_lazy_discovery`).
- No `__getattr__`, `__path__`, `pkgutil`, or `ModuleType` usage appears in the results.

So the current manifest is consistent with the current layout: every shim is a real file and setuptools can find it by walking the two package directories. **If someone later introduces a PEP 562-style `__getattr__` on `reasons_lib/__init__.py`** (or an `importlib`-driven mapping that resolves e.g. `reasons_lib.api` → `reasons.api` on demand), several things change and this manifest must be re-verified:

- **Fewer physical files vs. more dynamic names.** If the ~290 shim files are collapsed into a single `__getattr__`, nothing in `packages` needs updating — but the explicit list still has to cover whatever subpackages *do* remain (e.g. if `reasons_lib/` becomes an empty `__init__.py` plus a mapping, it's still fine; if a new `reasons_lib/_shims/` subpackage appears, it must be added).
- **Subpackages are not auto-discovered.** `packages = [...]` requires each subpackage to be listed. A lazy loader that touches a subpackage whose `__init__.py` isn't enumerated here will succeed in the repo (because `sys.path` finds it) but fail in a wheel.
- **Shim surface drift.** The `reasons_lib` tree is a 293-edge mirror of `reasons`. A lazy resolver keyed off a mapping in code can drift from what's actually re-exported without a static file to catch it; the manifest cannot detect that drift, but a wheel-build smoke test can.

In short: the enumeration is a **static contract** with the filesystem. Any move toward dynamic/lazy resolution weakens the evidence that the wheel matches what `import` statements will ask for, so the only safe move is a packaging check after the change — build the wheel, install in a clean env, and import a representative shim such as `reasons_lib.api` and `reasons_lib.mcp_server`.

## What is missing from the observations

- Whether `reasons/` or `reasons_lib/` contain **subpackage directories** (dirs with `__init__.py`) — the grep only shows module files, but a directory listing would confirm whether the current `packages = [...]` is actually sufficient today, not just tomorrow.
- Whether `include-package-data` or `package-dir` is set elsewhere in `pyproject.toml` — line 30–31 is the only match, so this appears to be the entire packaging config, but only 34 of 35 lines were returned.
- Whether `[tool.setuptools.packages.find]` was ever present (it is not in the snippet), confirming that auto-discovery is deliberately off.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The star-import shim; the natural place a future `__getattr__`-based lazy resolver would be added.
- [file] `reasons/__init__.py` — Defines `Justification`, `Node`, and `Nogood`; what `reasons_lib` re-exports transitively.
- [general] `setuptools-packages-vs-find` — Compare explicit `packages = [...]` (line 31) against `[tool.setuptools.packages.find]` for verifying whether future subpackages would be silently dropped.
- [general] `pep-562-module-getattr` — The pattern most likely to be used if lazy submodule resolution is introduced; understanding it clarifies which packaging failures are detectable at build time vs. runtime.
- [general] `wheel-import-smoke-test` — A clean-wheel install + `python -c "import reasons_lib.api"` step that would catch manifest drift after any lazy-resolution change.

## Beliefs

- `setuptools-enumerates-packages-explicitly` — `pyproject.toml:31` sets `packages = ["reasons", "reasons_lib"]`, which is an explicit list rather than a `find:` directive.
- `reasons-lib-is-a-shim-of-reasons` — Every `reasons_lib/<mod>.py` (e.g. `reasons_lib/api.py:2`, `reasons_lib/cli.py:2`) re-exports the matching `reasons.<mod>` module, and `reasons_lib/__init__.py:2` does `from reasons import *`.
- `no-lazy-submodule-resolution-in-source` — The lazy-resolution grep found only `from importlib.metadata import version` in `reasons/metadata.py:17` and `reasons/cli.py:13`; no `__getattr__`, `__path__`, `pkgutil`, or `ModuleType` usage is present.
- `packages-list-does-not-autodiscover-subpackages` — Because `packages` is a static list, any future directory subpackage under `reasons/` or `reasons_lib/` must be added to `pyproject.toml:31` or it will be absent from the built wheel.
- `introducing-lazy-resolution-requires-wheel-verification` — Any `__getattr__`/`importlib`-based lazy resolver added to `reasons_lib/__init__.py` or `reasons/__init__.py` can diverge from the static `packages` list, so a build-and-import smoke test of representative shims (e.g. `reasons_lib.api`, `reasons_lib.mcp_server`) becomes required verification.
