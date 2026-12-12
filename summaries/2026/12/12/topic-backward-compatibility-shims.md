---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Determine whether `reasons_lib.api` and `reasons_lib.mcp_server` should exist for old import paths.

## Verdict

`reasons_lib.api` and `reasons_lib.mcp_server` should exist **only as backwards-compatibility shims for external callers that still use old import paths**. They are **not required internally** by this repository.

Evidence from the observations:

- `reasons_lib/__init__.py:2` is explicitly a compatibility shim: `from reasons import *`.
- `reasons_lib/api.py:2` is a shim: `from reasons.api import *`.
- `reasons_lib/mcp_server.py:2` is a shim: `from reasons.mcp_server import *`.
- `pyproject.toml:31` includes `reasons_lib` in the setuptools package list, so those shim modules are expected to be shipped with the distribution.
- The current script entry point uses the new module path: `pyproject.toml:28` maps `reasons-mcp` to `reasons.mcp_server:main`, not `reasons_lib.mcp_server:main`.
- Repository searches found **zero** matches for `reasons_lib.api`, `reasons_lib.mcp_server`, or general `reasons_lib` imports.

So the codebase itself does not depend on these old paths. Their only purpose is external compatibility. Keep them if `reasons_lib.api` and `reasons_lib.mcp_server` are part of the public compatibility contract. Remove them if the project is willing to break old imports. The observations do not include docs, changelog, package history, or external usage data, so they cannot prove whether any downstream consumers still rely on these paths.

One caveat: both shims use star imports, not full module aliasing. That preserves many public names, but may not perfectly emulate every old module attribute or private import pattern.

## Topics to Explore

- [file] `pyproject.toml` — Confirms package inclusion and the current `reasons-mcp` entry point.
- [file] `reasons_lib/api.py` — The compatibility shim for the old `reasons_lib.api` import path.
- [file] `reasons_lib/mcp_server.py` — The compatibility shim for the old `reasons_lib.mcp_server` import path.
- [general] `backwards-compatibility-policy` — Determines whether old import paths are still officially supported.
- [general] `external-consumer-usage` — Needed to know whether downstream users actually import these old paths.

## Beliefs

- `reasons-lib-is-packaged` — `pyproject.toml:31` lists `reasons_lib` in `[tool.setuptools].packages`, so its shim modules are expected to be included in the distribution.
- `reasons-lib-api-is-a-shim` — `reasons_lib/api.py:2` re-exports `reasons.api` with `from reasons.api import *`.
- `reasons-lib-mcp-server-is-a-shim` — `reasons_lib/mcp_server.py:2` re-exports `reasons.mcp_server` with `from reasons.mcp_server import *`.
- `reasons-lib-has-no-internal-consumers` — Repository searches found zero matches for `reasons_lib.api`, `reasons_lib.mcp_server`, and general `reasons_lib` imports.
- `reasons-mcp-script-uses-new-module` — `pyproject.toml:28` maps the `reasons-mcp` script to `reasons.mcp_server:main`, not `reasons_lib.mcp_server:main`.
