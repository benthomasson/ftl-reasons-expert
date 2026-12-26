---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Investigate whether the owning GitHub org has a `.github` repo with reusable workflows and whether rulesets mark any of them required.

## TL;DR

From what's visible in the repository: **no workflow in this repo calls any org-level reusable workflow**, and **nothing local mentions rulesets**. So locally, there's no reusable workflow that a ruleset could be marking "required" for this repo's pipeline. However, both halves of the question — does the owning account's `.github` repo exist with reusable workflows, and do rulesets mark anything required — are **server-side facts that local files cannot definitively confirm or refute**.

## The evidence, step by step

### 1. The repo's entire local CI surface is one file

`list_github_directory_tree` shows `.github/` contains exactly two entries: the `workflows/` directory and `.github/workflows/tests.yml`. There are no other workflow files, no `CODEOWNERS`, no local org config. If org-level reusable workflows were being consumed, they would appear as `uses:` calls inside this file.

### 2. Every `uses:` points at the marketplace

`find_workflow_uses_references` found six `uses:` statements, all in `tests.yml`:

- `actions/checkout@v4` — lines 17, 46, 63
- `astral-sh/setup-uv@v5` — lines 20, 49, 66

An org-level reusable workflow would be invoked as something like `uses: benthomasson/.github/.github/workflows/<name>.yml@<ref>`. None of the six matches have that shape. (The line offsets — 17/20, 46/49, 63/66 — also suggest three similarly structured jobs, each starting with checkout + uv setup.)

### 3. The targeted search for org-level `.github` references came up empty

`find_org_level_dot_github_workflow_refs` searched the whole repo for `\.github/.*\.yml` — the signature of an org-reusable-workflow reference — and returned **0 matches**. Notably, that means even the string `.github/workflows/tests.yml` doesn't appear anywhere as text; nothing in the repo points at any `.github`-hosted workflow, ours or the org's.

### 4. No documentation mentions rulesets or reusable workflows

- `[Rr]uleset` → 0 matches repo-wide
- `[Rr]eusable` → 0 matches repo-wide

`CLAUDE.md` (99 lines) covers the belief-tracking domain model and commands only. `CONTRIBUTING.md` (45 lines) describes a plain PR flow — "make sure the full test suite passes (`pytest`)" then "open a pull request against `main`" — with no mention of required status checks, merge queues, or CI gating. That's *weak* evidence against merge gating, but absence of documentation is not evidence of absence of rulesets.

### 5. Who is the owner?

`CONTRIBUTING.md`'s clone URL, `https://github.com/benthomasson/ftl-reasons.git`, identifies the owning account as **`benthomasson`**. The observations don't tell us whether that's an organization or a personal user account — which matters, because org-level rulesets (including the "required workflows" rule) apply to organizations; a user account could still have a `.github` repo but would rely on repo-level rulesets only.

## What we can conclude

1. **This repo consumes no reusable workflows from any `.github` repo.** Even if `benthomasson/.github` exists and is full of `workflow_call` workflows, none are wired into this repo's CI. There is no local "them" for rulesets to mark required.
2. **No local artifact requires anything.** No branch-protection hints, no ruleset documentation, no required-check mentions anywhere.

## What the observations cannot answer

This is where grepping more files won't help — the missing evidence lives on GitHub's servers:

- **Does `benthomasson/.github` exist?** Needs `gh repo view benthomasson/.github` or `gh api repos/benthomasson/.github/contents/.github/workflows`.
- **Which of its workflows are reusable?** Each candidate needs inspection for `on: workflow_call`.
- **Do rulesets exist and mark anything required?** Rulesets are configured in org/repo settings, not in files. Needs `gh api repos/benthomasson/ftl-reasons/rulesets` (repo-level) and, if it's an org, `gh api orgs/benthomasson/rulesets`.
- **One important caveat:** GitHub's org-level "required workflows" ruleset rule can *inject* a workflow (often stored in a `.github` repo) into targeted member repos with **no trace in the target repo's files** — it only surfaces in the Actions run history and the ruleset API. Local-file absence is therefore genuinely not proof here.
- We also never read the full `tests.yml`, so we don't know its job names (which is what required-status-check rulesets reference) or whether it itself declares `on: workflow_call`.

**Bottom line:** Locally, the answer is a clean "no usage, no evidence of requirements." To answer the question as actually posed — about the org's `.github` repo and its rulesets — you need API calls against GitHub, not more repo searches.

## Topics to Explore

- [repo] `benthomasson/.github` — Run `gh repo view benthomasson/.github` or query its `.github/workflows/` contents to confirm whether the owning account hosts a `.github` repo, and check its workflows for `on: workflow_call` triggers.
- [file] `.github/workflows/tests.yml` — Read the full file to learn the job names/IDs (ruleset required status checks reference these) and the `on:` triggers (to know whether this workflow is itself reusable).
- [general] `github-rulesets-api` — Query `GET /repos/benthomasson/ftl-reasons/rulesets` and `GET /orgs/benthomasson/rulesets` for `required_status_checks` and `required_workflows` rules; rulesets are invisible to local file searches.
- [general] `org-required-workflows` — Understand the org ruleset "required workflows" rule, which injects org-designated workflows into target repos with no local file trace — the one mechanism that could enforce org CI on this repo invisibly.
- [general] `merge-gating-on-main` — Check a recent PR's required-check panel or `GET /repos/benthomasson/ftl-reasons/branches/main/protection` to see whether merges are actually gated, since CONTRIBUTING.md only asks contributors to run `pytest` locally.

## Beliefs

- `tests-yml-uses-only-marketplace-actions` — All six `uses:` statements in `.github/workflows/tests.yml` (lines 17, 20, 46, 49, 63, 66) reference public marketplace actions (`actions/checkout@v4`, `astral-sh/setup-uv@v5`); none invoke a reusable workflow.
- `repo-references-no-org-dot-github-workflows` — A repo-wide search for the org-level reusable-workflow reference pattern (`\.github/.*\.yml`) returned zero matches, so no file in this repo calls a workflow hosted in a `.github` repository.
- `repo-docs-omit-ruleset-and-reusable-mentions` — Zero files match `[Rr]uleset` or `[Rr]eusable`, so local documentation describes no required-check or reusable-workflow policy.
- `owner-account-is-benthomasson` — The clone URL in CONTRIBUTING.md (`https://github.com/benthomasson/ftl-reasons.git`) identifies `benthomasson` as the owning GitHub account; local files don't reveal whether it is an organization or a user.
- `ruleset-enforcement-resides-server-side` — GitHub rulesets (required status checks, required workflows) are stored in org/repo settings and cannot be confirmed or refuted from repository files; an org "required workflow" can even run in member repos without any local file trace.
