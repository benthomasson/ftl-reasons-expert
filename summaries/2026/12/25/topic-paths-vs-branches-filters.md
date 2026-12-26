---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Learn how `paths`, `paths-ignore`, `branches`, and `branches-ignore` differ and apply per trigger.

# `paths`, `paths-ignore`, `branches`, and `branches-ignore`: semantics per trigger

## What this repo actually uses

The codebase has exactly one workflow, `.github/workflows/tests.yml`, and the observations tell us three concrete things about its filters:

1. **Two `branches` filters, both `[main]`** — at lines 5 and 7 of `.github/workflows/tests.yml`.
2. **Zero `paths` or `paths-ignore` usage** — the `paths` grep returned 0 matches repo-wide, so neither allowlist nor denylist file filtering exists.
3. **No `branches-ignore` either** — both matches are literal `branches: [main]`.

Here's the important caveat: the grep for trigger declarations (`on:`, `push:`, `pull_request:`, etc.) returned **zero matches**, which is impossible for a valid workflow file — every workflow must define `on:`. This is almost certainly a tooling artifact, not a property of the file: either the `^` anchor was evaluated without multiline mode (so it only matched at the file's first byte), or the `\s` shorthand isn't supported by the grep dialect used. Treat those triggers as *unconfirmed*.

What we *can* deduce: since YAML forbids duplicate keys in one mapping, the two `branches: [main]` lines can't both sit under the same event. With only one workflow file, they must live under **two distinct trigger blocks**. Given the line spacing and that this is a test suite, the overwhelmingly likely layout is:

```yaml
# .github/workflows/tests.yml — reconstructed lines ~3–7 (HYPOTHESIS)
on:
  push:
    branches: [main]        # line 5
  pull_request:
    branches: [main]        # line 7
```

## The general model: two axes, two modes

These four keys are filters along two independent axes:

| Axis | Include (allowlist) | Exclude (denylist) | Filters on |
|---|---|---|---|
| **Ref** | `branches` | `branches-ignore` | Which branch the event concerns |
| **Files** | `paths` | `paths-ignore` | Which files changed |

**Mode semantics:**
- **Allowlist** (`branches`, `paths`): the workflow runs only if at least one ref/file matches a pattern.
- **Denylist** (`branches-ignore`, `paths-ignore`): the workflow runs *unless* a match occurs. For `paths-ignore`, the run is skipped **only when every changed file** matches an ignore pattern — one non-matching file is enough to trigger the run.

**Combination rules:**
- You cannot use both variants of the same axis for one event (`branches` + `branches-ignore`, or `paths` + `paths-ignore` → invalid).
- Using both axes together (`branches` + `paths`) is valid and combined with **AND** semantics: both must pass.

## How each filter applies per trigger

This is where most confusion lives — the same key means different things depending on the event:

| Event | `branches`/`branches-ignore` filter on... | `paths`/`paths-ignore` filter on... |
|---|---|---|
| `push` | The branch being pushed **to** | Files changed across the pushed commits |
| `pull_request` | The PR's **base (target) branch** — *never* the head/source branch | Files in the PR diff vs. the base |
| `pull_request_target` | Base branch, same as `pull_request` | Diff files (but the job still runs from the base ref) |
| `workflow_dispatch` | Restricts which branches appear in the "Run workflow" picker | **Not applicable** — no diff exists |
| `schedule` | **Not supported** — always runs on the default branch | **Not supported** |

The `pull_request` row is the classic gotcha. `pull_request: branches: [main]` means "PRs *into* main," not "PRs *from* main."

## Concrete implications for this repo

Assuming the reconstruction above (lines 5 and 7 under `push` and `pull_request` respectively):

- **Line 5 (`push`)**: CI fires only on direct pushes to `main`. A contributor who follows `CONTRIBUTING.md` ("create a branch from `main`") gets **no CI feedback on feature-branch pushes** — the suite only runs once the PR is opened. If that gap matters, the fix is the denylist form: `push: branches-ignore: [<excluded>]` or adding patterns to the allowlist.
- **Line 7 (`pull_request`)**: CI fires for PRs targeting `main` — exactly the flow `CONTRIBUTING.md` step 4 prescribes ("Open a pull request against `main`"). Correctly configured, and it's worth understanding it's matching the *base* branch.
- **No `paths` filters**: every qualifying run executes the full suite — `CLAUDE.md` documents **211 tests** — even for a one-character tweak to `CONTRIBUTING.md` or `CODE_OF_CONDUCT.md`. If you wanted denylist filtering, it would look like:

```yaml
on:
  push:
    branches: [main]
    paths-ignore: ['**.md', 'docs/**']   # skip only when ALL changed files are markdown/docs
```

One repo-specific caution before adding such a filter: this project's *domain* is partly markdown (`import-beliefs beliefs.md`, `export-markdown` per `CLAUDE.md`), so blanket `**.md` ignores could someday skip runs you actually wanted. An allowlist (`paths: ['reasons/**', 'tests/**', 'pyproject.toml']`) is often safer, at the cost of remembering to update it when layout changes.

## What the observations don't establish

- **The trigger keys themselves** — the trigger grep's zero matches is a false negative (see above). We infer `push` + `pull_request` from the duplicate-key constraint and line spacing, but the file's lines 1–7 haven't actually been read.
- **The jobs/steps** — we know nothing about what the workflow *runs* (pytest invocation, runner OS, dependency setup). Only two lines of the file were captured.
- **All `paths` semantics above are from the GitHub Actions spec, not this codebase** — this repo contains zero `paths` usage to ground them in.

The obvious next step is to read `.github/workflows/tests.yml` in full, ideally re-running the trigger grep with a portable pattern like `^[[:space:]]*(on|push|pull_request):`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full file to confirm which triggers own the two `branches: [main]` filters at lines 5 and 7; the trigger grep returned zero matches, likely due to a non-multiline `^` anchor or `\s` regex-dialect issue.
- [general] `github-actions-filter-semantics` — Work through GitHub's workflow-syntax docs on filtering: glob patterns (`**`, `?`), the rule that `paths-ignore` skips a run only when *every* changed file matches, and `!` negation ordering within `paths` lists.
- [general] `pr-base-branch-gotcha` — Verify that `pull_request: branches: [main]` matches the PR's *base* branch, not its head — e.g., open a test PR against a non-`main` base and observe that CI does not fire.
- [diff] `.github/workflows/tests.yml` — Try adding `paths-ignore: ['**.md', '.github/ISSUE_TEMPLATE/**']` (or a `paths` allowlist for `reasons/**` + `tests/**`) and observe which pushes/PRs stop triggering CI — a live test of include-vs-exclude semantics.
- [file] `CONTRIBUTING.md` — The contributor flow it prescribes (branch from `main`, PR against `main`) is exactly what the workflow's branch filters assume; use it to judge whether the main-only `push` filter creates a feedback gap for contributors.

## Beliefs

- `tests-workflow-contains-exactly-two-branch-filters` — `.github/workflows/tests.yml` contains exactly two `branches: [main]` declarations (lines 5 and 7) and zero `branches-ignore`, `paths`, or `paths-ignore` filters.
- `branch-filters-require-distinct-triggers` — Because YAML forbids duplicate keys in one mapping and the repo has a single workflow file, the two `branches` keys must sit under two different trigger blocks (most plausibly `push` and `pull_request`).
- `branch-filters-restrict-runs-to-main` — Both filters limit the workflow to events concerning `main`: direct pushes to `main` and pull requests whose base branch is `main`.
- `main-only-push-filter-prevents-feature-branch-ci` — With a `push: branches: [main]` filter, pushing to a feature branch triggers no workflow run; CI feedback begins only when a PR targeting `main` is opened.
- `paths-absence-runs-tests-on-docs-changes` — The absence of any `paths`/`paths-ignore` filter means every qualifying push or PR runs the full 211-test suite even when only documentation files change.
