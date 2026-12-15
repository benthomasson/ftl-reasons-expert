---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The actual endpoint JSON is missing and is the package-level evidence needed to answer who depends on `ftl-reasons`.

# Why the endpoint JSON is the missing evidence

The gathered observations tell us what `ftl-reasons` **declares about itself**, but none of them tell us **who declares a dependency on `ftl-reasons`**. Those are opposite directions of the same edge, and only the second answers the question.

## What the observations actually prove

### 1. Self-declaration only (outbound edges)

`read_project_manifest` (`pyproject.toml`) records the package's own identity and requirements:

- Line 6: `name = "ftl-reasons"` — this is the package naming **itself**.
- Line 11: `requires-python = ">=3.10"` — a constraint on its consumers, not a consumer.
- Line 12: `dependencies = []` — it depends on **nothing** at runtime.
- Lines 14–25: `[project.optional-dependencies]` — extras (`test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) are packages `ftl-reasons` pulls **in**, not projects that pull `ftl-reasons` **out**.

Every one of these is an arrow pointing *away from* `ftl-reasons`. None is an arrow pointing *into* it.

### 2. The in-repo string search found nothing

`search_exact_package_name` searched for the literal `"ftl-reasons"` and returned `total_count: 0`. This is a real signal — and slightly surprising, because `pyproject.toml` line 6 *does* contain that string. The plausible readings are:

- The search excluded manifest files (only scanned source), **or**
- The search hit a scope that didn't include `pyproject.toml`.

Either way, the operational conclusion is the same: **nothing in the scanned source imports or references `ftl-reasons` by name**. If there were an in-repo dependent module (e.g., a sibling package in a monorepo that listed `ftl-reasons` in its own `pyproject.toml` or `requirements.txt`), this search should have found it. It didn't — but that only rules out **in-repo** dependents. It says nothing about external consumers.

### 3. `search_dependency_declarations` confirms the same asymmetry

The only hits (4 total) are all inside `pyproject.toml`:

- `name = "ftl-reasons"` (line 6)
- `requires-python = ">=3.10"` (line 11)
- `dependencies = []` (line 12)
- `[project.optional-dependencies]` (line 14)

There is no other manifest, workspace file, or lockfile in the observed set that declares `ftl-reasons` as a dependency. That is the exact shape of "no inbound edges found" — but not the same as "no inbound edges exist."

### 4. README shows consumers exist, but doesn't name them

`read_readme_install_mentions` documents three install paths:

- `pip install ftl-reasons`
- `uv tool install ftl-reasons`
- `uvx ftl-reasons <command>`

These prove the package is **intended to be consumed externally** (otherwise there'd be no reason to publish it under a distinct name at all — note that `reasons_lib/__init__.py` is just `from reasons import *`, i.e., a re-export shim inside the same distribution). But README examples are illustrative, not evidence of an actual dependent. No project is named as a consumer.

### 5. There is no publish pipeline to observe

`list_publish_workflows` shows only one workflow: `.github/workflows/tests.yml`. There is **no release/publish workflow**, no artifact upload step, and therefore no record of where a built artifact is consumed downstream. This is the strongest structural hint that the answer cannot be derived from repo contents alone.

## What "endpoint JSON" would need to contain

To answer "*who depends on `ftl-reasons`*" you need a reverse-dependency source, e.g.:

- A registry JSON endpoint listing reverse deps for `ftl-reasons@0.59.0` (PyPI's standard JSON API does **not** expose reverse deps; services like `deps.dev`, `libraries.io`, or an internal dependency-graph API do).
- A monorepo/workspace manifest (e.g., a root `package.json` with `workspaces`, a `uv` workspace `pyproject.toml`, or a `pnpm-workspace.yaml`) that enumerates sibling projects and their transitive requirements.
- Lockfiles (`uv.lock`, `requirements.txt`, `poetry.lock`) from downstream projects.

**None of these artifacts appear in the observations.** The provided JSON is limited to the ftl-reasons repo's own `pyproject.toml`, README, workflows directory, and one `__init__.py`. It is sufficient to answer the *forward* question ("what does `ftl-reasons` depend on?") — answer: nothing at runtime, per line 12 — but structurally silent on the *reverse* question.

## Bottom line

The observations are **package-level evidence of self-declaration**, not **package-level evidence of reverse dependency**. Confirming that no in-repo string mentions `ftl-reasons` (via `search_exact_package_name`) narrows the search space but cannot substitute for the registry-level endpoint JSON that would list inbound edges. The premise in the prompt is correct: that JSON is the missing piece.

## Topics to Explore

- [general] `reverse-dependency-source` — Identify which registry/graph endpoint actually exposes reverse deps for `ftl-reasons` (PyPI JSON alone does not; `deps.dev` or an internal registry likely does)
- [file] `pyproject.toml` — Cross-check every outbound edge at lines 12 and 14–25 so you can distinguish "depends on" from "is depended on" in any future evidence
- [file] `.github/workflows/tests.yml` — Confirm there is no publish/upload step that would name downstream consumers of the built artifact
- [general] `workspace-manifest` — Determine whether this repo sits in a larger monorepo whose root manifest would declare siblings depending on `ftl-reasons`
- [file] `reasons_lib/__init__.py` — Note the in-distribution re-export (`from reasons import *`); it is a sibling package, not a dependent, which is a good check that "uses the code" ≠ "depends on the distribution"

## Beliefs

- `ftl-reasons-has-no-runtime-dependencies` — `pyproject.toml` line 12 declares `dependencies = []`, so any inbound edge cannot be transitive through a runtime requirement of this package.
- `ftl-reasons-declares-nine-optional-extras` — Lines 14–25 of `pyproject.toml` define `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, and `llm` extras.
- `search-exact-package-name-returns-zero` — Searching the repo for the literal string `ftl-reasons` returns `total_count: 0`, indicating no scanned source file names the distribution (though `pyproject.toml` line 6 contains it, suggesting the search scope excluded manifests).
- `reasons-lib-re-exports-reasons` — `reasons_lib/__init__.py` contains only `from reasons import *`, making `reasons_lib` an in-distribution alias rather than a dependent.
- `no-publish-workflow-configured` — `.github/workflows` contains exactly one entry, `tests.yml`, so there is no automated release/upload step whose logs could reveal downstream consumers.
