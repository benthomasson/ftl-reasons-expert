---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Decide the removal timeline for the shim based on external usage evidence plus the package's minimum-supported-version policy.

## Decision

Do **not** remove `reasons_lib` in the current `0.59.0` line. The repository contains a shim, but the observations do not provide enough external-usage evidence or an explicit package backward-compatibility policy to justify a removal version/date.

The only defensible timeline is:

1. **Now (`0.59.x`)**: keep `reasons_lib`.
2. **Next deprecation release**: add an explicit `DeprecationWarning` and changelog entry before removal.
3. **Earliest removal candidate**: only after the warning has shipped for at least one minor release and external usage evidence shows no meaningful `reasons_lib` usage, or after the project defines a support window.
4. **If external usage is unknown**: keep the shim indefinitely.

A reasonable conditional candidate would be: deprecate in `0.60.0`, then consider removal no earlier than `0.61.0` only if external evidence is zero. But that is not currently supported by the observations.

## Why the observations are insufficient

### The shim exists and is broad

`reasons_lib/__init__.py:1` says:

> Backwards-compatibility shim — use `import reasons` instead.

and line 2 re-exports with:

```python
from reasons import *  # noqa: F401,F403
```

The same pattern exists across many modules, e.g. `reasons_lib/api.py:1`, `reasons_lib/ask.py:1`, `reasons_lib/cli.py:1`, etc. So this is not a single accidental alias; it is a deliberate compatibility package.

`pyproject.toml` also still packages both:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

and the console scripts target the new package:

```toml
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

So the new package is already the primary import path, but `reasons_lib` remains installed and importable.

### There is no deprecation warning on the shim

The shim files shown only contain docstrings and re-export code. There is no `DeprecationWarning`, `warnings.warn`, or equivalent in `reasons_lib/__init__.py`. The deprecation-related matches in the codebase are unrelated, such as CLI aliases in `reasons/cli.py:3402` and `reasons/cli.py:4300`, or `_warn_regex_experimental` in `reasons/api.py:3715`.

That means users of `reasons_lib` currently get no runtime signal that the package is deprecated.

### In-repo usage is zero, but external usage is unknown

`find_reasons_lib_usages` reports:

```json
"usages": [],
"total_count": 0
```

That is useful: the project itself does not import `reasons_lib`. But it does **not** answer the removal question, because the risk is external consumers importing `reasons_lib`. Missing evidence includes:

- PyPI download statistics for `ftl-reasons`
- GitHub code search / dependent repositories using `import reasons_lib`
- Downstream issue reports or migrations
- Documentation/tutorial usage outside this repo
- Any telemetry or user feedback

PyPI download counts would still be weak evidence because they do not show which module was imported.

### Documentation says “backwards compat” but sets no timeline

`CLAUDE.md:24` describes `reasons/` as importable as `import reasons` and “also aliased as reasons_lib for backwards compat.”

`CLAUDE.md:35` says:

> `reasons_lib/` — backwards-compat shim — re-exports from `reasons/`

`CHANGELOG.md:136` mentions the old API layer:

> Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers

But the changelog does not contain a deprecation notice or removal timeline for `reasons_lib`. The latest changelog entry shown is `0.18.0`, while `pyproject.toml` says `version = "0.59.0"`, so the changelog is also not a reliable current policy source in these observations.

### Minimum-supported-version policy does not decide shim removal

`pyproject.toml` states:

```toml
requires-python = ">=3.10"
```

That is a Python runtime support constraint. It does **not** specify how long deprecated import paths must remain available. A package can support Python `>=3.10` while removing a deprecated alias in a future release. Conversely, supporting Python `>=3.10` does not require keeping `reasons_lib` forever.

If the team intends “minimum-supported-version policy” to mean “support the last N minor releases” or “remove aliases only on a major release,” that policy is not present in the observed files. Without it, the only safe conclusion is: **keep the shim until a policy and external-usage evidence exist**.

## Recommended removal criteria

Before assigning a removal version, require all of the following:

1. A deprecation warning has existed in `reasons_lib/__init__.py` and relevant submodules for at least one release cycle.
2. A changelog entry explicitly says `reasons_lib` is deprecated and names the replacement.
3. External usage evidence has been checked through PyPI stats, GitHub code search, issue reports, or telemetry.
4. The project documents whether removals happen on minor or major releases.
5. If external usage remains nonzero or unknown, keep the shim.

## Topics to Explore

- [file] `pyproject.toml` — Confirms package metadata, `requires-python`, entry points, and that both `reasons` and `reasons_lib` are still packaged.
- [file] `reasons_lib/__init__.py` — Shows the shim implementation and that no `DeprecationWarning` is currently emitted.
- [file] `CHANGELOG.md` — Needs a proper deprecation entry and a removal timeline; current entries do not define one.
- [general] `external-usage-evidence` — Collect PyPI/GitHub/issue-report evidence for real `reasons_lib` consumers before removal.
- [general] `package-deprecation-policy` — Define whether breaking removals happen on minor or major releases and how long aliases are supported.

## Beliefs

- `reasons-lib-shim-re-exports-reasons` — `reasons_lib/__init__.py` uses `from reasons import *` to re-export the new package.
- `reasons-lib-has-no-deprecation-warning` — The observed shim files contain docstrings and re-exports but no `DeprecationWarning` call.
- `pyproject-includes-both-packages` — `pyproject.toml` packages both `reasons` and `reasons_lib`.
- `entry-points-target-new-package` — The `reasons` and `reasons-mcp` console scripts point to `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`.
- `requires-python-does-not-specify-shim-removal-window` — `requires-python = ">=3.10"` constrains Python runtime support but does not define how long `reasons_lib` must remain available.
