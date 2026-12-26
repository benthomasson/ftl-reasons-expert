---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Query the repository environments endpoint to inspect actual protection rules that are not stored in code.

# Querying the Repository Environments Endpoint

## What "the environments endpoint" is — and why it's the only source of truth

GitHub environment protection rules — required reviewers, deployment wait timers, deployment branch policies — are configured in the repository's **Settings → Environments** UI and stored **on GitHub's servers**. They have no file representation in the repository, unlike, say, CODEOWNERS or workflow YAML. The only way to inspect what protections *actually* exist is the REST API:

```bash
# List all environments and their protection rules
gh api repos/{owner}/{repo}/environments

# Or a specific one
gh api repos/{owner}/{repo}/environments/{environment_name}
```

A non-empty response looks like:

```json
{
  "total_count": 1,
  "environments": [
    {
      "name": "production",
      "protection_rules": [
        { "type": "required_reviewers", "reviewers": [ ... ] },
        { "type": "wait_timer", "wait_timer": 15 }
      ],
      "deployment_branch_policy": { "protected_branches": true }
    }
  ]
}
```

This is the meaning of the task's phrase *"not stored in code"* — no amount of `git grep` can surface these rules. That's precisely what the observations demonstrate for this repo.

## What the observations show

This repo (Reasons — a belief-tracking system based on Doyle's 1979 TMS, per `CLAUDE.md`) is clean of any environment or GitHub API surface:

1. **No Python references environments or protection.** `grep_environments_protection_in_python` searched all Python for `environments|protection` — **0 matches**. There are no line numbers to cite because the absence *is* the finding.

2. **No GitHub API client anywhere.** `grep_github_api_usage` searched for `api.github.com`, `gh api`, `GITHUB_TOKEN`, and `PyGithub` — **0 matches**. Nothing in the codebase authenticates to GitHub, so nothing in the code could inspect protection rules even in principle.

3. **The single workflow doesn't use environments.** `list_workflows` shows `.github/workflows/tests.yml` is the only workflow. `grep_environment_in_workflows` found **0 matches** for `environment|protection|GITHUB_TOKEN` in it — meaning no job declares an `environment:` key. That matters architecturally: environment protection rules only *gate* a job when that job targets the environment by name. Even if protection rules existed server-side, they would currently be inert with respect to this repo's CI.

4. **Docs are silent too.** `grep_environment_in_docs` returned 0 matches, and the full read of `CLAUDE.md` (99 lines) describes a purely local CLI tool (`uv run reasons ...`) with no deployment or publishing story.

## How you'd actually run the query

Two things the observations do **not** provide, and which are required:

- **The repo slug** (owner/name) — needed to construct the URL.
- **Credentials** — `gh` auth or a token with repo read access, since the endpoint is not public for private repos and even for public repos requires auth to see protection details.

Then:

```bash
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/{owner}/{repo}/environments
```

For this repo the most probable result is `{ "total_count": 0, "environments": [] }` — a library with one test workflow has no reason to have environments. But that's an inference, not a verified fact: someone could have created an environment via the UI with protection rules attached, and **no file in this repo would show any trace of it**. That asymmetry is the whole point of the exercise.

## Gaps in the observations

- **`.github/workflows/tests.yml` was never read** — we only know its path and that it lacks `environment`/`protection`/`GITHUB_TOKEN` strings. Its triggers, `secrets.*` usage, and job structure are unknown.
- **No network probe was performed** — all observations are file-system greps/lists; none actually hit the environments endpoint, so server-side state is unverified.
- **Repository identity is missing** — owner/repo name needed for the query.
- **`.claude/skills/reasons/SKILL.md` was listed but not read** — unlikely to mention environments, but unverified.
- **Adjacent server-side config** (branch protection rules, secrets, required checks) is equally invisible to these greps and equally uninspected.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; reading it confirms its triggers and whether it uses any `secrets.*` beyond what the grep for `GITHUB_TOKEN` ruled out.
- [general] `github-environments-api` — Study `GET /repos/{owner}/{repo}/environments` and the per-environment variant; the sole authoritative source for `protection_rules` since they live server-side.
- [general] `environment-key-binding` — How a job's `environment:` key in workflow YAML binds it to a GitHub environment and triggers its protection rules — the binding absent from this repo.
- [general] `server-side-vs-in-repo-config` — The taxonomy of GitHub configuration that has file representation (workflows, CODEOWNERS) versus settings stored only on GitHub's servers (environment protections, branch protections, secrets).
- [file] `.claude/skills/reasons/SKILL.md` — Listed in `.claude/skills/` but never read; may document repo-specific operational procedures.

## Beliefs

- `tests-yml-has-no-environment-key` — `.github/workflows/tests.yml` — the repo's only workflow — contains no `environment:` block, so no CI job is gated by GitHub environment protection rules.
- `codebase-has-no-github-api-client` — Zero matches for `api.github.com`, `gh api`, `GITHUB_TOKEN`, and `PyGithub` mean nothing in the repository queries or depends on GitHub API state.
- `protection-rules-reside-outside-repo` — Environment protection rules are stored in GitHub's settings store rather than any repo file, so `GET /repos/{owner}/{repo}/environments` is the only authoritative inspection path.
- `file-greps-cannot-prove-no-environments` — The zero-match greps prove only that no file *references* environments; an environment with protection rules could still exist via UI configuration, discoverable only through the API query.
