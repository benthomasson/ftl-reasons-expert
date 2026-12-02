---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Decide whether the audit should flag only `from reasons import *` or all `from reasons.* import *` re-exports.

**Short answer: flag both.** If the audit is about wildcard imports/re-exports from the `reasons` package, it should catch `from reasons import *` **and** `from reasons.<module> import *`. In this tree that means **33 findings total**, unless the entire `reasons_lib/` compatibility shim is explicitly allowlisted.

### Why

- `reasons_lib/` is explicitly a backwards-compatibility shim: `CLAUDE.md:35` says `reasons_lib/  # backwards-compat shim — re-exports from reasons/`.
- The only exact `from reasons import *` match is `reasons_lib/__init__.py:2`.
- There are **32** submodule wildcard re-exports such as:
  - `reasons_lib/api.py:2` → `from reasons.api import *`
  - `reasons_lib/ask.py:2` → `from reasons.ask import *`
  - `reasons_lib/network.py:2` → `from reasons.network import *`
  - ...through `reasons_lib/review_premises.py:2`
- `find_all_star_imports` reports **33** total wildcard imports: the one root shim plus the 32 submodule shims.
- `pyproject.toml` packages both `"reasons"` and `"reasons_lib"`, so these shim re-exports are shipped code, not test-only artifacts.
- `reasons/__init__.py` itself does not use a wildcard import; it defines `Justification`, `Node`, and `Nogood` directly. So the wildcard problem is specifically the `reasons_lib` shim layer.

### Decision

If the audit’s purpose is “detect wildcard imports from the `reasons` package,” it should use a rule equivalent to:

```python
from reasons import *
from reasons.<anything> import *
```

It should **not** flag only `reasons_lib/__init__.py:2`, because that would miss 32 structurally identical submodule re-exports. The only reasonable exception is an explicit policy that says “the entire `reasons_lib/` compatibility shim is allowed wildcard re-exports during migration.” If that policy exists, it should be an allowlist for `reasons_lib/`, not a silent omission of only submodule wildcards.

One caveat: the observations do not include the actual audit implementation, its config, or an allowlist. The `find_audit_references` hits are mostly “audit trail” domain language, not a static import audit. So the enforcement scope is still missing from the evidence.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Root compatibility shim; line 2 has the only exact `from reasons import *`.
- [file] `reasons_lib/api.py` — Representative submodule shim; line 2 shows the repeated `from reasons.api import *` pattern.
- [file] `CLAUDE.md` — Line 35 documents `reasons_lib/` as a backwards-compat re-export shim.
- [file] `pyproject.toml` — Confirms both `reasons` and `reasons_lib` are packaged and shipped.
- [general] `import-audit-rule` — The actual audit implementation/config/allowlist is needed to confirm enforcement scope.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `CLAUDE.md:35` documents `reasons_lib/` as a backwards-compatibility shim that re-exports from `reasons/`.
- `reasons-lib-init-contains-root-star-import` — `reasons_lib/__init__.py:2` contains `from reasons import *  # noqa: F401,F403`.
- `reasons-lib-contains-32-submodule-star-imports` — There are 32 `from reasons.<module> import *` re-exports under `reasons_lib/*.py`.
- `all-star-import-count-is-33` — `find_all_star_imports` reports 33 total wildcard imports: one root shim plus 32 submodule shims.
- `reasons-package-init-has-no-wildcard-import` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` without using a wildcard import.
