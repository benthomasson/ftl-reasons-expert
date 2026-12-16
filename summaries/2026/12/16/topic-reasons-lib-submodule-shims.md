---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Determine whether `reasons_lib.api`, `reasons_lib.storage`, etc. exist or need to be added for import-path parity.

## Answer

Short answer: **`reasons_lib.api` and `reasons_lib.storage` already exist** as backwards-compatibility shims, so they do **not** need to be added. For full module-name/import-path parity with `reasons`, `reasons_lib` is missing **three** module files: `check_quotes.py`, `embeddings.py`, and `merkle.py`.

### Evidence

- `reasons_lib/__init__.py` is a 3-line shim. Line 2 is:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
- `reasons_lib/api.py` exists and line 2 is:
  ```python
  from reasons.api import *  # noqa: F401,F403
  ```
- `reasons_lib/storage.py` exists and line 2 is:
  ```python
  from reasons.storage import *  # noqa: F401,F403
  ```
- Directory comparison shows:
  - `reasons_lib` has **33 entries**.
  - `reasons` has **36 entries**.
  - The three `reasons` modules with no `reasons_lib` counterpart are:
    - `reasons/check_quotes.py`
    - `reasons/embeddings.py`
    - `reasons/merkle.py`
- `pyproject.toml` line 31 declares both packages:
  ```toml
  packages = ["reasons", "reasons_lib"]
  ```
  This packages the `reasons_lib` directory, but it does **not** create missing submodules like `reasons_lib.check_quotes`.
- The grep for `reasons_lib` returned **0 matches**, so there are no internal imports of `reasons_lib` in this repository. That suggests the shims are for external/backward-compatibility consumers, not internal use.
- `from reasons import *` in `reasons_lib/__init__.py` re-exports names defined in `reasons/__init__.py` like `Justification`, `Node`, and `Nogood`; it does **not** automatically make `reasons_lib.api`, `reasons_lib.storage`, or other submodules available. Each submodule needs its own shim file.

### Parity status

| Module | Exists under `reasons` | Exists under `reasons_lib` | Action for full parity |
|---|---:|---:|---|
| `api` | yes | yes, shim | none |
| `storage` | yes | yes, shim | none |
| `check_quotes` | yes | no | add `reasons_lib/check_quotes.py` shim |
| `embeddings` | yes | no | add `reasons_lib/embeddings.py` shim |
| `merkle` | yes | no | add `reasons_lib/merkle.py` shim |
| all other submodules | yes | yes | none observed |

So the concrete gap is not `reasons_lib.api` or `reasons_lib.storage`; those are already present. The gap is the three modules listed above. If the goal is exact import-path parity for every `reasons.*` module, add those three files using the same shim pattern, e.g.:

```python
"""Backwards-compatibility shim — use ``from reasons.check_quotes`` instead."""
from reasons.check_quotes import *  # noqa: F401,F403
```

The observations are sufficient to determine file-level parity. They are not sufficient to know whether external consumers actually import `reasons_lib.check_quotes`, `reasons_lib.embeddings`, or `reasons_lib.merkle`; that would require external usage data or documentation.

## Topics to Explore

- [file] `reasons_lib/api.py` — Confirms the 3-line re-export shim pattern used for compatibility modules.
- [file] `reasons/embeddings.py` — One of the unmirrored modules; inspect whether its public API should be exposed through `reasons_lib`.
- [file] `reasons/merkle.py` — Another unmirrored module; check whether external consumers may expect `reasons_lib.merkle`.
- [general] `reasons-lib-parity-test` — Add an import test that asserts every `reasons.*` module has a matching `reasons_lib.*` shim.
- [general] `external-import-usage` — Search documentation, downstream packages, or release notes for references to `reasons_lib.check_quotes`, `reasons_lib.embeddings`, or `reasons_lib.merkle`.

## Beliefs

- `reasons-lib-api-is-shim` — `reasons_lib/api.py` exists and re-exports `reasons.api` via `from reasons.api import *`.
- `reasons-lib-storage-is-shim` — `reasons_lib/storage.py` exists and re-exports `reasons.storage` via `from reasons.storage import *`.
- `reasons-lib-missing-three-modules` — `reasons_lib` lacks `check_quotes.py`, `embeddings.py`, and `merkle.py`, which are present under `reasons`.
- `pyproject-packages-both-namespaces` — `pyproject.toml` declares both `reasons` and `reasons_lib` as packages, but that does not create missing submodules.
- `no-internal-reasons-lib-imports` — The repository grep for `reasons_lib` found zero internal references.
