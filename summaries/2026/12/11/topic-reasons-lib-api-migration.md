---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Trace whether `reasons_lib.api` was later removed, renamed, or deprecated in project history.

## Answer

**Short version:** `reasons_lib.api` was **not removed**. Its functionality was **relocated (effectively renamed)** to `reasons.api`, and the old path survives only as a thin **backwards-compatibility shim**. There is **no formal deprecation** — no `DeprecationWarning`, no CHANGELOG entry announcing removal, and no longer any code in the repo that imports it.

---

### Evidence of relocation

Both `reasons_lib` files are now stubs that re-export `reasons`:

- `reasons_lib/api.py:1` — `"""Backwards-compatibility shim — use ``from reasons.api`` instead."""`
- `reasons_lib/api.py:2` — `from reasons.api import *  # noqa: F401,F403`
- `reasons_lib/__init__.py:1` — `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
- `reasons_lib/__init__.py:2` — `from reasons import *  # noqa: F401,F403`

The real implementation now lives in `reasons/api.py` (6702 lines), whose module docstring describes it as the "Functional Python API for the Reason Maintenance System" (`reasons/api.py:1`).

### Evidence of the original role

`CHANGELOG.md` v0.1.0 explicitly lists the original module:

> `- SQLite persistence with ACID transactions`
> `- Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers`

So `reasons_lib.api` was the canonical API at 0.1.0.

### Evidence of the rename

`CHANGELOG.md` v0.3.0 records:

> `- Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study`

This is the change that moved the canonical package/module path to `reasons`, leaving `reasons_lib` behind as the shim seen today.

### Evidence it is not used anymore

- The import search for `reasons_lib.api|from reasons_lib import api|import reasons_lib.api` returns **0 matches** across the whole repo.
- Meanwhile `reasons.api` has **99 matches** — including `reasons/mcp_server.py:23` (`from reasons import api`), `reasons/pg.py:943` and `reasons/pg.py:1324` (`from reasons.api import _STOP_WORDS`, `_TOPIC_STOP_WORDS`), and many tests (e.g. `tests/test_access_tags.py:7`, `tests/test_merkle.py:109`).

So in-repo callers have fully migrated; only external callers from the `reasons_lib` era would still hit the shim.

### Evidence it is *not* formally deprecated

- The pattern `(reasons_lib|reasons\.api).*(deprecat|remov|renam|moved|legacy)|...` found **0 matches** — no `DeprecationWarning`, no `warnings.warn`, no annotations.
- No CHANGELOG entry at any version announces removal, deprecation, or the `reasons_lib` → `reasons` transition itself (v0.3.0 only talks about `rms` → `reasons`).
- The shim is "soft-deprecated" only by its docstring wording ("Backwards-compatibility shim — use ...").

### Gaps in the observations

The observations don't include git history/blame, so we can't pin the exact commit that introduced the shims (presumably around the 0.3.0 release). There's also no evidence about whether `rms` itself has a compatibility shim (parallel question), or whether any downstream/external consumer still relies on `reasons_lib.api` — the 0-match result is scoped to this repository only.

---

## Topics to Explore

- [file] `CHANGELOG.md` — Confirm the v0.1.0 → v0.3.0 rename sequence; note there's no entry for the `reasons_lib` shim creation itself.
- [function] `reasons/api.py:init_db` — Representative canonical API entry point; verifies the shim actually re-exports a working implementation.
- [general] `git-blame-reasons_lib` — Run `git log --follow -p reasons_lib/api.py` to find when the shim was introduced and whether the original 6702-line implementation was a `git mv` into `reasons/api.py`.
- [general] `external-callers-of-reasons_lib` — Check PyPI/GitHub consumers to see if any third-party code still imports `reasons_lib.api` (in-repo search shows 0, but external usage is unknown).
- [general] `rms-compat-shim` — Look for an `rms/` package or `rms` alias, since the 0.3.0 rename was from `rms` to `reasons`, not just from `reasons_lib` to `reasons`.

## Beliefs

- `reasons-lib-api-is-a-shim` — `reasons_lib/api.py` contains only a docstring and `from reasons.api import *`; it holds no implementation.
- `reasons-api-replaces-reasons-lib-api` — The functional Python API was moved from `reasons_lib.api` (v0.1.0 per CHANGELOG) to `reasons/api.py` (6702 lines, canonical now).
- `reasons-lib-api-has-no-deprecation-warning` — No `DeprecationWarning`, `warnings.warn`, or CHANGELOG entry marks `reasons_lib.api` as deprecated or removed.
- `reasons-api-imports-dominate-repo` — 99 in-repo imports target `reasons.api`/`from reasons import api`, and 0 target `reasons_lib.api`.
- `reasons-package-rename-predates-shim` — The v0.3.0 `rms` → `reasons` rename is the documented event that made `reasons.api` canonical and left `reasons_lib/*` as shims.
