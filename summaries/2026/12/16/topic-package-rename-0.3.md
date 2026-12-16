---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: The `rms` → `reasons` rename is the historical event that created this shim; its commit message explains the motivation

# The `rms` → `reasons` rename and the `reasons_lib` shim

## What the observations establish

The rename is documented as an explicit historical event in two places:

- **`CHANGELOG.md:109`** — under `## [0.3.0] - 2026-03-23`:
  > `- Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study`
- **`CLAUDE.md:98`** — the project's own notes restate the same motivation:
  > `- Tool name "reasons" chosen over "rms" based on 5pp accuracy improvement in ablation study`

So the "why" is clear: the rename was a **tool-naming decision driven by an ablation study** showing that the LLM worked ~5 percentage points more accurately when the tool/package was called `reasons` instead of `rms`. That is a strong hint that the initial `rms` name (described in `reasons/__init__.py:1` as "Reason Maintenance System — data model based on Doyle (1979)") was semantically correct but empirically bad for LLM tool-use.

The rename touched three surfaces simultaneously, per `CHANGELOG.md:109`: **CLI, library, and package**.

## What "created the shim" means concretely

The shim itself is tiny — the whole file is three lines:

- **`reasons_lib/__init__.py`**:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
  Its entire purpose is to let old code that did `import reasons_lib` or `from reasons_lib.api import ...` keep working after the canonical module became `reasons`.

For the shim to be usable by existing users, the package must still be **installed**, not just present in the source tree. That is enforced at build time:

- **`pyproject.toml:31`** — `packages = ["reasons", "reasons_lib"]`
  Both names are declared as distributable packages, so a `pip install ftl-reasons` still drops `reasons_lib` on disk and preserves the old import path.

The two complementary docs restate this contract:

- **`CLAUDE.md:24`** — `reasons/  # importable as import reasons (also aliased as reasons_lib for backwards compat)`
- **`CLAUDE.md:35`** — `reasons_lib/  # backwards-compat shim — re-exports from reasons/`

## A wrinkle worth flagging

The `CHANGELOG` at **`0.1.0`** already says the Python API layer was `reasons_lib.api` — so before the 0.3.0 project rename, the *module* name was already `reasons_lib`, and the project/package/CLI was `rms`. That means the `reasons_lib` shim sits at the intersection of two renames, not just one:

1. **`rms` → `reasons`** at 0.3.0 (project / CLI / package) — the event the CHANGELOG records with the 5pp motivation.
2. **`reasons_lib` → `reasons`** as a *module* rename — hinted at by the remote branch name in **`.git/packed-refs:100`** (`refs/remotes/origin/rename-reasons-lib-to-reasons`) and by the shim's own docstring in `reasons_lib/__init__.py:1` telling callers to use `import reasons`.

So the shim exists because `reasons_lib` used to be the canonical Python import even after the tool itself was rebranded — and it is now the compat layer for whichever call sites were written against the pre-`reasons` module name.

## What's missing from the observations

The user framing says "**its commit message explains the motivation**." The actual commit message is **not in the observations** — there is no `git log`, `git show`, or `COMMIT_EDITMSG` entry for the rename commit. What we do have are the *downstream* restatements of that motivation (CHANGELOG + CLAUDE.md), both of which quote the same "5pp LLM accuracy improvement in ablation study" rationale. If the exact wording (and any additional caveats in the body — sample size, model used, benchmark set) matters, the observations are insufficient; you'd need to pull the commit that introduced `CHANGELOG.md:109` or `reasons_lib/__init__.py`.

## Summary

- `rms` stood for "Reason Maintenance System" (`reasons/__init__.py:1`).
- In `0.3.0` the CLI, library, and PyPI package were renamed to `reasons` because an ablation showed a 5pp LLM accuracy gain (`CHANGELOG.md:109`, `CLAUDE.md:98`).
- The Python module previously `reasons_lib` was eventually renamed to `reasons`; `reasons_lib/__init__.py` was left behind as a one-line re-export shim so `import reasons_lib` still works.
- `pyproject.toml:31` keeps `reasons_lib` on the published package list so the shim actually ships.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire shim; read it to see how minimal the compat surface is (`from reasons import *`).
- [general] `git-log-rename-rms-to-reasons` — Run `git log -S "5pp LLM accuracy" -- CHANGELOG.md` to retrieve the actual commit message the user is referring to.
- [file] `CHANGELOG.md` — Compare the `0.1.0` entry (mentions `reasons_lib.api`) with the `0.3.0` entry (rename from `rms` to `reasons`) to untangle the two renames.
- [file] `pyproject.toml` — Line 31 (`packages = ["reasons", "reasons_lib"]`) is what makes the shim installable; confirm nothing else in packaging removes it.
- [general] `ablation-study-5pp` — The evidence behind the rename is only referenced here; the actual ablation data/scripts (if any) are not surfaced by these observations.

## Beliefs

- `rms-is-a-reason-maintenance-system` — The `reasons/__init__.py` module docstring names the system "Reason Maintenance System," which is the expansion of the `rms` acronym being renamed.
- `reasons-replaces-rms` — Per `CHANGELOG.md:109`, version 0.3.0 renamed the CLI, library, and package from `rms` to `reasons`.
- `rename-motivation-is-5pp-llm-accuracy` — Both `CHANGELOG.md:109` and `CLAUDE.md:98` cite a "5pp LLM accuracy improvement in ablation study" as the reason for choosing `reasons` over `rms`.
- `reasons-lib-is-a-shim-for-reasons` — `reasons_lib/__init__.py` re-exports everything from `reasons` via `from reasons import *` so old `import reasons_lib` call sites keep working.
- `pyproject-contains-reasons-lib-package` — `pyproject.toml:31` lists both `reasons` and `reasons_lib` under `[tool.setuptools] packages`, ensuring the shim is included in the published wheel.
