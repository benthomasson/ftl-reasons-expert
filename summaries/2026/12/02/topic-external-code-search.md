---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Needed to search downstream repositories and public/private code for `import reasons_lib` and `from reasons_lib.api`.

# Searching for `import reasons_lib` / `from reasons_lib.api` downstream

## What the observations actually tell us

`reasons_lib` is a **pure compatibility shim**, not an implementation. Both of its modules are 3-line pass-throughs:

- `reasons_lib/__init__.py`: docstring says *"Backwards-compatibility shim — use `import reasons` instead."*, then `from reasons import *`.
- `reasons_lib/api.py`: docstring says *"Backwards-compatibility shim — use `from reasons.api` instead."*, then `from reasons.api import *`.

But the shim is **still shipped**: `pyproject.toml` declares `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, so `pip install ftl-reasons==0.59.0` installs `reasons_lib` as a usable package. That is exactly why an external search is required before anyone removes or renames it.

## Why search downstream repos and public/private code

Three facts in the observations make this a downstream-only problem:

1. **No first-party consumers.** The `internal_reasons_lib_import_usage` query for `import reasons_lib|from reasons_lib\.api` returned **0 matches**. Nothing inside this repo depends on the shim, so any importer must live outside it.
2. **Documentation still lists it as a public face.** `CHANGELOG.md:136` describes *"Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers,"* and `CLAUDE.md:24` / `CLAUDE.md:35` document `reasons_lib` as a backwards-compat alias. Those are the only in-repo signals, and they describe external usage, not internal.
3. **The shim silently re-exports.** Neither `reasons_lib/__init__.py` nor `reasons_lib/api.py` emits a `DeprecationWarning` — they just re-export. So downstream code would fail *silently* if the package were ever dropped. There is no runtime telemetry to rely on; only a static code search can find consumers.

## What each pattern actually resolves to

The two patterns hit different modules, so you have to search for both separately:

- **`import reasons_lib` / `from reasons_lib import X`** → `reasons_lib/__init__.py` → `from reasons import *`. Because `reasons/__init__.py` has no `__all__`, this exposes `Justification`, `Node`, and `Nogood` (the three dataclasses defined at `reasons/__init__.py:6`, `:20`, `:47`), plus the incidental names `dataclass` and `field` imported at `reasons/__init__.py:3`. Downstream code like `from reasons_lib import Node` will work; so would `from reasons_lib import dataclass`, which is an unintended side effect of the star import.
- **`from reasons_lib.api import X`** → `reasons_lib/api.py` → `from reasons.api import *`. The *actual* symbol set depends on `reasons/api.py`, which is **not included in the observations**. Also note that `reasons/__init__.py` never imports `.api`, so `import reasons; reasons.api.X` would fail — consumers of `reasons_lib.api` are relying on the submodule being importable directly, which is stricter than the new `reasons` layout.

## A search strategy that follows from this

Given the shim has no `__all__` and no warnings, the search should include non-literal access patterns, not just the two canonical strings:

- Literal: `import reasons_lib`, `from reasons_lib`, `from reasons_lib.api`, `import reasons_lib.api`, `reasons_lib.api`
- Aliased: `import reasons_lib as …`, `from reasons_lib import … as …`
- Dynamic: `importlib.import_module("reasons_lib")`, `getattr(reasons_lib, …)`
- Docs / notebooks / scripts, not just source packages — `CHANGELOG.md:136`'s mention of "dicts for CLI and tool-call consumers" suggests tool-call wrappers and notebook examples as likely offenders.

## What is missing from these observations

- **No downstream results.** The JSON only includes a *this-repo* search; the public/private code search referenced in the task has not been performed.
- **No `reasons/api.py` contents**, so the full set of symbols that `from reasons_lib.api import *` re-exports is unknown.
- **No git history / tags** showing when `reasons_lib` was introduced, when it was marked backwards-compat, or whether a removal deadline was ever published.
- **No deprecation-warning instrumentation** in either shim file, so there is no runtime signal to supplement the static search.

## Topics to Explore

- [file] `reasons/api.py` — Source of truth for the symbols that `from reasons_lib.api import *` re-exports; needed to enumerate every name downstream may import.
- [file] `reasons_lib/__init__.py` — Confirms exactly which names `import reasons_lib` exposes, including the incidental `dataclass`/`field` leak from the star import.
- [general] `downstream-import-search` — The actual external search across public/private repos for the four import patterns; this is the missing piece of the current investigation.
- [file] `pyproject.toml` — Line `packages = ["reasons", "reasons_lib"]` is the distribution-side change that must accompany any shim removal.
- [general] `deprecation-signal` — No `DeprecationWarning` is emitted by either shim today; this must be added and released before the package can safely disappear.

## Beliefs

- `reasons-lib-is-a-shim` — `reasons_lib` contains no logic; both `reasons_lib/__init__.py` and `reasons_lib/api.py` are 3-line `*`-re-exports from `reasons` and `reasons.api` respectively.
- `reasons-lib-is-distributed` — `pyproject.toml` installs `reasons_lib` alongside `reasons` in the `ftl-reasons` 0.59.0 wheel, making it a shipped public surface despite being deprecated.
- `reasons-lib-has-no-internal-consumers` — The internal grep for `import reasons_lib` and `from reasons_lib\.api` returns 0 matches, so every importer is external to this repository.
- `reasons-lib-api-depends-on-reasons-api` — `reasons_lib/api.py` does `from reasons.api import *`, so its public surface is exactly whatever `reasons.api` exports — undefined by these observations.
- `reasons-init-star-export-includes-dataclass-field` — Because `reasons/__init__.py` defines no `__all__`, `from reasons_lib import *` also exposes `dataclass` and `field` in addition to `Justification`, `Node`, and `Nogood`.
