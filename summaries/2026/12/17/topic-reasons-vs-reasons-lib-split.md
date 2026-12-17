---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Why a second top-level package exists at all (naming overlay, distribution convenience, or a rename in progress?) — this is the actual "original design rationale" that the observations lack

## Why the second top-level package exists

`reasons_lib` is a **backwards-compatibility shim left over from the rename to `reasons`**, not an independent implementation and not a distribution-name workaround.

The strongest evidence is that `reasons_lib` contains no real code. Its package initializer is just:

- `reasons_lib/__init__.py:2` — `from reasons import *  # noqa: F401,F403`

and every mirrored module is the same pattern:

- `reasons_lib/api.py:2` — `from reasons.api import *`
- `reasons_lib/ask.py:2` — `from reasons.ask import *`
- `reasons_lib/cli.py:2` — `from reasons.cli import *`
- `reasons_lib/pg.py:2` — `from reasons.pg import *`

So `reasons_lib` is a **naming overlay**: it preserves the old import path while all behavior lives in `reasons`.

The project guidance says this explicitly in `CLAUDE.md`:

- `reasons/` is described as importable as `import reasons` and “also aliased as `reasons_lib` for backwards compat”
- `reasons_lib/` is described as a “backwards-compat shim — re-exports from `reasons/`”

The changelog fills in the historical rationale:

- `CHANGELOG.md` under `## [0.1.0]` says the Python API layer was `reasons_lib.api`.
- `CHANGELOG.md` under `## [0.3.0]` says the project was renamed from `rms` to `reasons` for CLI, library, and package.

So the original design rationale is: **after the rename to `reasons`, keep `reasons_lib` importable for existing callers.** It is not a “rename in progress” so much as a **completed rename with a long-lived compatibility alias**. There is no evidence in the observations of an active deprecation or removal plan.

It is also not distribution convenience. The PyPI/distribution name is `ftl-reasons` (`pyproject.toml:5`), while console scripts target `reasons.cli:main` and `reasons.mcp_server:main` (`pyproject.toml:26-27`). `reasons_lib` does not help map `ftl-reasons` to an import name; it only preserves the old import path. `pyproject.toml:30` explicitly ships both packages:

```toml
packages = ["reasons", "reasons_lib"]
```

Finally, there are **zero observed internal imports of `reasons_lib`**. The `reasons_lib` import-usage search returned `total_count: 0`, while imports of `reasons` are pervasive. That means `reasons_lib` exists purely for external/legacy compatibility, not because the codebase itself needs it.

What the observations do not show is the exact intended lifetime of the shim: whether it is deprecated, whether warnings are emitted, or when/if it will be removed. That would require git history, release notes, or issue/PR context.

## Topics to Explore

- [file] `CLAUDE.md` — Project structure notes explicitly call `reasons_lib` a backwards-compat shim.
- [file] `reasons_lib/api.py` — One-line wildcard re-export; check whether the full public API is mirrored.
- [file] `CHANGELOG.md` — The `0.1.0` and `0.3.0` entries document the old `reasons_lib.api` path and the rename.
- [general] `reasons_lib deprecation status` — Search issues, release notes, and code for warnings or a removal plan.
- [file] `pyproject.toml` — Lines 26-30 show console scripts and explicit inclusion of both packages.

## Beliefs

- `reasons-lib-reexports-reasons` — `reasons_lib` modules contain only wildcard re-exports from corresponding `reasons` modules, not independent code.
- `reasons-lib-has-no-internal-consumers` — No repository code imports `reasons_lib`; the observed usage count is zero.
- `setuptools-includes-reasons-lib-in-distribution` — `pyproject.toml:30` explicitly packages both `reasons` and `reasons_lib`.
- `reasons-lib-api-predates-reasons-package-rename` — The `0.1.0` changelog identifies the Python API layer as `reasons_lib.api`; `0.3.0` records the rename to `reasons`.
- `console-scripts-bypass-reasons-lib` — The `reasons` and `reasons-mcp` entry points target `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`.
