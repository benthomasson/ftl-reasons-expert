---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Verify how GitHub interprets the `on:` key, especially quoted/unquoted `on` and nested trigger mappings.

## Verification result

The observations are **not sufficient** to verify how GitHub interprets the actual `on:` syntax in this repository, because the searches found **no `on:` key and no nested trigger keys** in any `.yml`/`.yaml` file.

What the observations show:

- `.github/workflows/tests.yml` is the only workflow file present, per `list_github_workflows`.
- `find_on_keys_in_yml` and `find_on_keys_in_yaml` both returned **0 matches** using a regex that should match top-level or indented quoted/unquoted `on` keys:
  `^[[:space:]]*["']?on["']?[[:space:]]*:`
- `find_nested_triggers_in_yml` and `find_nested_triggers_in_yaml` both returned **0 matches** for indented common trigger names like `push`, `pull_request`, `workflow_dispatch`, etc.
- `find_quoted_on_mentions` returned **0 matches** for `"on"` or `'on'`.
- The only relevant documentation-like hit is `CHANGELOG.md:60`, which says:
  > GitHub Actions CI workflow for running tests on push and PR (#8)

That confirms intent to run CI on push/PR, but it does **not** show the actual `on:` syntax used in `.github/workflows/tests.yml`.

So the repo-level verification is blocked by missing raw workflow content and missing parser output. Specifically, we would need:

- the full contents of `.github/workflows/tests.yml`,
- line numbers for its trigger block,
- whether it uses `on:`, `"on":`, `'on':`, or no `on` at all,
- whether triggers are expressed as a scalar (`on: push`), sequence (`on: [push, pull_request]`), or nested mapping (`on:\n  push:\n    branches: ...`).

## GitHub semantics

For GitHub Actions generally, the top-level `on` key defines workflow triggers. GitHub treats both unquoted `on:` and quoted `"on":` / `'on':` as the trigger key. Nested mappings under `on` configure individual events, for example:

```yaml
on:
  push:
    branches: [main]
  pull_request:
```

Local YAML 1.1 parsers may coerce unquoted `on` to boolean `true`, which is why quoting is sometimes recommended for tooling compatibility. That is a local parser/tooling issue, not a change in GitHub Actions trigger semantics.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect the raw YAML to confirm whether it uses `on:`, `"on":`, `'on':`, scalar triggers, list triggers, or nested trigger mappings.
- [general] `github-actions-on-key-parsing` — Compare GitHub Actions trigger parsing with YAML 1.1 boolean coercion of `on`/`off`/`yes`/`no`.
- [general] `actionlint-validation` — Run actionlint or a GitHub workflow schema validator against `.github/workflows/tests.yml` to confirm the trigger syntax.
- [file] `CHANGELOG.md` — Line 60 records the intended push/PR CI behavior, but not the exact `on:` syntax.
- [repo] `.github/workflows` — Audit the whole workflow directory for trigger forms and reusable-workflow `workflow_call` usage.

## Beliefs

- `workflow-file-exists` — `.github/workflows/tests.yml` is the only file listed under `.github/workflows`.
- `on-key-search-returned-zero` — The `find_on_keys_in_yml` and `find_on_keys_in_yaml` searches returned zero matches for top-level or indented quoted/unquoted `on` keys.
- `nested-trigger-search-returned-zero` — The `find_nested_triggers_in_yml` and `find_nested_triggers_in_yaml` searches returned zero matches for indented common trigger keys.
- `quoted-on-search-returned-zero` — The `find_quoted_on_mentions` search returned zero matches for `"on"` or `'on'`.
- `changelog-documents-push-pr-ci` — `CHANGELOG.md:60` states that the GitHub Actions CI workflow runs tests on push and PR.
