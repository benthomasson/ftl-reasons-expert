---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Why `pip._vendor.distlib` exists and how `pip._vendor` packages are pinned/patched, since the runtime behaviour comes from the vendored copy, not upstream distlib

# Why `pip._vendor.distlib` exists — what these observations can and cannot tell us

## Short answer

**The observations are insufficient to answer this question.** The codebase captured above is **not pip** — it is `ftl-reasons` (see `pyproject.toml`: `name = "ftl-reasons"`, `version = "0.59.0"`, `description = "Reasons — automatic belief retraction and dependency-directed backtracking"`). Every probe for vendoring artifacts came back empty:

- `check_for_vendored_pip_directory` → `"Directory not found: src/pip/_vendor"`.
- `find_vendor_and_distlib_references` on `pip\._vendor|_vendor|distlib|vendored|vendoring` → **0 matches, total_count: 0**.
- `search_python_files_for_vendoring_logic` matched only incidental tokens — `pin` from `reasons/check_quotes.py` (pinned source lines), `mapping` from `reasons/import_beliefs.py`, `props.items()` from `reasons/ask.py` — none of which are vendoring logic.
- `search_ci_workflows_for_vendoring` → 0 matches.
- `search_docs_for_vendoring_policy` found only `pin-lines` in `README.md` (a feature of this belief system, unrelated to dependency pinning).

There is no `pip/`, no `distlib/`, and no `_vendor/` subtree anywhere in the top-level layout (`reasons/`, `reasons_lib/`, `tests/`, `.claude/skills/reasons/`).

## What the observations do establish

- `pyproject.toml` (35 lines) declares **no runtime dependencies** (`dependencies = []`) and lists only two packages to publish: `packages = ["reasons", "reasons_lib"]`. There is no `setuptools-scm`, no vendoring tooling, and no dependency on `pip` here.
- `tests/` contains 100+ pytest files (e.g. `test_ask.py`, `test_derive.py`, `test_dialectical.py`, `test_check_stale_pinned_lines.py`) — again, all belief-retraction tests, none touching packaging.
- The `.claude/skills/reasons/SKILL.md` file is the only doc-side artifact surfaced, and it belongs to this project, not pip.

So the runtime behaviour you're asking about (`distlib` shadowed by `pip._vendor.distlib`) is governed by the **pip source tree**, which simply isn't present in this repository.

## What pip actually does (background — not verifiable from these observations)

For context only — nothing below is evidenced by the observations:

- `pip._vendor.distlib` exists because pip uses `distlib` internally (Wheel handling, `distlib.metadata`, `distlib.scripts`, `distlib.util`) to give a consistent, pinned behaviour regardless of what the host environment has installed. By importing `pip._vendor.distlib` instead of a top-level `distlib`, pip controls the exact version and patches that ship with it.
- Pinning is usually recorded in a manifest such as `src/pip/_vendor/vendor.txt` (and README docs under `src/pip/_vendor/README.rst`), and updated by scripts under `tools/` or `nox -s vendoring` — none of which exist here.
- Patches to the vendored copy live as small diffs on top of the upstream release so that pip can ship security/logic fixes faster than upstream releases.

To answer your specific question — *which* distlib version is pinned and *which* patches pip carries — you need those files, and they are absent from this snapshot.

## What is missing to answer the question

1. The pip source tree itself (upstream: `pypa/pip`), specifically `src/pip/_vendor/`.
2. The vendoring manifests — `src/pip/_vendor/vendor.txt`, `src/pip/_vendor/README.rst`, and the `_vendor/__init__.py` "vendoring shim" that rewrites imports.
3. The patch record for distlib — either released as vendored diffs in the pip repo, or documented in `news/`/`docs/html/development/vendoring-policy.rst`.
4. CI config or `noxfile.py` that pins the vendoring toolchain (the search returned 0 matches for `vendor` in the workflows).

If you point the probes at a pip checkout, I can explain the exact pinned `distlib` version and every patch pip applies to it.

## Topics to Explore

- [repo] `pypa/pip` — The canonical source where `src/pip/_vendor/distlib` and its pin manifest live.
- [general] `pip-vendoring-policy` — The rules pip follows for when and how to vendor a third-party dependency (in `docs/html/development/vendoring-policy.rst` upstream).
- [general] `vendor-txt-manifest` — The `src/pip/_vendor/vendor.txt` file that records every pinned upstream version — the definitive answer for the "pinned" half of the question.
- [general] `distlib-vendoring-patches` — The per-release patch set pip applies on top of upstream `distlib` (the "patched" half).
- [file] `pyproject.toml` — Confirms this snapshot is `ftl-reasons` (0 runtime deps, `packages = ["reasons", "reasons_lib"]`) and therefore cannot describe pip's vendoring.

## Beliefs

- `ftl-reasons-is-a-belief-retraction-system` — `pyproject.toml` declares `name = "ftl-reasons"` with description "automatic belief retraction and dependency-directed backtracking", not pip.
- `pyproject-declares-zero-runtime-dependencies` — `[project] dependencies = []` in `pyproject.toml`, so no `distlib` or `pip` dependency is declared here.
- `reasons-and-reasons-lib-are-the-only-published-packages` — `[tool.setuptools] packages` lists exactly `["reasons", "reasons_lib"]`; there is no vendored subpackage.
- `codebase-contains-no-vendored-pip-tree` — `src/pip/_vendor` does not exist in the inspected layout, and the pattern `pip\._vendor|distlib|vendored|vendoring` returns 0 matches across the repo.
- `reasons-cli-entry-point-maps-to-reasons-cli-main` — `[project.scripts]` in `pyproject.toml` binds `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
