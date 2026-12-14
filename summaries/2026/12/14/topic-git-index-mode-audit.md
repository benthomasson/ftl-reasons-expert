---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Build a pre-commit or CI check that fails if `git ls-files -s | awk '$1==160000'` produces output, so accidental gitlinks can't land unnoticed.

The check should enforce one invariant: **the Git index must not contain any mode `160000` entries**. `git ls-files -s` prints entries like `<mode> <sha> <stage>\t<path>`; mode `160000` is a gitlink/submodule entry. The raw command in the prompt prints those entries but still exits successfully, so the check must wrap it and explicitly fail when output is non-empty.

## Current repository context

- `.github/workflows/tests.yml` exists, so CI is the lowest-friction place to add this check. Its exact contents were not observed, so the precise insertion line/job cannot be specified.
- No `.pre-commit-config.yaml` is visible in the observed root listing.
- `pyproject.toml` lines 13–23 define optional dependency groups such as `test`, `pg`, and `cluster`, but do not include `pre-commit`.
- `CONTRIBUTING.md` lines 15–22 describe running tests with `pytest`; there is no contributor instruction for pre-commit.
- The only observed `pre-commit` mentions are sample files such as `.git/hooks/pre-commit.sample` line 8 and `.git/hooks/pre-applypatch.sample` lines 12–13. These are not active, checked-in hooks.
- The observed root listing contains no `.gitmodules`, so there is no observed intentional submodule configuration.

## Recommended CI implementation

Create a small checked-in script, for example `scripts/check_no_gitlinks.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

gitlinks="$(git ls-files -s | awk '$1 == "160000"')"
if [ -n "$gitlinks" ]; then
  printf 'error: accidental gitlink/submodule entries found:\n%s\n' "$gitlinks" >&2
  printf 'Remove them from the index, then add the directory contents normally.\n' >&2
  exit 1
fi
```

Then add a step to `.github/workflows/tests.yml`, either in the existing test job or as a separate job:

```yaml
- name: Reject accidental gitlinks
  run: bash scripts/check_no_gitlinks.sh
```

For GitHub Actions, you can also emit an annotation:

```bash
echo "::error::Accidental gitlink/submodule entries found"
```

The exact placement in `.github/workflows/tests.yml` is missing from the observations, but the step should run after `actions/checkout` and can run independently of Python setup because `git ls-files -s` only reads the checkout’s index.

## Pre-commit alternative

If you prefer pre-commit, create `.pre-commit-config.yaml` and point it at the same script:

```yaml
repos:
  - repo: local
    hooks:
      - id: reject-gitlinks
        name: reject accidental gitlinks
        entry: bash scripts/check_no_gitlinks.sh
        language: system
        pass_filenames: false
        always_run: true
```

`pass_filenames: false` and `always_run: true` matter because this hook inspects the whole index with `git ls-files -s`, not just the filenames passed by the pre-commit framework. Contributors would then need `pre-commit install` locally, and `CONTRIBUTING.md` should be updated to document that.

Because the repository already has `.github/workflows/tests.yml` and does not visibly have a pre-commit config, I would start with CI and optionally add pre-commit later.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Existing CI workflow; inspect its jobs and steps to insert the gitlink check correctly.
- [file] `pyproject.toml` — Optional dependency groups at lines 13–23; decide whether `pre-commit` should be added if adopting the framework.
- [general] `pre-commit-local-hooks` — How `always_run` and `pass_filenames` interact with hooks that inspect the entire Git index.
- [general] `gitlink-allowlisting` — How to allowlist intentional submodule paths if a `.gitmodules` file is added later.
- [file] `CONTRIBUTING.md` — Running-tests section lines 15–22 would need updating if contributors must install or run pre-commit locally.

## Beliefs

- `gitlink-mode-is-160000` — In `git ls-files -s` output, the first field `160000` identifies a gitlink/submodule entry.
- `tests-yml-is-observed-workflow` — `.github/workflows/tests.yml` is the only workflow file listed under `.github/workflows/`.
- `precommit-mentions-are-only-in-sample-hooks` — The observed `pre-commit` matches are all under `.git/hooks/*.sample`, not in an active checked-in hook.
- `pyproject-optional-deps-lack-precommit` — `pyproject.toml` lines 13–23 define optional dependency groups but do not include `pre-commit`.
- `root-listing-has-no-gitmodules` — The observed root directory listing does not include `.gitmodules`, so no intentional submodule configuration is observed.
