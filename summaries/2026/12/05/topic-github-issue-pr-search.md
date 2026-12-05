---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Search issues/PRs for `reasons_lib`, `backwards compat`, and the 0.3.0 rename; the external-user motivation is likely there.

# Searching for `reasons_lib`, backwards compat, and the 0.3.0 rename

## TL;DR — the search you asked for hasn't been run

The observations you supplied are all **local-file** searches (`find_reasons_lib_mentions`, `find_backwards_compat_mentions`, `find_030_rename_mentions`). No GitHub issue or PR search results are included. So the specific hypothesis — *"the external-user motivation is likely in issues/PRs"* — **cannot be confirmed from this data**. What *is* in the observations lets us triangulate a plausible story, and points at exactly where to look next.

## What the local search actually establishes

### 1. The 0.3.0 rename was `rms` → `reasons`, motivated by an LLM ablation study — not by external users

`CHANGELOG.md` lines 106–110 (`## [0.3.0] - 2026-03-23`):

> - Renamed from `rms` to `reasons` (CLI, library, package) based on **5pp LLM accuracy improvement in ablation study**
> - Published to PyPI as `ftl-reasons`

So the *documented* motivation is an accuracy delta in a benchmark, not user pressure. Note the changelog frames this as `rms` → `reasons`; it does **not** mention `reasons_lib` at all.

### 2. `reasons_lib` predates the rename — it was the Python API name

`CHANGELOG.md` line 136 (the 0.1.0 entry):

> - Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers

So `reasons_lib` was the importable library name from day one, while `rms` was the CLI/package name. 0.3.0 unified *both* under `reasons`. That makes the shim a **preservation of the pre-0.3.0 import path** for anyone who wrote `from reasons_lib.api import ...`.

### 3. The shim itself is tiny and pure re-export

`reasons_lib/__init__.py` (3 lines):

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

Corroborated by `CLAUDE.md`:
- Line 24 — `reasons/` importable as `import reasons` (also aliased as `reasons_lib` for backwards compat)
- Line 35 — `reasons_lib/` backwards-compat shim — re-exports from `reasons/`

And it ships in the wheel: `pyproject.toml` line 31 — `packages = ["reasons", "reasons_lib"]`.

### 4. The `rename-reasons-lib-to-reasons` branch is the missing PR

`.git/packed-refs` line 100:

```
8a2b15362b483f3ae420085ad2fac92e2b64d1cf refs/remotes/origin/rename-reasons-lib-to-reasons
```

`.git/FETCH_HEAD` line 102 repeats it (against `github.com:benthomasson`). That branch name is *literally the thing you're trying to find a motivation for* — and its commit message / PR description are almost certainly where the "external-user" rationale lives, if it exists at all. Everything else in `.git/packed-refs` / `.git/FETCH_HEAD` (e.g. `fix-rename-project-id-to-domain-id`, the `.sample` hook files) is noise from `git grep` walking `.git/`.

## The gap — what the observations do **not** give us

1. **No issue/PR bodies.** The claim "external-user motivation is likely there" is unverified. Neither the CHANGELOG nor CLAUDE.md says a user asked for the shim; the only stated motivation (5pp ablation) applies to the `rms → reasons` rename, not the `reasons_lib` shim.
2. **No CHANGELOG entry for the shim.** `CHANGELOG.md` tops out at 0.18.0; `pyproject.toml` line 6 says version `0.59.0`. The shim's introduction and any planned removal point are not documented in the file we were shown. So even the *timing* of the `reasons_lib → reasons` rename relative to 0.3.0 is inferred, not established.
3. **No visibility into what `from reasons import *` actually exports.** The shim's correctness depends on `reasons/__init__.py` not having an `__all__` restriction, and on submodule-level imports like `reasons_lib.api` continuing to resolve. `read_reasons_init` shows 59 lines of dataclasses and **no `__all__`** — good sign, but submodules (e.g. `reasons_lib.api`) will *not* be re-exported by a package-level `import *`. That's a real compat risk worth noting.

## Answer to the literal question

- **0.3.0 rename** — yes, documented, at `CHANGELOG.md:106-110`; motivation stated as an LLM ablation study, **not** external users.
- **`backwards compat`** — only one textual hit (`CLAUDE.md:24`), plus the shim file itself.
- **`reasons_lib`** — 4 hits: `CHANGELOG.md:136` (original location), `CLAUDE.md:24,35` (shim docs), `pyproject.toml:31` (packaging).
- **External-user motivation** — **not in these observations**. Best lead: inspect commit `8a2b153` / branch `rename-reasons-lib-to-reasons`.

## Topics to Explore

- [general] `rename-reasons-lib-to-reasons` — Commit `8a2b153` on this branch (`packed-refs:100`) is the rename change itself; `git show 8a2b153` should contain the commit message that names the motivating issue/PR.
- [file] `.git/FETCH_HEAD` — Lists every fetched branch; confirms which remote (and which user fork) the `rename-reasons-lib-to-reasons` branch came from, so you know which GitHub org to search.
- [file] `CHANGELOG.md` — Not shown beyond 0.18.0; check entries between 0.3.0 and 0.59.0 for any mention of `reasons_lib`, shim, or deprecation timeline.
- [function] `reasons_lib/__init__.py` — Only `from reasons import *`; verify submodule paths like `reasons_lib.api` (referenced in `CHANGELOG.md:136`) still work, or the shim is incomplete for the documented pre-0.3.0 API surface.
- [general] `pypi-0.2.0-install-base` — The shim only protects users who installed 0.1.0/0.2.0 under the old import name. Check PyPI download stats for those versions to gauge whether the "external-user motivation" is real or hypothetical.

## Beliefs

- `reasons-lib-is-a-star-reexport-shim` — `reasons_lib/__init__.py` contains exactly one executable line, `from reasons import *`, making it a pure alias rather than an independent implementation.
- `both-reasons-and-reasons-lib-ship-in-wheel` — `pyproject.toml:31` lists both packages, so the shim is distributed, not dev-only.
- `reasons-lib-precedes-reasons-rename` — `CHANGELOG.md:136` (0.1.0) records `reasons_lib.api` as the original Python API surface, which the 0.3.0 rename superseded.
- `0-3-0-rename-motivated-by-llm-ablation` — `CHANGELOG.md:108` attributes the `rms` → `reasons` rename to a 5pp LLM accuracy improvement, not to external-user requests.
- `reasons-lib-removal-timeline-is-undocumented` — No CHANGELOG entry between 0.3.0 and 0.18.0 mentions the shim or a planned deprecation/removal.
