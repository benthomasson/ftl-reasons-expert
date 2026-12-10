---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Run actionlint or a GitHub workflow schema validator against `.github/workflows/tests.yml` to confirm the trigger syntax.

# Confirming the trigger syntax in `.github/workflows/tests.yml`

## What the task is really asking

You want to prove that the `on:` block near the top of the workflow is syntactically valid GitHub Actions YAML — i.e. that `push` and `pull_request` are recognized trigger events and that the `branches: [main]` filters are placed correctly. Two practical ways to do that:

1. Run **actionlint** (purpose-built, understands GitHub Actions semantics).
2. Run a **JSON Schema validator** against the SchemaStore `github-workflow.json` schema (e.g. `check-jsonschema` or `ajv`).

Neither is currently wired into this repo — the search in `search_actionlint_references` returns **0 matches**, so there is no `actionlint` config, no workflow that invokes it, and no mention in docs.

## The exact code being validated

From `read_tests_workflow.content` (`.github/workflows/tests.yml`, 83 total lines, 82 returned), the trigger block is at **lines 2–6**:

```yaml
on:                       # line 2
  push:                   # line 3
    branches: [main]      # line 4
  pull_request:           # line 5
    branches: [main]      # line 6
```

The rest of the file (line 8 onward) defines three jobs: `test`, `test-pg`, `test-cluster`. The intent of these triggers is corroborated by `CHANGELOG.md:60` — *"GitHub Actions CI workflow for running tests on push and PR (#8)"*.

`.github/workflows/` contains exactly one file (`tests.yml`) per `list_workflows_directory`, so validating this one file validates the whole CI surface.

## How to run each check

### Option A — actionlint

```bash
# one of:
go install github.com/rhysd/actionlint/cmd/actionlint@latest
# or
docker run --rm -v "$(pwd):/repo" --workdir /repo rhysd/actionlint:latest -color

# then:
actionlint .github/workflows/tests.yml
```

Actionlint exits non-zero on parse errors and warns on things like unknown event names. Nothing in the repo needs to change to run it — it's purely an ad-hoc check.

### Option B — SchemaStore workflow schema

```bash
pip install check-jsonschema   # not currently a dependency
check-jsonschema \
  --schemafile https://json.schemastore.org/github-workflow.json \
  .github/workflows/tests.yml
```

⚠️ **Important gotcha:** PyYAML (which is listed under `[project.optional-dependencies].test` in `pyproject.toml`, line ~19) uses YAML 1.1 rules, so it parses the bare key `on:` as the boolean `True`, not the string `"on"`. GitHub Actions itself uses a YAML 1.2-ish parser where `on` stays a string. If you roll your own `yaml.safe_load(...)` validation loop, you'll get a *false* schema failure on an otherwise valid file. `check-jsonschema` handles this correctly; `actionlint` never has the problem because it's built for GHA.

For the specific block above, both tools should accept it: `push` and `pull_request` are standard events, and both accept a `branches:` filter.

## An oddity worth verifying

`compare_workflow_trigger_syntax` searched for `^on:` and returned **0 matches**, even though line 2 of the file is literally `on:`. That's almost certainly a limitation of the search tool (anchor support or YAML handling), not evidence that the line is missing. A quick `head -n 6 .github/workflows/tests.yml` would settle it.

## What's missing from the observations

- No confirmation that `actionlint` is installed on dev/CI machines.
- No `.github/actionlint.yaml` config file was inspected (though the search for `actionlint` was empty, implying none exists).
- We have 82 of 83 lines; the trailing line is unread, but it's beyond the jobs and not trigger-related.
- No indication whether the intended maintenance workflow is "run locally before PR" vs. "add a CI lint job" — the task statement suggests the former.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read lines 1–6 directly to confirm the `on:` block and resolve the `^on:` search anomaly.
- [general] `actionlint-installation` — Install options (Go, Docker image `rhysd/actionlint:latest`, Homebrew) and how to interpret its exit codes.
- [general] `github-workflow-jsonschema` — The SchemaStore `github-workflow.json` schema and `check-jsonschema --schemafile` usage.
- [general] `yaml-1-1-on-boolean-gotcha` — Why PyYAML turns `on:` into `True` and how that breaks naive schema validators.
- [file] `pyproject.toml` — See the `[project.optional-dependencies]` table (line 9 onward); `pyyaml` is only in `test`, and no lint/validation tool is declared.

## Beliefs

- `tests-workflow-triggers-on-push-and-pr-to-main` — `.github/workflows/tests.yml` lines 2–6 configure `push` and `pull_request` events, both filtered to `branches: [main]`.
- `tests-workflow-is-the-only-workflow` — `.github/workflows/` contains exactly one file, `tests.yml`, per `list_workflows_directory`.
- `repo-has-no-actionlint-configuration` — A repository-wide search for `actionlint` returns 0 matches; there is no config file or CI step invoking it.
- `tests-workflow-uses-yaml-1-1-ambiguous-on-key` — The trigger key is a bare `on:` at line 2, which generic YAML 1.1 parsers (e.g. PyYAML) interpret as boolean `true`.
- `pyyaml-enables-test-parsing` — `pyyaml` is declared only under `[project.optional-dependencies].test` in `pyproject.toml`, so it is available in test environments but not as a runtime dependency.
