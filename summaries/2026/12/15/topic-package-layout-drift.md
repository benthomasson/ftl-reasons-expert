---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Check whether `reasons` and `reasons_lib` are intended to duplicate modules; `reasons_lib` lacks `merkle.py` in the observed listing.

## Are `reasons` and `reasons_lib` intentional duplicates?

**Short answer:** No. `reasons_lib` is explicitly documented and implemented as a **backwards-compatibility shim** that re-exports from `reasons`, not a duplicated package. The missing `merkle.py` is consistent with that role, though one or two follow-ups are worth confirming.

### Evidence from the codebase

**1. It is documented as a shim, not a duplicate.**

`CLAUDE.md` states this directly:

- Line 24: `reasons/  # importable as `import reasons` (also aliased as reasons_lib for backwards compat)`
- Line 35: `reasons_lib/  # backwards-compat shim — re-exports from reasons/`

There is no equivalent "duplicate" language anywhere.

**2. The shim pattern is `from reasons.X import *`, not a parallel implementation.**

- `reasons_lib/__init__.py` (3 lines) contains only: `from reasons import *  # noqa: F401,F403`
- `reasons_lib/storage.py` contains only: `from reasons.storage import *`

Compare to the real `reasons/storage.py`, which imports `sqlite3`, `pathlib`, `.metadata.SCHEMA_VERSION`, `.network.Network`, and the dataclasses `Node`, `Justification`, `Nogood` — i.e., all the actual behavior lives in `reasons/`. The `reasons_lib` copy has none of it; it just re-exports.

**3. Both packages are shipped, but only `reasons` contains real modules.**

`pyproject.toml` line 31: `packages = ["reasons", "reasons_lib"]`. That is what makes the shim installable as a separate top-level import path — it is not evidence of a duplicated tree.

### Why `merkle.py` is missing from `reasons_lib`

This is consistent with the shim being a **partial alias**, not a 1:1 mirror:

- Every `merkle` usage in the listing goes through `reasons.merkle` or a relative import inside the real package:
  - `reasons/network.py:130`, `:514`, `:516` — `from .merkle import …`
  - `reasons/api.py:2903`, `:2917` — `from .merkle import …`
  - `tests/test_merkle.py:7` — `from reasons.merkle import …`
- Nothing in the observations imports `reasons_lib.merkle`. So the shim layer appears to only cover modules that were part of the **historically public** API surface (`api`, `storage`, dataclasses, etc.), not every internal module.
- A `merkle.py` added after the shim was frozen (or considered too internal to expose) would naturally lack a shim counterpart.

The one caveat: the observations only show **two files** under `reasons_lib/` (`__init__.py` and `storage.py`). To be certain "no `merkle.py` shim exists" (and to know whether `network.py`, `api.py`, etc. are shimmed), a full directory listing of `reasons_lib/` is needed. What is *not* missing is the intent — that is unambiguously a shim.

## Topics to Explore

- [file] `reasons_lib/` — A full directory listing to enumerate every shim module and confirm whether `network.py`, `api.py`, `metadata.py`, etc. have counterparts
- [file] `CLAUDE.md` — Lines around 24 and 35 define the alias/backwards-compat contract; check whether it says anything about which modules must be shimmed
- [general] `reasons-lib-shim-policy` — Establish the invariant: every public module gets a shim, internals like `merkle.py` do not (or should)
- [file] `reasons/merkle.py` — The un-shimmed module; understand whether it is intended to be public API or internal-only
- [general] `git-history-reasons-lib` — `git log -- reasons_lib/` to see when the shim was created vs. when `merkle.py` was added, which explains the gap

## Beliefs

- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/__init__.py` is a single `from reasons import *` line, so all top-level names are aliases for `reasons`.
- `reasons-lib-modules-mirror-reasons-modules` — Every `reasons_lib/*.py` observed follows the `from reasons.<module> import *` pattern (e.g., `reasons_lib/storage.py`).
- `reasons-has-merkle-reasons-lib-does-not` — `merkle` appears only under `reasons/merkle.py`, `reasons/network.py`, `reasons/api.py`, and `tests/test_merkle.py`; no `reasons_lib.merkle` import exists in the codebase.
- `merkle-is-internal-to-reasons-package` — Both `reasons/network.py` and `reasons/api.py` import it via relative `from .merkle import …`, consistent with an internal helper rather than a public shim target.
- `both-packages-are-shipped` — `pyproject.toml` line 31 lists both `reasons` and `reasons_lib` in `[tool.setuptools].packages`, so the shim path is installable even though it contains no logic.
