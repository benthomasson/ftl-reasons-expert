---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Confirm that `pull_request.branches` filters on the target/base branch.

# Confirming that `pull_request.branches` filters on the target/base branch

**Short answer: yes — with one caveat about what these observations can actually prove.** The repo's single workflow, `.github/workflows/tests.yml`, gates its `pull_request` trigger with `branches: [main]` (line 7), and in GitHub Actions that filter is evaluated against the PR's **base** (target) branch, not the head (source) branch. Combined with `CONTRIBUTING.md`'s instruction to open PRs against `main`, the setup is internally consistent.

## What the workflow contains

Note first that the probe for `.github/workflows/ci.yml` failed — that file doesn't exist. The only workflow is `tests.yml`. From the line-numbered matches we can reconstruct its `on:` block:

```yaml
# .github/workflows/tests.yml (reconstructed — full file content was NOT retrieved)
on:
  push:                      # inferred, ~line 4
    branches: [main]         # line 5
  pull_request:              # line 6
    branches: [main]         # line 7
```

Two `branches` filters, two **different** semantics — and that asymmetry is the crux of your question:

| Line | Under event | Filter matches |
|---|---|---|
| 5 | `push` | The branch being **pushed to** (`github.ref`) |
| 7 | `pull_request` | The PR's **base/target** branch (`github.base_ref`) |

Concretely:

- A PR from `feature-x` → `main` **triggers** the workflow (base is `main` ✓).
- A PR from `main` → `release-1.0` does **not** trigger it, even though the head branch is literally `main`.
- A direct push to `feature-x` doesn't trigger anything either, because the line 5 filter restricts pushes to `main`.

This per-event behavior is documented GitHub Actions platform behavior — the `pull_request` event's `branches` filter refers to the base branch. That's important for the "confirm" framing: **nothing in the repo's own contents states this rule**. What the repo *does* confirm is that the filter is applied at the trigger level and that nothing else layers branch logic on top — the search for `head_ref|base_ref` conditions returned **zero matches**, so there are no job-level `if:` conditions re-filtering by branch. The trigger filter is the only gate.

## Consistency with the contribution flow

`CONTRIBUTING.md`, "Submitting changes" step 4, says: *"Open a pull request against `main`"*. So `pull_request: branches: [main]` (line 7) triggers CI for exactly the class of PRs the project tells contributors to open. If someone opened a PR targeting any other branch, CI would silently not run on it.

The operational side effect worth flagging to teammates: because `push` is also restricted to `main` (line 5), pushing a feature branch runs **no CI at all**. A feature branch gets its first CI run only when a PR against `main` is opened. That's a deliberate CI-on-PR-only pattern, but it surprises people who expect per-push feedback.

## What the observations can't prove

1. **Indentation/nesting is inferred, not observed.** We only have matched lines, not the full file. Line 7's `branches: [main]` is the `pull_request` filter only if it's indented under line 6. The line ordering makes that overwhelmingly likely (an unrelated top-level key at line 7 would break the `on:` block), but reading the whole file would remove all doubt — and would also reveal the presumed `push:` key at line 4 and the actual job definitions.
2. **The base-branch rule is external to the repo.** The repo shows the filter *exists*; the semantics live in GitHub's platform. Definitive confirmation requires the GitHub Actions docs or an experiment (open a PR targeting a non-`main` branch in a fork and observe that no run starts).

Minor data note: `find_docs_mentions_of_prs_and_branches` returned zero matches, yet `CONTRIBUTING.md` clearly discusses pull requests and branches — so that search's scope evidently didn't include the root-level markdown files. Don't read "0 matches" as "the repo has no prose about PRs."

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full file to confirm the `on:` block nesting, the job definitions, and whether anything else gates execution (e.g., `types`, `paths`, permissions)
- [general] `pull-request-filter-semantics` — The GitHub Actions docs on `on.pull_request.branches` matching the base branch, plus the related `branches-ignore`, `types`, and `paths` filters
- [general] `head-ref-vs-base-ref` — The difference between `github.head_ref` (source branch) and `github.base_ref` (target branch) in the workflow context, and when you'd need a job-level `if:` condition instead of a trigger filter
- [file] `CONTRIBUTING.md` — The contribution workflow that pairs with the CI gating; note it never mentions that feature-branch pushes get no CI
- [diff] `.github/workflows/tests.yml` — Git history of the workflow to see when the branch filters were introduced and whether the filter set has ever changed

## Beliefs

- `pull-request-branches-filter-matches-base-branch` — In `.github/workflows/tests.yml`, the `branches: [main]` on line 7 under the `pull_request:` trigger (line 6) runs the workflow only for PRs whose target branch is `main`, regardless of head branch.
- `push-branches-filter-matches-pushed-branch` — In `.github/workflows/tests.yml`, the `branches: [main]` on line 5 restricts push-triggered runs to direct pushes to `main`, so pushes to feature branches trigger no CI.
- `ci-requires-prs-targeting-main` — CONTRIBUTING.md instructs contributors to open PRs against `main`, which is exactly the PR set that satisfies the workflow's `pull_request` branch filter.
- `tests-yml-is-the-only-workflow` — `.github/workflows/tests.yml` is the repository's sole workflow file; `.github/workflows/ci.yml` does not exist.
- `workflow-contains-no-ref-conditions` — The workflow contains no `head_ref`/`base_ref` conditionals, so the trigger-level branch filters are the only branch gating in the CI setup.
