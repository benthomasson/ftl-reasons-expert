---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Decide whether to keep, formally deprecate with `DeprecationWarning`, or delete the shim in the next release.

## Decision: formally deprecate the shim now, delete it after a deprecation cycle

The `reasons_lib` package is a pure compatibility shim:

- `reasons_lib/__init__.py:1-3` contains only the docstring and `from reasons import *`.
- `reasons_lib/api.py:1-3` contains only the docstring and `from reasons.api import *`.
- `pyproject.toml:31` still ships it via `packages = ["reasons", "reasons_lib"]`.
- The changelog records the `rms` -> `reasons` rename at `0.3.0`, but there is no recorded deprecation of `reasons_lib`.
- A repo-wide grep for `(from|import) reasons_lib` returned **zero** matches.
- A grep for `DeprecationWarning|warnings.warn` found no matches in the shims; the only deprecation mentions are CLI help aliases in `reasons/cli.py:3211` and `reasons/cli.py:4027`.

### Recommendation

**Do not keep it indefinitely without a warning, and do not delete it immediately.** Instead:

1. **In the next release, formally deprecate `reasons_lib` with `DeprecationWarning`.**
   - Add a warning in `reasons_lib/__init__.py` before the star import, e.g. warning that `reasons_lib` is deprecated and callers should use `reasons`.
   - Add a corresponding warning in `reasons_lib/api.py` for direct `reasons_lib.api` imports, or centralize the warning in `reasons_lib/__init__.py` if you want only one warning per process.
   - Keep the star imports working so existing users do not break immediately.
   - Add a changelog entry under the next release.
   - Add a test asserting that `import reasons_lib` / `from reasons_lib.api import ...` emits `DeprecationWarning` and still resolves the forwarded names.

2. **Delete the shim in the release after that**, assuming no unexpected external usage appears.
   - Remove `reasons_lib/__init__.py`.
   - Remove `reasons_lib/api.py`.
   - Remove `reasons_lib` from `pyproject.toml:31`.
   - Document the removal in the changelog.

### Why not keep?

Keeping the shim silently is the weakest option. It leaves a stale package in the distribution with no migration signal. Because `reasons_lib` is explicitly included in `pyproject.toml:31`, it is a shipped public compatibility surface, even if the repo itself no longer imports it.

### Why not delete immediately?

Internal usage is zero, but that only proves the current repository does not import `reasons_lib`. It does not prove external PyPI consumers do not use it. Since `reasons_lib` is packaged and has no existing `DeprecationWarning`, deleting it in the next release would be an abrupt breaking change.

### Missing evidence before immediate deletion

To justify immediate deletion, you would want at least one of:

- PyPI download/import telemetry showing no meaningful `reasons_lib` usage.
- A documented policy allowing this break in the next version.
- Confirmation that `reasons_lib` was never documented as a public import path.
- External issue/search evidence that no downstream users depend on it.

Based on the observed code alone, the safe engineering decision is: **deprecate now, delete later**.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The primary package-level shim that should emit the first `DeprecationWarning`.
- [file] `reasons_lib/api.py` — The submodule shim that forwards to `reasons.api`; decide whether it needs its own warning.
- [file] `pyproject.toml` — Line 31 controls whether `reasons_lib` is shipped; removing it is part of final deletion.
- [general] `reasons-lib-external-usage` — Check PyPI stats, docs, issues, and downstream references before deleting the shim.
- [file] `CHANGELOG.md` — Add the deprecation notice and later the removal notice under the correct release.

## Beliefs

- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py:2` does `from reasons import *`, so `import reasons_lib` forwards the public names from `reasons`.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py:2` does `from reasons.api import *`, so `reasons_lib.api` forwards to `reasons.api`.
- `pyproject-ships-reasons-lib` — `pyproject.toml:31` includes `reasons_lib` in `[tool.setuptools] packages`, so the shim is part of the distributed package.
- `no-internal-reasons-lib-imports` — The observed grep for `(from|import) reasons_lib` returned zero matches in the repository.
- `no-deprecation-warning-in-shims` — The observed grep for `DeprecationWarning|warnings.warn` found no matches in `reasons_lib`; the shim currently emits no runtime deprecation signal.
