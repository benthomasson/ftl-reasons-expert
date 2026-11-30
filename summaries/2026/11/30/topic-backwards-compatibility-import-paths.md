---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Determine whether downstream callers still import `reasons_lib.*` and whether any missing shim would break them.

## Assessment

**In-repo Python callers: none observed.**  
The search for `reasons_lib` in Python returned `0` matches, so no Python file in this codebase currently imports `reasons_lib.*`. Based only on in-repo runtime code, omitting the shim would not break any observed caller.

**But the compatibility surface is still advertised.**  
Several non-runtime files still describe or ship `reasons_lib`:

- `CLAUDE.md:24` says `reasons` is “also aliased as `reasons_lib` for backwards compat”.
- `CLAUDE.md:35` says `reasons_lib/` is a “backwards-compat shim — re-exports from `reasons/`”.
- `pyproject.toml:31` still packages both `reasons` and `reasons_lib`.
- `CHANGELOG.md:136` references `reasons_lib.api`.
- `.forge/proposed-entries.json:2-14` tracks shim-related entries such as `reasons_lib.__init__`, `reasons_lib.api`, `reasons_lib.cli`, `reasons_lib.network`, and `reasons_lib.storage`.

Those are not proof of live imports, but they do indicate an intentional backwards-compatibility surface. External downstream callers cannot be ruled out from the observations alone.

**How the shim works:**  
`reasons_lib/__init__.py:1` is:

```python
from reasons import *  # noqa: F401,F403
```

and `reasons_lib/api.py:1` is:

```python
from reasons.api import *  # noqa: F401,F403
```

So `reasons_lib` re-exports top-level names from `reasons`, and `reasons_lib.api` re-exports `reasons.api`. That does not automatically make arbitrary submodule paths such as `reasons_lib.merkle` importable; a real module file or explicit import mechanism is still needed.

**Merkle-specific risk:**  
The search for `reasons_lib.merkle|from reasons_lib import merkle` returned `0` matches. `reasons/merkle.py` exists and defines helpers such as `compute_text_hash`, `compute_merkle_hash`, and `verify_all`. If an external caller does `import reasons_lib.merkle`, then a missing `reasons_lib/merkle.py` shim would break them. No such caller is observed in this codebase, and the observations do not include a full `reasons_lib/` directory listing to confirm whether that shim file exists.

**Bottom line:**  
No observed in-repo Python caller imports `reasons_lib.*`, so there is no demonstrated in-repo breakage from a missing shim. However, `reasons_lib` is still packaged and documented as a backwards-compat layer, so external callers may exist. A missing `reasons_lib.merkle` shim would only break callers importing that exact path; none are observed, but external usage remains unverified.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the root shim only star-imports from `reasons`; it does not dynamically expose arbitrary submodules.
- [general] `reasons-lib-shim-completeness` — Compare every module under `reasons/` against available `reasons_lib/` shim files to identify missing paths like `merkle`.
- [file] `pyproject.toml` — Shows that `reasons_lib` is still included in the published package list.
- [general] `external-consumer-usage` — Search downstream repos, docs, or published examples for real `reasons_lib.*` imports not visible in this codebase.
- [function] `reasons/merkle.py:compute_merkle_hash` — Represents the submodule API that would need a shim if external callers use `reasons_lib.merkle`.

## Beliefs

- `no-in-repo-python-reasons-lib-imports` — The Python search for `reasons_lib` returned `0` matches, so no in-repo Python file imports the shim.
- `reasons-lib-init-star-reexports-reasons` — `reasons_lib/__init__.py:1` uses `from reasons import *` to re-export top-level `reasons` names.
- `reasons-lib-api-star-reexports-reasons-api` — `reasons_lib/api.py:1` uses `from reasons.api import *` to re-export the API module.
- `pyproject-packages-include-reasons-lib` — `pyproject.toml:31` includes both `reasons` and `reasons_lib` in `tool.setuptools.packages`.
- `no-observed-merkle-shim-imports` — Searching for `reasons_lib.merkle` or `from reasons_lib import merkle` returned `0` matches.
