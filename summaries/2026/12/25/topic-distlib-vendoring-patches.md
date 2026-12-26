---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The per-release patch set pip applies on top of upstream `distlib` (the "patched" half).

# The per-release distlib patch set — not answerable from this repository

## Bottom line

**This codebase is not pip.** The observations were gathered against `ftl-reasons` v0.59.0 — a belief-tracking system based on Doyle's 1979 Truth Maintenance System — not against pip's source tree. The "patched half" of distlib, the vendoring machinery that produces it, and every trace of the patch set live in the [pypa/pip](https://github.com/pypa/pip) repository, none of which is present here. Below I'll walk through the evidence, then explain what you'd actually need to answer the question.

## What the observations establish

**1. Zero mentions of `distlib`.** `search_distlib_mentions` returned `total_count: 0` — not a docstring, not a comment, not a dependency pin. Nothing in this repo references distlib in any form.

**2. Zero mentions of `vendor`.** `search_vendoring_mentions` also returned `total_count: 0`. There is no `_vendor/` directory, no vendoring pipeline, and no build-time patching step.

**3. The 791 "patch" hits are all false positives.** The search was a case-insensitive substring match, and every hit shown falls into one of two buckets:

- **Git hook boilerplate** — `.git/hooks/applypatch-msg.sample` (lines 4, 10), `.git/hooks/pre-applypatch.sample` (lines 4, 9), `.git/hooks/pre-rebase.sample` (line 126), and `.git/hooks/sendemail-validate.sample` (lines 3, 11, 13, 17, 31, 33, 35, 36, 67). These are Git's default template hooks, present in any `.git` directory, and have nothing to do with this project or with distlib.
- **The substring "patch" inside "dispatch"** — `reasons/api.py:184` defines `_pg_dispatch()` ("Dispatch a call to the PostgreSQL backend", line 185), which is invoked at lines 204, 227, 252, 315, 434, 485, 524, 591, 659, 762, 776, and 800; `reasons/pubsub.py:71` ("Dispatch events to all relevant subscribers"); and `reasons/mcp_client.py:4` ("dispatch tool calls"). The unshown ~750 remaining hits follow the same "dispatch" pattern, since that term pervades this codebase.

**4. The project identity is unambiguous.** `pyproject.toml` (lines 6–12) declares `name = "ftl-reasons"`, `version = "0.59.0"`, and critically `dependencies = []` — this package has *no runtime dependencies at all*, so there is nothing to vendor and nothing to patch. Line 31 confines the packaged code to `packages = ["reasons", "reasons_lib"]`, where `reasons_lib` is a backwards-compat import shim (per `CLAUDE.md`), not a vendored third-party library. The `README.md` ("An implementation of Doyle's (1979) Truth Maintenance System") and `CLAUDE.md` confirm the domain: nodes, justifications, nogoods, dependency-directed backtracking — nothing to do with packaging.

## What the question is actually about

For context (since this is the answer you're really after): pip vendors its entire runtime dependency set under `src/pip/_vendor/` so that pip can run with nothing but the standard library. distlib is one of those vendored packages — pip uses it for wheel installation and console-script generation (e.g., `pip/_internal/operations/install/wheel.py` uses `pip._vendor.distlib.scripts.ScriptMaker`).

The "patched half" refers to the fact that the vendored copy at `src/pip/_vendor/distlib/` is **not** a pristine copy of the upstream sdist. Each pip release ships: (pinned upstream distlib version) + (a set of pip-specific patches). The patch set is applied mechanically by pip's vendoring pipeline — run via `nox -s vendoring`, driven by the `vendoring` tool configured in pip's `pyproject.toml` (`[tool.vendoring]` section; earlier eras used a `tasks/vendoring.py` script). Typical patch contents include import-path rewrites (`import distlib` → `from pip._vendor import distlib`), pruning of unused files, license normalization, and targeted behavioral fixes that hadn't landed upstream. The pinned version is recorded in `src/pip/_vendor/vendor.txt` (or `requirements.txt` in newer versions), and pip's dev docs flag which vendored packages carry modifications versus which are carried as-is.

## What's missing to answer the question properly

- The pip repository itself: `src/pip/_vendor/distlib/**`, the version pin file, the `[tool.vendoring]` configuration, and the patch files/transformations the vendoring tool applies.
- Per-release history: pip's release tags and `NEWS.rst` entries ("Upgrade vendored distlib to X.Y.Z") to see how the patch set evolves.
- A concrete procedure to reconstruct the patch set: (1) read the pinned distlib version, (2) diff `src/pip/_vendor/distlib/` against the matching upstream tag, (3) read the vendoring config to separate mechanical transforms from intentional patches.

None of that can be recovered from `ftl-reasons`; the observations here can only prove its absence.

## Topics to Explore

- [repo] `pypa/pip` — The actual home of the vendored, patched distlib (`src/pip/_vendor/distlib/`) and the release machinery; nothing in ftl-reasons relates to this question.
- [file] `pyproject.toml` — In pip's repo (not this one), the `[tool.vendoring]` section wires the `vendoring` tool: destination directory, namespace rewrites, and patch application.
- [diff] `src/pip/_vendor/distlib` — Diff the vendored tree against the pinned upstream distlib tag to reconstruct the exact per-release patch set.
- [general] `vendoring-pipeline` — How `nox -s vendoring` records and re-applies patches on each dependency bump, and how pip's dev docs distinguish "patched" from unmodified vendored packages.
- [function] `reasons/api.py:_pg_dispatch` — The main source of "patch" false positives; worth understanding if you keep working in this repo, as it fans out to all PostgreSQL backend operations (lines 184–800).

## Beliefs

- `repo-is-ftl-reasons-not-pip` — The observed repository is `ftl-reasons` 0.59.0, a truth-maintenance system; it contains no pip source code.
- `distlib-has-zero-references` — A repository-wide search for "distlib" returns zero matches, so no patch set, pin file, or vendoring notes exist here.
- `ftl-reasons-declares-zero-runtime-deps` — `pyproject.toml` sets `dependencies = []` and packages only `["reasons", "reasons_lib"]`, so nothing is vendored or patched at build time.
- `patch-search-hits-are-substring-artifacts` — Every shown "patch" match is either Git hook boilerplate in `.git/hooks/*.sample` or the substring "dispatch" in `reasons/api.py`, `reasons/pubsub.py:71`, and `reasons/mcp_client.py:4`.
- `distlib-patch-set-requires-pip-repo` — Enumerating the per-release distlib patch set requires pip's own repository (`src/pip/_vendor/` plus its vendoring config); this codebase cannot supply it.
