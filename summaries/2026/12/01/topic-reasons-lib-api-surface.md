---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Check whether `reasons_lib.api` exposes project-scoped parameters independently of the CLI.

## Explanation

`reasons_lib.api` is a **backwards-compatibility shim**, not a real API implementation. The file `reasons_lib/api.py` contains a docstring saying to use `from reasons.api` instead, followed by:

```python
from reasons.api import *  # noqa: F401,F403
```

That star import is the only import observed for `reasons_lib/api.py` in `grep_api_imports`. So `reasons_lib.api` does not define project-scoped parameters locally; it re-exports whatever `reasons.api` exposes.

The observations show:

- `reasons_lib/api.py` has no local matches for `project|scope|tenant|workspace|namespace`.
- `reasons_lib/api.py` does not import the CLI; its only observed import source is `reasons.api`.
- The CLI grep also returned no matches for those terms.
- The library definition grep returned no matches for project/scope-like names.
- The observed API tests contain no matches for those terms.
- `reasons_lib/__init__.py` is also a shim, re-exporting from `reasons`.

However, this is **not enough to conclusively verify** whether `reasons_lib.api` exposes project-scoped parameters independently of the CLI. Because `reasons_lib/api.py` uses `from reasons.api import *`, any such parameters would be defined in `reasons/api.py` or otherwise exported by `reasons.api`, not in the shim itself. A grep over the shim cannot see star-imported function signatures or `__all__` entries from the real API module.

Also, the observations do not specify the exact file/directory scope for several greps such as `grep_project_scope_in_api` and `grep_project_scope_in_cli`. If those greps did not search `reasons/api.py` and the real CLI parser, they may not answer the question.

**Conclusion:** Based on the observations, `reasons_lib.api` itself is only a compatibility shim and has no local project-scoped parameters and no CLI dependency. Whether project-scoped parameters are available through it depends entirely on `reasons.api`. The provided data is insufficient to confirm or deny that exposure; `reasons/api.py` and its export surface must be inspected.

## Topics to Explore

- [file] `reasons/api.py` — The actual module behind `from reasons.api import *`; inspect its functions, signatures, docstrings, and `__all__`.
- [general] `api-export-surface` — Use runtime introspection such as `dir(reasons_lib.api)` and `inspect.signature(...)` to see what the shim really exposes.
- [general] `cli-argument-definitions` — Locate the real CLI parser and compare its project/scope options against API parameters.
- [general] `api-test-coverage` — Search tests for actual calls using project/tenant/workspace/scope parameters rather than only keyword grep results.
- [file] `reasons_lib/__init__.py` — Confirm the compatibility-shim pattern and whether package-level exports affect `reasons_lib.api` usage.

## Beliefs

- `reasons-lib-api-is-backwards-compatibility-shim` — `reasons_lib/api.py` is a shim that delegates to another module rather than implementing API behavior locally.
- `reasons-lib-api-exports-reasons-api` — `reasons_lib.api` exposes names through `from reasons.api import *`.
- `reasons-lib-api-export-surface-requires-reasons-api` — Any project-scoped parameter support in `reasons_lib.api` must originate from `reasons.api` or its exported names.
- `reasons-lib-api-has-no-local-project-scope-names` — The shim file contains zero matches for project/scope/tenant/workspace/namespace terms.
- `reasons-lib-api-has-no-cli-dependency` — The observed import list for `reasons_lib/api.py` contains only `reasons.api`, not the CLI module.
