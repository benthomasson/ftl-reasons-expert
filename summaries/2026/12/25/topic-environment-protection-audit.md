---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Combine API results with workflow environment references to identify unprotected or unused environments.

# Combining API Results with Workflow Environment References

## The method: a two-sided join

The audit works because neither data source answers the question alone:

- **The GitHub API** (`GET /repos/{owner}/{repo}/environments`) tells you which environments *exist* and what `protection_rules` they have (required reviewers, wait timers, branch policies). It cannot tell you whether anything actually uses them.
- **Workflow files** tell you which environments are *referenced* via the `environment:` key on a job. They cannot tell you whether the environment exists or is protected.

Joining the two sets produces the classification:

| | Referenced in workflows | Not referenced |
|---|---|---|
| **In API, `protection_rules` empty** | Unprotected **and** used — highest risk | Unprotected **and** unused |
| **In API, protected** | Healthy | Unused |
| **Not in API** | Referenced-but-missing: auto-created on first run with zero rules (or a typo) | n/a |

One wrinkle: environments can also be targeted by *external* CD tools through the Deployments API (`POST /repos/{owner}/{repo}/deployments`) without any workflow file mentioning them. So "not referenced in workflows" only means "unused" after checking deployment history.

## What the observations establish

**The workflow-reference side of the join is provably empty.** The repo has exactly one workflow file — `.github/workflows/tests.yml` — and `grep_environment_in_workflow_files` returned **0 matches** for `environment` in it. Since a job must declare a literal `environment:` key (even dynamic values like `${{ matrix.env }}` still require the key), zero occurrences means no job targets any environment. There's no ambiguity from dynamic names because the key itself is absent.

**The API side is missing.** This is the critical gap: `grep_gh_api_usage` found **0 matches** anywhere in the repo, so there's no in-repo tooling that queries the API, and the observations never captured an environments listing. We have Set B (empty) but not Set A.

## Noise the join must exclude

A naive repo-wide grep for "environment" produces five false positives from the Python code — but these are **environment variables**, an entirely different concept from GitHub Actions deployment environments:

- `reasons/hf.py:35` — documents the `REASONS_HF_ORG` env var
- `reasons/mind_service.py:14` — config precedence ("explicit params > environment variables")
- `reasons/llm.py:222` — requires the `GOOGLE_CLOUD_PROJECT` env var
- `tests/test_embeddings.py:184` and `:575` — `test_url_from_environment` / `test_embed_model_from_environment`, which use `monkeypatch` to inject env vars

`CODE_OF_CONDUCT.md:17` ("positive environment") is pure prose. This is exactly why the observations scoped a separate grep to `.github/workflows/` — conflating runtime env vars with Actions environments is the most common mistake in this kind of audit.

## What can be concluded right now

Given an empty reference set, the logic collapses to a single dependency:

- **If the API returns zero environments** (`total_count: 0`), the audit is done: nothing is unprotected, nothing is unused.
- **If the API returns any environments**, every one of them falls into the "unused by workflows" quadrant — candidates for deletion (which also retires their scoped secrets) *or* for investigation, since external tooling may still deploy to them.
- The "unprotected **and** used" case cannot occur here, because nothing is used.

The audit's outcome is therefore fully determined by the API response, which we don't have.

## What's insufficient in the observations

1. **The API results themselves** — no `gh api repos/{owner}/{repo}/environments` output was captured; we don't even have the owner/repo slug.
2. **Contents of `.github/workflows/tests.yml`** — if it calls external reusable workflows via `uses:`, those jobs could declare `environment:` against *this* repo, invisible to a local grep.
3. **Org-level environments** (`/orgs/{org}/environments`), if the repo belongs to an org.
4. **Deployment history** — needed to distinguish "unused" from "deployed by external tools."

Commands to complete the audit:

```bash
# Set A — what exists and how it's protected
gh api repos/OWNER/REPO/environments \
  --jq '.environments[] | {name, rules: [.protection_rules[].type]}'

# Tiebreaker for "unused": deployment history (external CD tools count)
gh api repos/OWNER/REPO/deployments --paginate \
  --jq '.[].environment' | sort -u
```

---

## Topics to Explore

- [general] `github-environments-api` — Run `gh api repos/{owner}/{repo}/environments` (and `/orgs/{org}/environments` if applicable) to fetch the missing half of the join; inspect `protection_rules` and `deployment_branch_policy` per environment.
- [file] `.github/workflows/tests.yml` — The only workflow; confirm zero `environment:` usage and check whether it calls external reusable workflows (`uses:`) that could declare environments against this repo.
- [function] `tests/test_embeddings.py:test_url_from_environment` — Monkeypatch-based pattern for env-var-driven config; clarifies the app's runtime environment-variable contract as distinct from Actions environments.
- [file] `reasons/mind_service.py` — Documents the config precedence "explicit params > environment variables" (line 14); the canonical place to see which env vars the service actually consumes.
- [file] `.claude/skills/reasons/SKILL.md` — The repo ships a Claude skill; a natural home to codify this environment-audit procedure as a repeatable checklist.

## Beliefs

- `workflows-contain-zero-environment-references` — `.github/workflows/tests.yml`, the only workflow file, contains no occurrence of `environment`, so no job declares a GitHub Actions deployment environment.
- `python-environment-matches-are-env-vars` — All five Python matches (`reasons/hf.py:35`, `reasons/mind_service.py:14`, `reasons/llm.py:222`, `tests/test_embeddings.py:184`, `tests/test_embeddings.py:575`) refer to runtime environment variables, not Actions deployment environments.
- `repo-has-no-gh-api-invocations` — No code in the repo calls `gh api` (0 grep matches), so the environments inventory must be fetched out-of-band via the CLI.
- `any-api-environment-is-unreferenced` — Because the workflow-reference set is empty, every environment returned by the environments API would be classified as unused-by-workflows; the audit outcome depends entirely on that API response.
- `mind-service-prefers-explicit-params` — `reasons/mind_service.py` resolves service config with explicit parameters taking precedence over environment variables, per the docstring at line 14.
