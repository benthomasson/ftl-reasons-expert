---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Search outside the repo (docs, integration tests, downstream packages) for `from reasons_lib.api import *` and `from reasons.api import *` before finalizing the change.

## What the observations establish

The in-repo search results show a narrow and mostly safe internal picture:

- **No in-repo `from reasons_lib.api import *` matches** exist. The search `search_wildcard_import_reasons_lib_api_all_py` returned `total_count: 0`.
- **Exactly one in-repo `from reasons.api import *` match** exists:
  - `reasons_lib/api.py:2` — `from reasons.api import *  # noqa: F401,F403`
  - The same file’s docstring at `reasons_lib/api.py:1` says: `"Backwards-compatibility shim — use from reasons.api instead."`

So internally, the only wildcard import in this area is the compatibility shim re-exporting `reasons.api`.

Other in-repo imports from `reasons.api` are explicit, not wildcard:

- `reasons/pg.py:943` and `reasons/pg.py:1324` import private constants explicitly:
  - `from reasons.api import _STOP_WORDS`
  - `from reasons.api import _TOPIC_STOP_WORDS`
- Tests import explicit names or patch `reasons.api.*`, e.g.:
  - `tests/test_dependents_integrity.py:347,364` — `from reasons.api import _rewrite_dependents`
  - `tests/test_merkle.py:109,151,202` — `from reasons.api import _with_network`
  - `tests/test_network_cache.py:6,202` — explicit imports / `retract_node`
  - `tests/test_pg_dispatch.py:9,168-211` — explicit imports and patches
  - `tests/test_repair.py:211,239,384,439` and `tests/test_research.py:224-254` — patch `reasons.api.add_justification`, `set_metadata`, etc.
- `tests/test_api.py` begins with `from reasons import api`, not a wildcard import.

Docs/metadata:

- `CHANGELOG.md:136` mentions `reasons_lib.api` as the “Python API layer … returning dicts for CLI and tool-call consumers.”
- `search_reasons_api_docs` returned no matches for `reasons.api`.
- `README.md` was only partially read: first 200 of 244 lines. No public API mention there in that slice.
- `pyproject.toml` ships both packages:
  - `packages = ["reasons", "reasons_lib"]`

That last point matters: `reasons_lib.api` is distributed as part of `ftl-reasons`, and `CHANGELOG.md` documents it. It is not just a private internal module.

## What the observations do not establish

The requested task is to search **outside the repo** — docs, integration tests, downstream packages. The provided observations do **not** contain those results. They only contain:

- in-repo Python searches,
- a partial README read,
- a CHANGELOG/docs-pattern search,
- project metadata.

There is no evidence of:

- external documentation repositories,
- external integration-test repositories,
- downstream packages importing `reasons_lib.api` or `reasons.api`,
- GitHub/GitLab code search results,
- package-registry reverse-dependency checks.

Also missing:

- the contents of `reasons/api.py`,
- whether `reasons.api` defines `__all__`,
- the remaining 44 lines of `README.md`,
- the full list of public API names that the shim re-exports.

Because wildcard-import semantics depend on `__all__` and the exported public names, those details are important before changing the shim.

## Can the change be finalized from these observations?

**Not safely if the change affects public import compatibility.**

Internally, the observations suggest the change is low-risk for wildcard imports:

- no internal code uses `from reasons_lib.api import *`;
- the only internal `from reasons.api import *` is the shim itself.

Externally, it is unresolved. A downstream user could still have:

```python
from reasons_lib.api import *
```

or:

```python
from reasons.api import *
```

The shim at `reasons_lib/api.py:2` exists specifically to re-export `reasons.api`, and `pyproject.toml` ships `reasons_lib`. `CHANGELOG.md:136` also documents `reasons_lib.api`. That makes it a compatibility surface, even if no internal code uses the wildcard form.

Before finalizing, you should run external searches for both exact patterns:

```bash
rg -n 'from reasons_lib\.api import \*'
rg -n 'from reasons\.api import \*'
```

against:

- downstream repositories,
- integration-test repositories,
- documentation repositories/sites,
- notebooks/examples,
- GitHub/GitLab/Sourcegraph code search,
- package consumers if available.

You should also inspect `reasons/api.py` for `__all__` and the public API surface, because `from reasons_lib.api import *` re-exports whatever `reasons.api` exposes.

## Topics to Explore

- [file] `reasons/api.py` — Inspect `__all__` and exported public names to understand what the shim’s wildcard import actually re-exports.
- [repo] `ftl-reasons-downstream-search` — Run GitHub/GitLab/Sourcegraph searches for both wildcard-import patterns across downstream and integration repositories.
- [file] `reasons_lib/api.py` — Confirm the shim’s intended deprecation/removal policy and whether the wildcard import is required for compatibility.
- [file] `README.md` — Read the remaining lines 200–244, since the provided read covered only the first 200 of 244 lines.
- [general] `pypi-reverse-dependencies` — Check `ftl-reasons` consumers via package-registry/metadata tools such as libraries.io or GitHub dependency graphs.

## Beliefs

- `reasons-lib-api-is-backward-compat-shim` — `reasons_lib/api.py` describes itself as a backwards-compatibility shim and re-exports `reasons.api` via wildcard import at line 2.
- `reasons-api-wildcard-import-has-one-in-repo-match` — The only in-repo `from reasons.api import *` match is `reasons_lib/api.py:2`.
- `reasons-lib-api-wildcard-import-has-no-in-repo-matches` — No in-repo file contains `from reasons_lib.api import *`.
- `ftl-reasons-ships-both-packages` — `pyproject.toml` lists both `reasons` and `reasons_lib` in `[tool.setuptools] packages`, so the shim is distributed.
- `reasons-api-private-symbols-are-imported-explicitly` — `reasons/pg.py` imports `_STOP_WORDS` and `_TOPIC_STOP_WORDS` explicitly from `reasons.api` at lines 943 and 1324.
