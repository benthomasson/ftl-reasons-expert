---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand how GitHub enforces required reviewers and self-review prevention for environments.

# Required Reviewers & Self-Review Prevention: Nothing in This Repo to Enforce — Here's How GitHub Does It

## Short answer

The observations are **insufficient to explain this from the codebase**, because `ftl-reasons` doesn't use GitHub environments at all. The mechanism you're asking about is a GitHub *platform* feature that lives in repository **settings**, not in the repo tree — and its only code-side hook (the `environment:` key on a workflow job) appears nowhere in `.github/workflows/tests.yml`.

## What the observations show

- `.github/workflows/` contains exactly **one** file: `tests.yml`.
- Pattern searches across all workflows returned **zero matches** for `environment`, `review`, and `actor`. That rules out all three layers of the mechanism: no job opts into an environment, no workflow consumes review/deployment events, and there's no hand-rolled `github.actor` self-review guard.
- The two documentation hits are false positives:
  - `CODE_OF_CONDUCT.md:17` — "positive environment" refers to community conduct, not deployment environments.
  - `.claude/skills/reasons/SKILL.md:93` — "reviewer" refers to someone disputing a *belief* in the dialectical challenge/defend system, not a deployment reviewer.
- `CONTRIBUTING.md` describes a conventional PR flow (fork → branch → PR against `main`), but nothing about environment approvals.

## How GitHub enforces it (the general mechanism)

Enforcement spans three places, only one of which lives in your repo:

**1. Environment configuration — server-side, invisible to git.**
Settings → Environments (or `PUT /repos/{owner}/{repo}/environments/{name}`). Here you list up to 6 required reviewers (users/teams), plus optional wait timers and deployment branch/tag policies. None of this is versioned in the repo — which is why grepping the tree can never reveal it.

**2. Workflow opt-in — the only code-side hook.**

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production   # <- protection rules attach here
```

Without this key, protection rules never engage, no matter what's configured in settings. `tests.yml` has none.

**3. Runtime enforcement.**
When a job referencing a protected environment starts, it enters a **"Waiting"** state and stays there until one required reviewer approves (via the "Review deployments" banner or the deployments API) — or rejects it. Crucially, **GitHub does not count an approval from the actor who triggered the run**. The actor cannot approve their own deployment; if they're the sole required reviewer, the job waits indefinitely. This is why single-person teams often trigger deploys from a bot account. (The PR-level analog: branch protection's "required approving reviews" also ignore the PR author's own approval.)

So the causal chain in this repo is: **no `environment:` key → no gate**, even if a protected environment existed in settings.

## What's missing from the observations

- The contents of `tests.yml` weren't read — only its path. Its triggers and steps are unknown, though the zero pattern matches strongly imply test-only CI.
- Server-side environment config isn't visible in a file listing. To rule out *dormant* environments (configured but never referenced by a workflow), run `gh api repos/benthomasson/ftl-reasons/environments`.
- No branch protection or CODEOWNERS data was gathered, so PR-level review enforcement is equally unknown.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; read its triggers and jobs to confirm it's test-only CI and see where an `environment:` key would go if gated deploys were ever added.
- [general] `github-environment-protection-rules` — How required reviewers, wait timers, and deployment branch policies are configured in Settings → Environments, entirely outside the repo tree.
- [general] `deployment-approval-api` — The REST API for viewing pending deployments and approving/rejecting them, including why actor-originated approvals don't satisfy the gate.
- [repo] `benthomasson/ftl-reasons` — Query `gh api repos/benthomasson/ftl-reasons/environments` to verify whether any environments (and protection rules) exist server-side despite no workflow referencing them.
- [general] `branch-protection-vs-environment-protection` — The distinction between PR-level required reviews (branch protection) and deployment-level reviews (environment protection), since both are invisible in a repo file listing.

## Beliefs

- `tests-yml-has-no-environment-key` — No job in `.github/workflows/tests.yml` declares an `environment:` key, so no environment protection rule can gate any workflow in this repository.
- `environment-reviewers-are-configured-not-coded` — GitHub stores required reviewers for environments in repository settings / REST API, never in checked-in workflow files, making them invisible to repository greps.
- `github-excludes-actor-approval` — GitHub's deployment protection does not count an approval from the actor who triggered the workflow run, preventing self-approved deployments.
- `doc-matches-are-false-positives` — The `environment` match at `CODE_OF_CONDUCT.md:17` and `reviewer` match at `.claude/skills/reasons/SKILL.md:93` refer to community conduct and belief-system dialectics, not GitHub deployment review.
- `no-custom-actor-guard` — Zero `actor` matches across workflows show the repo implements no custom `github.actor`-based self-review check either.
