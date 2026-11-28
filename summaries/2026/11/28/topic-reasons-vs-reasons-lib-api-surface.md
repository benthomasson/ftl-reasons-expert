---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Determine whether `reasons_lib` is meant as a public compatibility namespace or legacy alias.

## Explanation

**Short answer:** `reasons_lib` is a **legacy alias** whose sole purpose is to keep old import paths working. It is packaged as a public compatibility namespace (so external consumers still resolve `import reasons_lib`), but the canonical, intended namespace is `reasons`.

### Evidence from the shim itself

- `reasons_lib/__init__.py` (3 lines) is a pure pass-through. Its docstring reads: *"Backwards-compatibility shim — use `import reasons` instead."* The only executable statement is `from reasons import *  # noqa: F401,F403`.
- `reasons_lib/api.py` (3 lines) mirrors that pattern: *"Backwards-compatibility shim — use `from reasons.api` instead."* followed by `from reasons.api import *`.
- There is no logic, no `__all__`, no version constant, and no additional exports in either shim — they are transparent re-exports.

### Evidence from the canonical package

- `reasons/__init__.py` (59 lines) is the real implementation. It defines the dataclasses `Justification`, `Node`, and `Nogood` directly, plus the imports (`from dataclasses import dataclass, field`) needed to make them work.
- `pyproject.toml` line 31 (`packages = ["reasons", "reasons_lib"]`) ships **both** packages in the wheel. That is the strongest signal that `reasons_lib` is treated as a real, installable public surface — not merely an internal refactor artifact. It would not be packaged if it were dead code.

### Evidence from usage

- `grep_reasons_lib_in_python` returns **0 matches** across all Python sources.
- `grep_reasons_lib_imports_in_tests` returns **0 matches** — no test imports `reasons_lib`.
- This means the shim is never exercised internally; it exists only to satisfy external importers.

### Evidence from documentation (and a contradiction)

- `CLAUDE.md:24` calls it *"also aliased as reasons_lib for backwards compat"* — clearly a legacy alias.
- `CLAUDE.md:35` calls it *"backwards-compat shim — re-exports from reasons/"* — same conclusion.
- `CHANGELOG.md:136`, however, describes `reasons_lib.api` as *"the Python API layer … returning dicts for CLI and tool-call consumers."* That entry is a historical record: it reflects a time when `reasons_lib.api` **was** the canonical import path. The subsequent rename to `reasons.api` left `reasons_lib.api` behind as the shim we see today.

### Nuance: "public compatibility namespace" vs. "legacy alias"

These aren't mutually exclusive, and the codebase is deliberately both:

1. **It is a legacy alias** — the target it aliases (`reasons`) is the canonical name, and the shim exists only because the old name was used before.
2. **It is a public compatibility namespace** — `pyproject.toml` packages it, meaning downstream users who wrote `import reasons_lib` will still succeed after upgrading. It was clearly never intended to be reclaimed as the "real" home of the API (no `__all__`, no version, no logic).

So the correct framing is: **`reasons_lib` is a shipped, public-facing compatibility namespace whose purpose is legacy-alias duty.** New code should import `reasons` / `reasons.api`.

### One side observation worth flagging

Because `reasons/__init__.py` does not appear to define `__all__`, the `from reasons import *` statement in `reasons_lib/__init__.py` will also bind `dataclass` and `field` into the `reasons_lib` namespace (`reasons_lib.dataclass == dataclasses.dataclass`). That is harmless but not typical. It is *not* evidence that `reasons_lib` is a canonical namespace — only that the shim re-export is slightly broader than intended.

### Missing observations (if you want to close the loop)

- The contents of `reasons/api.py` (to confirm the public API surface being re-exported).
- Any `__all__` definition on `reasons/__init__.py` or `reasons/api.py`.
- Changelog entries around the rename (`reasons_lib` → `reasons`) and the version where it occurred.
- Any PyPI metadata / historical release notes for `ftl-reasons` that confirm `reasons_lib` was once the public name.

## Topics to Explore

- [file] `reasons/api.py` — Defines the actual public Python API; confirms what the `reasons_lib.api` shim is passing through.
- [file] `pyproject.toml` — The `[tool.setuptools].packages` list on line 31 proves `reasons_lib` is shipped, not just an internal leftover.
- [general] `reasons_lib-to-reasons-rename` — Search `CHANGELOG.md` around line 136 and git history to find the version where the canonical import switched from `reasons_lib` to `reasons`.
- [general] `star-import-surface` — Check whether `reasons/__init__.py` defines `__all__`; if not, `reasons_lib.dataclass` and `reasons_lib.field` are unintentionally exposed.

## Beliefs

- `reasons-lib-reexports-reasons` — `reasons_lib/__init__.py` and `reasons_lib/api.py` contain no logic; they only execute `from reasons import *` and `from reasons.api import *` respectively.
- `reasons-is-canonical-namespace` — The concrete implementation (`Justification`, `Node`, `Nogood` dataclasses) lives entirely in `reasons/__init__.py`; `reasons` is the intended public import.
- `reasons-lib-is-packaged-with-reasons` — `pyproject.toml` lists both `reasons` and `reasons_lib` in `[tool.setuptools].packages`, so the shim ships in every wheel and is a public compatibility surface.
- `reasons-lib-not-used-in-repo` — Neither Python sources nor tests in this repository import `reasons_lib`, confirming it exists only for external backwards compatibility.
- `changelog-contradicts-current-docs` — `CHANGELOG.md:136` describes `reasons_lib.api` as the API layer while `CLAUDE.md:24,35` call it a backwards-compat shim, indicating a historical rename from `reasons_lib` to `reasons`.
