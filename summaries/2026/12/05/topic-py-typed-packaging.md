---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Adding `py.typed` + `[tool.setuptools.package-data]` so `reasons_lib` is not flagged `reportMissingTypeStubs` when installed, given `pyproject.toml:24-25`

## What the problem actually is

`pyproject.toml:24-25` is the entire setuptools block:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

Two things make `reasons_lib` an "untyped" package from the perspective of a downstream type checker:

1. **No `py.typed` marker exists in the package.** The observation `py_typed_and_package_data_references` returns `total_count: 0` — nothing named `py.typed` appears anywhere in the repo, and `reasons_lib_package_contents` lists 33 entries with no `py.typed` among them.
2. **The `packages` list is explicit**, so the wheel is built from exactly `reasons/` and `reasons_lib/` — and any non-`.py` file inside those directories only ships if it is declared as package data (or picked up via `MANIFEST.in` / `include-package-data`, which this project does not configure).

Pyright raises `reportMissingTypeStubs` when an import resolves to an installed package whose top-level directory does not contain a `py.typed` file (PEP 561). Adding an empty marker file silences the diagnostic, and adding the package-data entry ensures the marker survives `pip install` — otherwise it lives only in the source tree and the diagnostic returns as soon as the package is installed from a wheel.

## Why both pieces are needed

- **`reasons_lib/py.typed` in the source tree** tells Pyright "this package is typed; don't warn about missing stubs." An empty file is fine per PEP 561; the string `partial` is used only if you want to allow untyped submodules.
- **`[tool.setuptools.package-data]`** ensures the file is in the wheel/sdist. Setuptools' implicit package-data collection is based on `.py` files and `MANIFEST.in`; an extensionless `py.typed` is not automatically included. The `pyproject.toml:25` explicit `packages` list makes this even more important, because nothing outside that list is considered.

Minimal change:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]

[tool.setuptools.package-data]
reasons = ["py.typed"]
reasons_lib = ["py.typed"]
```

and add empty `reasons/py.typed` and `reasons_lib/py.typed` files. The `package-data` table is keyed by the exact names in `packages` on line 25; a `"*"` key also works but is less clear here.

You should **not** add only `reasons_lib = ["py.typed"]`. `reasons_lib/__init__.py` is:

```python
from reasons import *  # noqa: F401,F403
```

so every name a consumer sees from `reasons_lib` is really coming from `reasons`. If `reasons` remains unmarked, the checker will follow the star-import into `reasons` and can still flag type issues there (and `reasons_lib`'s own attributes will be inferred as `Unknown` because star-imports without `__all__` are opaque to checkers). Add the marker to both packages, and consider adding `__all__` to `reasons/__init__.py` so the re-export is statically visible.

## What the observations don't cover

The evidence is sufficient to explain *why* `reportMissingTypeStubs` fires and to specify the fix, but not to verify it end-to-end:

- There is **no type-checker configuration in this repo** (`pyright`, `mypy`, `typeCheckingMode` all return 0 matches), so the `reportMissingTypeStubs` diagnostic is coming from a *consumer's* checker, not from CI here.
- We can't see the contents of `reasons/` (the observation only enumerates `reasons_lib/`), so we can't confirm whether `reasons/__init__.py` already has `__all__` or whether `reasons/` itself is annotated well enough that turning the marker on won't just expose a pile of new errors.
- No `MANIFEST.in` is mentioned, so we're assuming none exists; if one does and already recursively includes `*.pyi`/`py.typed`, the `package-data` entry could be redundant.

## Topics to Explore

- [file] `pyproject.toml` — Line 24-25 holds the `[tool.setuptools]` block; this is where `package-data` and any `include-package-data` setting must go.
- [file] `reasons_lib/__init__.py` — Star re-export from `reasons`; adding `__all__` here and in `reasons/__init__.py` makes the typed surface visible to checkers.
- [general] `pep-561` — The spec defining what `py.typed` means, when `partial` applies, and how stub-only packages (`-stubs`) differ.
- [general] `setuptools-package-data` — How `[tool.setuptools.package-data]` interacts with `include-package-data`, `MANIFEST.in`, and non-`.py` assets.
- [general] `reportMissingTypeStubs-consumer-setup` — Which downstream tool (Pyright vs. mypy vs. IDE) surfaced the warning, since the repo itself has no checker config.

## Beliefs

- `reasons-lib-lacks-py-typed-marker` — No `py.typed` file exists in `reasons_lib/` (33 entries, none named `py.typed`) or anywhere in the repo.
- `explicit-packages-list-requires-package-data` — `pyproject.toml:25` pins setuptools to `["reasons", "reasons_lib"]`, so non-`.py` assets must be declared in `[tool.setuptools.package-data]` to ship in the wheel.
- `py-typed-enables-reportMissingTypeStubs-suppression` — PEP 561's `py.typed` marker is what tells Pyright to stop emitting `reportMissingTypeStubs` for an imported package.
- `reasons-lib-reexports-from-reasons` — `reasons_lib/__init__.py` is a single `from reasons import *`, so type resolution for `reasons_lib` attributes delegates to `reasons`.
- `reasons-also-needs-py-typed` — Because `reasons_lib` star-imports from `reasons`, any type-checker fix must also mark the `reasons` package, not just `reasons_lib`.
- `repo-has-no-type-checker-config` — A grep for `pyright`, `mypy`, `typeCheckingMode`, `reportMissingTypeStubs` over the repo returns zero matches.
