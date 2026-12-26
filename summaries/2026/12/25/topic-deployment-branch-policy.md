---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Learn how deployment branch policies restrict which refs can deploy to an environment.

# Deployment Branch Policies: What the Observations Actually Show

## Short answer

**This codebase does not implement, configure, or exercise deployment branch policies.** The observations are insufficient to answer the question from this repo alone — but they're sufficient to prove *why*: this project (a Python library called "reasons") has a single CI workflow and no deploy pipeline whatsoever. Below I'll explain the mechanism, then walk through why each observation rules it out here.

## The concept: how deployment branch policies restrict refs

Deployment branch policies are a GitHub Actions **environment protection rule**. They live at the platform level (repo Settings → Environments → *env name* → Deployment branches), not in workflow YAML. The enforcement chain is:

1. A workflow job opts into an environment via the `environment: <name>` key.
2. When the run reaches that job, GitHub evaluates the run's `github.ref` (e.g., `refs/heads/main`, `refs/heads/release/*`, `refs/tags/v1.2.0`).
3. If the ref doesn't match the environment's allowed branch/tag patterns, the job fails with a `deployment_branch_policy` violation and the deployment never starts.

So there are always two halves: a **workflow-side hook** (the `environment:` key) and a **repo-side policy** (managed in settings or via the REST API at `/repos/{owner}/{repo}/environments/{env}/deployment-branch-policies`).

## Why none of this exists in this repo

**No environment opt-in.** `find_environment_references_in_workflows` returned **0 matches**. The only workflow, `.github/workflows/tests.yml`, never declares `environment:` on any job. Without that key, deployment branch policies never fire — there's nothing for them to gate.

**No deploy workflows.** `list_github_workflows` shows exactly one file: `.github/workflows/tests.yml`. Every "deploy" hit from `find_deploy_references` is a false positive:

- `.git/hooks/push-to-checkout.sample:43` — Git's shipped sample-hook boilerplate, not project code.
- `reasons/pg.py:4` — a storage-backend docstring ("Enables concurrent writers and multi-tenant deployment"), about Postgres, not CI.
- `tests/test_derive.py:786, 794` — a test fixture node literally named `"safe-to-deploy"`.
- `tests/test_network_cache.py:157` — a fixture node described as "The widget configuration for deployment".
- `tests/test_build_wiki.py:42, 106, 110, 114` — fixture nodes `"deploy-ci-pipeline"` and `"deploy-prod"`; line 114 asserts `"[deploy-prod](deploy.md#deploy-prod)" in result`, which is testing markdown link generation in a wiki builder, not deployment.

**No branch logic.** All 167 `branch` matches from `find_branch_references` sit under `.git/hooks/*.sample` (pre-rebase, update, pre-push templates). None are in project source.

**No policy configuration.** The single `policy` match — `tests/test_build_wiki.py:39` (`"caching-ttl-policy"`) — is yet another test fixture node name about cache TTLs.

**No programmatic management.** `find_ref_checking_logic` (0 matches for `refs/`, `github.ref`, `heads/`) and `find_github_api_usage` (0 matches for `api.github.com`, `gh api`, `/environments`) confirm the repo neither gates on refs itself nor manages environment policies via the API.

## What's missing

To see deployment branch policies in action you would need:

1. A workflow job with `environment:` (e.g., a `deploy` job in a `.github/workflows/deploy.yml`) — the trigger that activates policy enforcement.
2. Policy configuration, either in GitHub repo settings (invisible to codebase searches) or codified in tooling like Terraform or a script hitting the `deployment-branch-policies` endpoints.
3. Ref-aware logic reading `github.ref` and branching on it.
4. Deployment documentation — `.claude/skills/reasons/SKILL.md` exists but wasn't searched for content, and may or may not describe a deployment story.

If this repo deploys anything, the branch policy would live entirely in GitHub's settings UI — outside what these observations can see.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; inspect its `on:` triggers and job structure to confirm nothing opts into an environment or gates on refs.
- [file] `.claude/skills/reasons/SKILL.md` — Project documentation that likely explains what the "reasons" library does and whether deployment is even a goal.
- [general] `github-environment-protection-rules` — GitHub's docs on environments, required reviewers, and deployment branch policies — the `environment:` key plus pattern matching against `github.ref`.
- [general] `deployment-branch-policy-api` — The REST endpoints under `/repos/{owner}/{repo}/environments/{env}/deployment-branch-policies`, which is how such policies can be codified and audited outside the settings UI.
- [function] `reasons/pg.py` — Its docstring mentions "multi-tenant deployment"; worth reading to check whether it hints at infrastructure or hosting tooling elsewhere.

## Beliefs

- `tests-yml-is-sole-workflow` — `.github/workflows/tests.yml` is the only GitHub Actions workflow file in the repository.
- `no-job-declares-environment` — No workflow job declares an `environment:` key, so GitHub environment protection rules (including deployment branch policies) are never triggered in this repo.
- `deploy-strings-are-test-fixtures` — The "deploy" identifiers at `tests/test_derive.py:786`, `tests/test_network_cache.py:157`, and `tests/test_build_wiki.py:42` are knowledge-graph node names in test fixtures, not deployment pipeline definitions.
- `branch-matches-confined-to-git-hook-samples` — Every `branch` match in the observations lives in `.git/hooks/*.sample` files, which are Git-shipped templates unrelated to project logic.
- `no-ref-gating-logic` — Nothing in the repo matches `refs/`, `github.ref`, or `heads/`, so no code performs ref-based deployment gating.
