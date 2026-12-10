---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Compare GitHub Actions trigger parsing with YAML 1.1 boolean coercion of `on`/`off`/`yes`/`no`.

# Compare GitHub Actions Trigger Parsing with YAML 1.1 Boolean Coercion

## Short answer: the comparison can't be drawn from this codebase — the GitHub Actions side doesn't exist here.

The observations contain **no GitHub Actions trigger parser**. The only concrete GitHub-related artifact is a workflow file:

- `.github/workflows/tests.yml` is the sole entry under `.github/workflows` (from `list_workflow_directory`).
- `CHANGELOG.md:60` documents that a "GitHub Actions CI workflow for running tests on push and PR (#8)" was added — so the workflow exists, but it is *consumed* by GitHub, not parsed by this project.
- Every match from `find_workflow_handling` is unrelated to Actions: `jobs`-style workflow tests in `tests/test_derive.py:799`/`824`, `tests/test_api.py:230`, and a `--workflow-status` CLI filter in `reasons/cli.py:3940`/`4354`.
- Every match from `find_trigger_parsing` is about **dependency-directed backtracking** in the truth-maintenance system (e.g. `reasons/mcp_server.py:224`, `reasons/api.py:6277`, `tests/test_network.py:452`) — not GitHub Actions `on:` triggers.
- `find_github_actions_mentions` returns exactly one match (the CHANGELOG line above). No `workflow_dispatch`, `workflow_call`, `workflow_run`, or `on:` parser appears.

So there is **no trigger parser to compare against**. What this codebase *does* do with YAML is narrow and worth contrasting with the classic GitHub Actions / YAML 1.1 trap.

## What this codebase actually does with YAML

### 1. A hand-rolled frontmatter parser that sidesteps a YAML library entirely

`reasons/import_beliefs.py:22` documents stripping frontmatter, and line 25 states:

> `key: value parse (no nested structures, no YAML library needed).`

This is the important asymmetry. **This project avoids invoking a YAML 1.1 parser for frontmatter**, which means it also avoids the `on`/`off`/`yes`/`no` coercion problem entirely — because it never calls a loader that would coerce them.

### 2. A test that does use `yaml.safe_load`

`tests/test_export_card.py:3` imports `yaml`, and line 15 calls `yaml.safe_load(parts[1])` on the frontmatter emitted by `reasons/export_card.py` (line 65). PyYAML's `safe_load` historically implements YAML 1.1 scalar resolution, so bare `yes`/`no`/`on`/`off` in that frontmatter would come back as booleans. The test only *round-trips* the emitted card, so it would silently pass either way — the coercion is invisible to the assertion at `tests/test_export_card.py:14`, which only checks delimiter presence.

### 3. No boolean-coercion handling anywhere

`find_boolean_coercion_mentions` reports 9,937 matches, but scanning them shows they are all incidental uses of the substring "no" inside English prose, code, and docstrings (`"not starts with"`, `"no other text"`, `"general knowledge"`, `"no justification"`, etc.). There is no resolver, no `_BOOL_MAP`, no `bool_constructors` override, and no custom `SafeLoader` subclass. The pattern-matching approach used for this observation is not discriminating enough — but the *file-level* scan (there is no module whose purpose is boolean literal handling) is consistent with "None."

## The YAML 1.1 issue, precisely stated

YAML 1.1 resolves these plain scalars as booleans:

| Plain scalar | YAML 1.1 resolves to |
|---|---|
| `on`, `On`, `ON` | `true` |
| `off`, `Off`, `OFF` | `false` |
| `yes`, `yes`, `YES` | `true` |
| `no`, `No`, `NO` | `false` |
| `y`, `n` (in some implementations) | boolean |

GitHub Actions uses its own loader that **special-cases the top-level `on:` key** so it survives as a string trigger map — this is why `on: push` works in workflows even though a naive PyYAML `safe_load` would produce `{True: 'push'}`. Writing `"on":` (quoted) is the defensive escape hatch, and using `yes`/`no` for *parameter values* elsewhere in a workflow is the classic footgun.

**How this maps to the observations:** neither side of that comparison is implemented here:
- There is no Actions-style "rescue the `on:` key from boolean coercion" logic — because there is no Actions parser.
- The one path that *could* hit the coercion (`yaml.safe_load` in `tests/test_export_card.py:15`) only sees frontmatter produced by `reasons/export_card.py`, so its surface for the bug is limited.
- The parser that actually handles user-supplied frontmatter (`reasons/import_beliefs.py:68 parse_beliefs`) sidesteps the issue entirely by not using YAML.

## What's missing to complete the comparison

To actually answer "how does this repo compare GitHub Actions trigger parsing vs YAML 1.1 coercion," the observations do not supply:

1. The contents of `.github/workflows/tests.yml` — to see whether `on:` is quoted or whether `yes`/`no` values appear anywhere.
2. Any module that consumes workflow files as inputs (none surfaces in `find_workflow_handling`).
3. A custom `SafeLoader` / `BaseLoader` / `add_constructor` usage if any exists outside the search window.
4. The frontmatter emitted by `reasons/export_card.py` (lines around 65) — needed to see whether any emitted field is literally `on`, `off`, `yes`, or `no`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect the actual trigger block: is `on:` quoted, and are any `yes`/`no`/`off` values used in `inputs`, `env`, or `matrix`?
- [function] `reasons/export_card.py:65` — See which frontmatter keys are emitted, to check whether any scalar would collide with YAML 1.1 boolean literals under `yaml.safe_load`.
- [function] `reasons/import_beliefs.py:parse_beliefs` — Confirm the hand-rolled `key: value` splitter that deliberately skips a YAML library (line 25) and stays immune to the coercion trap.
- [general] `yaml-1.1-boolean-coercion` — The general footgun (`on`/`off`/`yes`/`no` → booleans) that GitHub's loader special-cases but most PyYAML consumers do not.
- [file] `tests/test_export_card.py` — Verifies how the test uses `yaml.safe_load` (line 15) and whether it would catch a `yes`/`no` coercion regression.

## Beliefs

- `no-github-actions-trigger-parser` — The repository contains no code that parses GitHub Actions `on:` trigger blocks; the sole Actions artifact is `.github/workflows/tests.yml`.
- `import-beliefs-avoids-yaml-library` — `reasons/import_beliefs.py:25` documents a deliberate flat `key: value` parser with "no YAML library needed", which sidesteps YAML 1.1 boolean coercion.
- `export-card-tests-use-safe-load` — `tests/test_export_card.py:15` invokes `yaml.safe_load` on card frontmatter, exposing the tests to PyYAML's YAML 1.1 scalar resolution.
- `trigger-matches-are-backtracking` — All 11 `trigger` pattern matches refer to dependency-directed backtracking in the truth-maintenance engine, not CI triggers.
- `workflow-status-is-cli-filter` — `--workflow-status` (`reasons/cli.py:3940`, `4354`) is a tag filter for the reasons CLI, unrelated to GitHub Actions workflow runs.
