---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The SchemaStore `github-workflow.json` schema and `check-jsonschema --schemafile` usage.

## What the observations actually show

Let me be direct: **there is no usage of SchemaStore's `github-workflow.json` schema or `check-jsonschema` anywhere in this repository.** Three project-wide greps all came back empty:

- `jsonschema` → 0 matches
- `github-workflow` → 0 matches
- `schemastore` → 0 matches

Collectively, those three patterns cover every plausible spelling of the thing we're asking about: the CLI name (`check-jsonschema` contains `jsonschema`), the canonical schema URL `https://json.schemastore.org/github-workflow.json` (contains both `schemastore` and `github-workflow`), and the offline variant `--builtin-schema vendor.github-workflows` (contains `github-workflow`). If any file — CI config, pre-commit config, docs, even `.claude/skills/reasons/SKILL.md` — wired this up, at least one grep would have hit. None did.

What the repo *does* have:

- Exactly one GitHub Actions workflow: `.github/workflows/tests.yml` (the sole entry in that directory).
- A `pyproject.toml` (all 35 lines read) for `ftl-reasons` 0.59.0 whose dependency groups — an empty base `dependencies` list plus ten extras (`test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) — contain no schema-validation tooling of any kind.

So the useful explanation here is what these two things *are*, how they're normally combined, and what adopting them in this repo would look like.

## Background: the SchemaStore `github-workflow.json` schema

[SchemaStore](https://github.com/SchemaStore/schemastore) is a community catalog of JSON Schemas for common config formats, served from `json.schemastore.org`. Its `github-workflow.json` entry describes the structure of GitHub Actions workflow files — everything under `.github/workflows/*.yml`:

- Top-level keys: `name`, `on` (triggers), `env`, `permissions`, `concurrency`, `defaults`, `jobs`
- Per-job: `runs-on`, `steps`, `needs`, `if`, `strategy`, `timeout-minutes`
- Per-step: `uses` / `run` / `with` / `env`

It's the same schema behind the autocomplete and "unknown property" warnings you get in the VS Code YAML extension. Scope caveat: it catches *structural* mistakes (typo'd keys like `run-on` vs `runs-on`, malformed trigger shapes, wrong types) — it knows nothing about whether your actions exist or your expressions evaluate.

## Background: `check-jsonschema --schemafile`

`check-jsonschema` is a CLI from the python-jsonschema org. It validates one or more instance documents (JSON or YAML — YAML via PyYAML) against a schema and exits nonzero on failure, which makes it drop-in for CI or pre-commit. `--schemafile` accepts a **local path or a URL**; with a URL it fetches the schema (and any `$ref`s), caches it locally, and validates. The canonical invocation for this topic:

```bash
pip install check-jsonschema
check-jsonschema \
  --schemafile https://json.schemastore.org/github-workflow.json \
  .github/workflows/*.yml
```

Applied to this repo, that glob expands to exactly one file: `.github/workflows/tests.yml`.

Two things worth knowing before running it:

1. **Offline equivalent.** `check-jsonschema --builtin-schema vendor.github-workflows <files>` uses a vendored copy of the same SchemaStore schema — no network, no cache. Most pre-commit configs use this form.
2. **The YAML 1.1 `on:` trap.** PyYAML parses YAML 1.1, where a bare `on` key is a boolean — so the top-level `on:` arrives at the validator as key `True`. Both the SchemaStore workflow schema and check-jsonschema account for this, but it's why error messages sometimes reference `"true"` as a property name, and it confuses everyone the first time.

## How this would be wired into `ftl-reasons`

Since nothing exists today, adoption would mean one of: a pre-commit hook, a lint step inside `.github/workflows/tests.yml` itself, or a new extras group in `pyproject.toml`. Example pre-commit config:

```yaml
repos:
  - repo: https://github.com/python-jsonschema/check-jsonschema
    rev: <tag>
    hooks:
      - id: check-jsonschema
        name: validate GitHub workflow schemas
        files: ^\.github/workflows/
        types: [yaml]
        args: [--builtin-schema, vendor.github-workflows]
```

One small convenience: the `test` extra in `pyproject.toml` already ships `pyyaml`, which is exactly the YAML backend check-jsonschema uses for `.yml` files — so adopting the tool adds no new YAML dependency, just the tool itself.

## What's missing from the observations

- **The content of `.github/workflows/tests.yml` was never read.** We know it exists and is the only workflow, but not what it runs (pytest? which Python versions?) or whether it would even pass schema validation.
- **`.pre-commit-config.yaml` was never checked for existence.** The greps prove no file *mentions* these tools, but a pre-commit config with other hooks could still exist.
- **No other CI-adjacent files were observed** — no `tox.ini`, `Makefile`, `noxfile.py`, `.vscode/settings.json`, or README content — so editor-level or documented-but-unenforced validation practices can't be ruled out.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; its content was never read, so we can't yet say what CI runs or whether it's schema-valid.
- [file] `.pre-commit-config.yaml` — Existence never checked; the conventional home for a `check-jsonschema` hook and the first place to look before concluding validation is absent.
- [repo] `python-jsonschema/check-jsonschema` — Upstream docs for `--schemafile`, `--builtin-schema vendor.github-workflows`, remote-schema caching, and the pre-commit hook interface.
- [repo] `SchemaStore/schemastore` — The schema catalog source; `github-workflow.json` lives under `src/schemas/json/` there, and its changelog explains schema behavior changes.
- [general] `yaml-1.1-on-boolean-pitfall` — Why PyYAML turns a bare `on:` key into boolean `True`, and how the workflow schema and check-jsonschema compensate.

## Beliefs

- `workflows-dir-contains-tests-yml-only` — `.github/workflows/` has exactly one entry, the file `tests.yml`, making it the only instance document a github-workflow schema validation could target.
- `no-file-references-jsonschema-tooling` — Project-wide greps for `jsonschema`, `github-workflow`, and `schemastore` each return zero matches, so no observed file configures or documents `check-jsonschema` usage.
- `pyproject-declares-no-schema-validation-dependency` — No dependency group in `pyproject.toml` (base, `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) includes `check-jsonschema` or any JSON Schema tooling.
- `pyyaml-in-test-extra-enables-yaml-validation` — The `test` extra already ships `pyyaml`, the YAML parser `check-jsonschema` needs for `.yml` files, so adopting the tool adds no new YAML dependency.
- `check-jsonschema-schemafile-enables-remote-schemastore-validation` — `check-jsonschema --schemafile https://json.schemastore.org/github-workflow.json <files>` fetches, caches, and validates against the SchemaStore workflow schema with a nonzero exit on failure — an invocation that appears nowhere in this repo.
