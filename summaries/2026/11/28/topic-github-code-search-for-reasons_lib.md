---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: External-repo check that the codebase itself cannot perform; find `from reasons_lib.* import` in downstream projects before breaking them.

# External-repo check: find `from reasons_lib.* import` in downstream projects

## What this check is and why it can't be done here

`reasons_lib` is a **backwards-compatibility shim** shipped as a first-class package in this distribution. `pyproject.toml` line 31 lists it alongside the real package:

```toml
packages = ["reasons", "reasons_lib"]
```

Every shim module is a one-liner re-export. `reasons_lib/__init__.py:2` is:

```python
from reasons import *  # noqa: F401,F403
```

And the ten-plus sibling shims (visible in `grep_reasons_imports`) follow the same pattern:

| Shim file | Line 2 |
|---|---|
| `reasons_lib/api.py` | `from reasons.api import *` |
| `reasons_lib/ask.py` | `from reasons.ask import *` |
| `reasons_lib/build_wiki.py` | `from reasons.build_wiki import *` |
| `reasons_lib/check_stale.py` | `from reasons.check_stale import *` |
| `reasons_lib/cli.py` | `from reasons.cli import *` |
| `reasons_lib/cluster.py` | `from reasons.cluster import *` |
| `reasons_lib/compact.py` | `from reasons.compact import *` |
| `reasons_lib/contradictions.py` | `from reasons.contradictions import *` |
| `reasons_lib/derive.py` | `from reasons.derive import *` |
| `reasons_lib/export_card.py` | `from reasons.export_card import *` |
| `reasons_lib/export_markdown.py` | `from reasons.export_markdown import *` |
| `reasons_lib/hf.py` | `from reasons.hf import *` |
| `reasons_lib/import_agent.py` | `from reasons.import_agent import *` |

The reader's goal — "**find `from reasons_lib.* import` in downstream projects before breaking them**" — is a **usage audit that the repo cannot perform on itself**, because:

1. **No internal consumer exists.** `grep_reasons_lib_imports` (pattern `from reasons_lib`) returned `total_count: 0` across the whole repo. The only files that mention `reasons_lib` at all (`grep_reasons_lib_text`, 17 matches) are non-code artifacts:
   - `CHANGELOG.md:136` — historical note ("Python API layer (`reasons_lib.api`)…")
   - `CLAUDE.md:24` — package alias documentation
   - `CLAUDE.md:35` — "backwards-compat shim — re-exports from reasons/"
   - `pyproject.toml:31` — packaging declaration
   - `.forge/proposed-entries.json:2-14` — index of generated doc entries
2. **Therefore any live `from reasons_lib …` import is, by definition, external.** Internal greps are necessary to prove the shim is unused here, but they are **not sufficient** to know whether it is safe to delete or drop from `[tool.setuptools] packages`. The signal exists only outside this repository.
3. **No deprecation gate is in place.** `grep_downstream_breaking` (`downstream|deprecat|breaking`) found only:
   - `reasons/report_gated.py:24` — unrelated prose ("downstream impact")
   - `reasons/api.py:4349` — the literal string `'deprecated'` in a stop-word set
   - `reasons/cli.py:3211` / `reasons/cli.py:4027` — deprecated CLI aliases (`--domain-id`, `research`)

   There is **no `DeprecationWarning` in any `reasons_lib/*.py` shim**, and no removal timeline in the changelog. Downstream users currently have zero runtime signal that `reasons_lib` is on the chopping block.

## What the check actually needs to do

Because the codebase is blind to its own downstream, the check must run **out of tree**:

1. **Search external code hosts.** Query GitHub / GitLab / Bitbucket / your org's code search for:
   - `from reasons_lib` (imports of the package root)
   - `import reasons_lib` (module-style imports)
   - `reasons_lib.api`, `reasons_lib.ask`, `reasons_lib.cli`, … (submodule usage — this determines which shims must survive longest)
2. **Enumerate PyPI consumers of `ftl-reasons`.** `pyproject.toml` publishes this as `ftl-reasons` at version `0.58.0`. Use a dependents index (libraries.io, deps.dev, GitHub dependency graph) to list packages that pin `ftl-reasons`. Any of those may pin `ftl-reasons` *and* import via `reasons_lib.*`.
3. **Distinguish symbol-level from module-level usage.** A downstream `from reasons_lib.api import something` only breaks if `something` was moved; a downstream `from reasons_lib import _STOP_WORDS` (there is precedent inside `reasons/pg.py:943` doing `from reasons.api import _STOP_WORDS`) would break if a private symbol is dropped from the real module. The shim's `import *` only re-exports whatever is public in `reasons.api`, so anything downstream imported that is *not* in the target's `__all__`/public namespace never actually worked through the shim — a subtle trap.
4. **Record the inventory before any changelog entry.** The `.forge/proposed-entries.json` already tracks one doc entry per shim (`reasons_lib-__init__`, `-api`, `-cli`, `-compact`, `-derive`, `-import_agent`, `-network-*`, `-storage`, etc.), so this metadata is the closest thing to an internal census. It is a doc-generation artifact, not a usage list — do not treat it as evidence of zero or non-zero external adoption.

## Failure modes if you skip this step

- **Deleting `reasons_lib/` or removing it from `pyproject.toml:31`** silently breaks every downstream `from reasons_lib.api import …` with `ModuleNotFoundError` on next upgrade.
- **Renaming symbols in `reasons.*` without mirroring them in the shim** breaks the `from reasons.<X> import *` chain at `reasons_lib/<X>.py:2`.
- **Adding a `DeprecationWarning` now** is low-risk (warnings are ignored by default in many CI setups) and is the correct next step *before* removal — currently missing entirely.
- **Releasing 0.58.0 with no deprecation path** means downstream users discover the breakage from a failed `pip install` resolution, not from a warning.

## What the observations do not provide

- Any list of external repositories, PyPI dependents, or download counts.
- Any statement of **which symbols** downstream consumers pull from `reasons_lib.*`, so we cannot quantify blast radius.
- Any confirmation that the shim is *intentionally* permanent vs. scheduled for removal — the docstrings say "use `import reasons` instead" but no version, no warning, no `__all__` narrowing.
- The remaining ~9 lines of `CHANGELOG.md` (only 120 of 140 lines were returned) — the rename entry from `rms` → `reasons` at v0.3.0 (`CHANGELOG.md` visible content) does **not** explicitly document the `reasons_lib` shim's introduction or its removal plan.

## Topics to Explore

- [general] `external-reason-lib-usage-search` — Run GitHub/GitLab code search for `from reasons_lib`, `import reasons_lib`, and `reasons_lib.` across orgs and public repos; this is the only way to satisfy the "downstream projects" half of the check.
- [file] `reasons_lib/__init__.py` — Confirm there is no `DeprecationWarning` and no `__all__`; this is the file whose removal would break the most downstream code first.
- [file] `pyproject.toml` — Lines around 31 (`[tool.setuptools] packages`) are the packaging contract that keeps the shim installable; dropping `reasons_lib` here is the concrete "break."
- [general] `pypi-ftl-reasons-dependents` — Use deps.dev / libraries.io to enumerate packages depending on `ftl-reasons`; candidates for `from reasons_lib.* import`.
- [file] `.forge/proposed-entries.json` — Lists the 17 shim/doc entries known to the diary pipeline; useful as a starting inventory of submodules whose downstream usage must be checked.

## Beliefs

- `reasons_lib-is-a-backwards-compat-shim` — `reasons_lib/__init__.py:2` does `from reasons import * # noqa: F401,F403`, re-exporting the real package.
- `reasons_lib-has-one-shim-per-reasons-submodule` — Every shim file (e.g. `reasons_lib/api.py:2`, `reasons_lib/cli.py:2`, `reasons_lib/import_agent.py:2`) mirrors a `reasons.<name>` module with a star re-export.
- `reasons_lib-has-no-internal-importers` — `grep_reasons_lib_imports` returned `total_count: 0`, so all `from reasons_lib …` imports must originate outside this repo.
- `pyproject-ships-reasons_lib` — `pyproject.toml:31` includes `reasons_lib` in `[tool.setuptools] packages`, so the shim is published in the `ftl-reasons` distribution.
- `reasons_lib-shim-lacks-deprecation-warning` — No `warnings.warn`/`DeprecationWarning` appears in any shim; the only signal is the docstring phrase "Backwards-compatibility shim".
- `reasons_lib-doc-mentions-confined-to-non-code` — The 17 mentions of `reasons_lib` are limited to `CHANGELOG.md`, `CLAUDE.md`, `pyproject.toml`, and `.forge/proposed-entries.json`; there is no runtime usage inside the codebase.
