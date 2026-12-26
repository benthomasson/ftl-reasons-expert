---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The rules pip follows for when and how to vendor a third-party dependency (in `docs/html/development/vendoring-policy.rst` upstream).

# Pip's Vendoring Policy — The Observations Can't Answer This Question

**The short version:** these observations contain zero information about pip's vendoring policy, because this repository is not pip. The codebase described here is **`ftl-reasons`** — an implementation of Doyle's 1979 Truth Maintenance System. The file `docs/html/development/vendoring-policy.rst` lives in the upstream **pypa/pip** repository, and nothing resembling it exists in this tree.

## What the observations actually show

Every search aimed at this question came back empty:

- **`find_vendor_mentions_in_python`** — the substring `endor` (which would match `vendor`, `vendors`, `vendoring` in any normal casing) across the Python sources (`reasons/`, `reasons_lib/`): **0 matches**. There is no vendored code and no vendoring machinery anywhere in the Python tree.
- **`find_vendor_mentions_in_docs`** — the same pattern across the docs: **0 matches**.
- **`find_vendoring_policy_path_references`** — `vendoring-policy`: **0 matches**. No file at or reference to `docs/html/development/vendoring-policy.rst` exists here.
- **`find_pip_references_in_docs`** — the only two occurrences of "pip" in the entire documentation are install commands, not references to pip-the-project:
  - `CONTRIBUTING.md:13` — `pip install -e ".[test]"` (setting up a dev environment for *this* project)
  - `README.md:20` — `pip install ftl-reasons` (installing *this* project from PyPI)

Neither of those says anything about pip's source code, its dependency set, or its packaging decisions. They're consumers'-eye references to pip as an installer.

Meanwhile, what the observations *do* describe is a completely different system: `CLAUDE.md` (99 lines) and `README.md` (244 lines) document a belief-tracking CLI with IN/OUT nodes, SL justifications with outlists, retraction cascades, nogoods with dependency-directed backtracking, SQLite persistence, and 211 tests across `tests/test_*.py`. The `.claude/skills/reasons/SKILL.md` skill file confirms the repo is organized around this tool. Nothing about packaging internals, dependency management, or vendoring.

## What's missing

To answer the question as stated, observations would need to come from the **pypa/pip** repository, specifically:

- `docs/html/development/vendoring-policy.rst` — the policy document itself (the "when": criteria a dependency must meet to be vendored; the "how": the process and rules for updating vendored packages)
- `src/pip/_vendor/` — where vendored packages actually live, along with `vendor.txt`, the pinned manifest of vendored versions
- `pyproject.toml` — the `[tool.vendoring]` configuration section
- The `vendoring` tool and its `nox -s vendoring` session — the automation that performs re-vendoring

## Orientation from general pip knowledge (not verified against any file here)

For context only — treat this as unverified memory, and check it against the actual document:

- **Why pip vendors:** pip must work in environments with no network access and no working package installer — and pip can't use pip to bootstrap its own runtime dependencies. So all runtime dependencies are copied into `src/pip/_vendor/`.
- **When a dependency qualifies:** it must be a runtime (not dev/build) dependency, pure Python with no C extensions (so pip ships as one universal wheel), permissively licensed in a way that permits redistribution inside pip's distribution, small in footprint, and ideally with few or no transitive dependencies (which would themselves need vendoring). Preference goes to dependencies maintained by PyPA or other trusted maintainers, and to the stdlib over anything new.
- **How vendoring works:** a `vendoring` tool (driven by `[tool.vendoring]` in `pyproject.toml`, run via nox) downloads pinned versions, applies recorded patches, prunes unneeded files, rewrites imports to `pip._vendor`, and syncs license attribution. Updates are done one package per PR, kept separate from functional changes; the vendored tree is kept pristine — bug fixes go upstream rather than being patched locally, except in emergencies.

## Topics to Explore

- [repo] `pypa/pip` — The upstream repository this question actually points at; clone it to find the vendoring policy, the `src/pip/_vendor/` tree, and the tooling the policy governs.
- [file] `docs/html/development/vendoring-policy.rst` — The policy document itself, in the pip repo: the rationale (pip must bootstrap where network/installers can't be assumed), the acceptance criteria for a new dependency, and the update rules.
- [file] `src/pip/_vendor/vendor.txt` — The pinned manifest of currently vendored packages; compare it with `[tool.vendoring]` in pip's `pyproject.toml` to see policy expressed as configuration.
- [general] `vendoring-tooling` — pip's `vendoring` script and its `nox -s vendoring` session — the automation that downloads, patches, prunes, and license-syncs each dependency, i.e. the "how" half of the policy.
- [file] `.claude/skills/reasons/SKILL.md` — If the pointer to pip was a mistake and the real target is this repo, start here to understand what these observations actually describe.

## Beliefs

- `repo-is-a-truth-maintenance-system` — This codebase is `ftl-reasons`, an implementation of Doyle's 1979 Truth Maintenance System, not pip; `CLAUDE.md` and `README.md` describe a belief-tracking CLI with retraction cascades and nogoods.
- `repo-has-no-vendored-code` — Substring searches for `endor` across Python sources and docs returned 0 matches, so this tree contains no vendored dependencies and no vendoring logic.
- `pip-hits-are-install-instructions` — The only two "pip" references (`CONTRIBUTING.md:13` and `README.md:20`) are `pip install` commands for setting up this project, not references to pip's source or policies.
- `vendoring-policy-rst-maps-to-pypa-pip` — The path `docs/html/development/vendoring-policy.rst` corresponds to a file in the upstream `pypa/pip` repository; zero matches for `vendoring-policy` here confirm it is absent from this codebase.
