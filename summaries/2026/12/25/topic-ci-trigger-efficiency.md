---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Compare branch/path filtering strategies for avoiding unnecessary runs on docs-only or unrelated changes.

# Comparing Branch/Path Filtering Strategies for `tests.yml`

## What the Observations Actually Establish

This repo has exactly **one CI workflow**: `.github/workflows/tests.yml` (`list_github_workflows`, `total_entries: 1`). Four separate greps against the workflows directory all returned **zero matches**:

| Grep | Pattern | Matches | What this rules out |
|---|---|---|---|
| path/branch filters | `paths-ignore\|paths:\|branches-ignore\|branches:` | 0 | No static path or branch filtering of any kind |
| dynamic filter actions | `paths-filter\|changed-files\|skip-ci\|\[skip` | 0 | No `dorny/paths-filter`, no `tj-actions/changed-files`, no skip-marker handling |
| docs mentions | `docs\|\.md\|markdown` | 0 | No docs-specific logic anywhere in the workflow |
| conditional skips | `if: \|github.event_name\|github.event.action\|concurrency` | 0 | No job-level conditions, no event branching, no concurrency groups |

**The current state is an unfiltered baseline.** Every event that matches `tests.yml`'s triggers runs the complete suite — per CLAUDE.md's "Running Tests" section that's `uv run --extra test pytest tests/ -v` against **211 tests**, with the suite living in `tests/` under pytest + pytest-cov (CONTRIBUTING.md:21–23). A one-character typo fix to CONTRIBUTING.md (a 45-line pure-documentation file) costs a full test run today.

**Critical caveat:** none of the greps searched for `on:`, `push:`, or `pull_request:`. The observations prove which filters are *absent*, but never reveal the trigger block they would attach to. Everything below about current behavior is inference from absence — I'll flag what's unverified as we go.

## The Strategies, Compared

A useful mental model: each strategy makes the "skip this run" decision at a different point in the pipeline.

### Strategy A — Native path filters (`paths` / `paths-ignore`)

```yaml
on:
  push:
    branches: [main]
    paths-ignore:
      - '/*.md'      # root docs only — see the wrinkle below
      - 'docs/**'
  pull_request:
    paths-ignore:
      - '/*.md'
      - 'docs/**'
```

Evaluated by GitHub at **event ingestion**: no run object is created, zero runner-minutes, nothing appears on the PR.

Trade-offs:
- **Deny-list vs allow-list.** `paths-ignore` fails *open* (unknown file types still trigger CI — safe); `paths` fails *closed* (a new source directory you forgot to list silently skips CI — dangerous, though arguably feasible here since the surface is small: `reasons/`, `reasons_lib/`, `tests/`, `pyproject.toml`). If you go allow-list, remember to include `.github/workflows/tests.yml` itself, or you can edit CI without ever testing it.
- **Required-check interaction.** If `tests.yml` ever becomes a required status check, native path filters *break mergeability* for docs-only PRs — the check simply never reports. This is the single biggest argument against Strategy A in branch-protected repos.
- Diff semantics differ between `push` (commit range) and `pull_request` (three-dot diff against base), with merge-commit edge cases.

### Strategy B — Native branch filters (`branches` / `branches-ignore`)

CONTRIBUTING.md:26–30 documents the contribution flow: "create a branch from `main`" and "Open a pull request against `main`". So filtering to `main` matches the documented process exactly:

```yaml
on:
  push:
    branches: [main]   # no more runs on every feature-branch push
  pull_request:
    branches: [main]
```

This is the **highest-value, lowest-risk change available**: if the workflow currently triggers on both `push` and `pull_request` (unverified — trigger block never read), each push to a PR branch currently fires two full runs. Branch filtering collapses that to one. Limitation: it does nothing for docs-only changes landing on `main` itself.

### Strategy C — Dynamic filter actions (`dorny/paths-filter`, `tj-actions/changed-files`)

A small `changes` job computes outputs; downstream jobs gate on them via `if: needs.changes.outputs.tests == 'true'`.

- **Pros:** per-job granularity; the sentinel `changes` job *always* runs and reports, which keeps required status checks green on docs-only PRs (fixing Strategy A's main weakness); allow-list semantics.
- **Cons:** third-party action dependency (supply-chain surface); costs a small job per event even when everything downstream is skipped; **overkill for a repo with exactly one job to gate** — which the zero matches for `paths-filter|changed-files` confirm isn't in use today.

### Strategy D — Commit-message skip markers (`[skip ci]`)

GitHub natively honors `[skip ci]` / `[ci skip]` in the head commit message. Zero config, but:
- **Global** — skips *every* workflow. Tolerable only while `tests.yml` is the sole workflow (currently true per `list_github_workflows`), scales badly the moment a deploy/publish workflow appears.
- **Author-controlled** — a stray marker on a code change silently skips validation.
- **Undocumented** — CONTRIBUTING.md's "Submitting changes" section (lines 24–33) gives contributors detailed PR guidance and never mentions the convention.
- **Invisible** — it appears nowhere in the workflow file; readers of `tests.yml` can't see the behavior exists.

### Strategy E — Job-level `if:` conditionals

Conditionals on static event metadata (`github.event_name`, action types) are evaluated before runner provisioning, so they're cheap. But expressing "docs-only" this way requires changed-file data, which requires a detection job first — at which point you've rebuilt Strategy C. The zero matches confirm none exist.

### Strategy F — Concurrency groups (adjacent, not filtering)

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

This doesn't skip runs — it **cancels superseded ones** (rapid successive pushes to the same PR). It complements A/B: filters stop *irrelevant* runs, concurrency stops *redundant* ones. Zero matches confirm it's absent.

### Summary

| Strategy | Decision point | Cost when skipped | Granularity | Required-check safe | Fit for this repo |
|---|---|---|---|---|---|
| A `paths`/`paths-ignore` | Event ingestion | Zero | Per event | ✗ (breaks on docs-only PRs) | ✔ Recommended, scoped |
| B `branches`/`branches-ignore` | Event ingestion | Zero | Per event | ✔ | ✔ Recommended first |
| C Dynamic filter actions | Job graph | One small job | Per job | ✔ | Overkill (one job) |
| D `[skip ci]` markers | Commit authoring | Zero | All-or-nothing | ✗ | Defer |
| E Job `if:` + event data | Pre-provision | ~Zero | Per job | ✔ | Subsumed by C |
| F Concurrency | Run time | Partial (runs start, then cancel) | Per ref | ✔ | Nice-to-have |

## The Repo-Specific Wrinkle: Markdown Is Data, Not Just Docs

In most repos, `paths-ignore: ['**.md']` is the standard docs filter. Here it's **risky**. CLAUDE.md's Project Structure shows:

- `reasons/import_beliefs.py` — "Parse beliefs.md into network"
- `reasons/export_markdown.py` — "Generate beliefs.md from network"
- `tests/test_import_beliefs.py` — "beliefs.md import"
- `tests/test_export_markdown.py` — "Markdown export"

Markdown is a **belief-data interchange format with round-trip tests**. A blanket `**.md` ignore would suppress CI for beliefs.md-format changes and any `.md` fixtures the import/export tests read. The safer pattern is `/*.md` (root-level docs only: README, CONTRIBUTING.md, CODE_OF_CONDUCT.md — referenced at CONTRIBUTING.md:42 — and CLAUDE.md), which still triggers runs for nested markdown like test fixtures and data files.

## Recommendation

1. **Branch filters first** (`push.branches: [main]`, PRs against `main`) — biggest win, zero risk, matches CONTRIBUTING.md:26–30.
2. **Targeted `paths-ignore`** with `/*.md` + `docs/**` — deny-list semantics that fail open, so environment-affecting files (`pyproject.toml`, uv lockfile) can never be accidentally filtered out.
3. **PR concurrency group** with `cancel-in-progress: true`.
4. **Defer** dynamic actions and skip markers until there's more than one workflow or job to gate.

## What the Observations Can't Tell Us

- **`tests.yml` was never read in full** — no `on:` block, no jobs, no runner config. The greps prove filters are absent, not what triggers exist.
- Whether root docs files actually exist on disk (CODE_OF_CONDUCT.md is only *referenced* at CONTRIBUTING.md:42), and whether a root-level `beliefs.md` data file exists.
- Whether the import/export tests read `.md` fixtures from the repo tree — this decides `**.md` vs `/*.md` safety.
- Whether CI exists outside `.github/workflows` (pre-commit, tox, nox) — observations only covered the workflows directory.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full `on:` block and jobs; the four greps prove no filters exist but never reveal the triggers those filters would attach to.
- [file] `tests/test_import_beliefs.py` — Determine whether import tests read `.md` fixtures from the repo tree; this decides whether `**.md` path-ignores are safe or must be scoped to `/*.md`.
- [general] `push-vs-pull-request-diff-semantics` — How GitHub evaluates `paths` filters differently on push (commit range) versus pull_request (three-dot diff), and the merge-commit edge cases.
- [general] `required-status-checks-and-path-filters` — Why native path filters break branch-protection mergeability on docs-only PRs, and how an always-reporting sentinel job fixes it.
- [repo] `dorny/paths-filter` — The reference dynamic-filtering action; evaluate its supply-chain trade-offs if this repo's CI ever grows beyond one job.

## Beliefs

- `repo-contains-single-workflow` — `.github/workflows` contains exactly one file, `tests.yml`, so any skip mechanism (including `[skip ci]`) currently affects only the test pipeline.
- `tests-yml-has-no-static-filters` — `tests.yml` contains no `paths`, `paths-ignore`, `branches`, or `branches-ignore` keys, so every triggering event runs the full workflow unfiltered.
- `tests-yml-has-no-conditional-skip-logic` — The workflow contains no filter/changed-files actions, no `[skip` marker handling, no `if:` conditions, and no `concurrency` group (all four greps returned zero matches).
- `prs-target-main-branch` — CONTRIBUTING.md (lines 26–30) directs contributors to branch from and open PRs against `main`, defining the branch scope any filtering strategy should use.
- `beliefs-md-is-a-data-format-not-docs` — `reasons/import_beliefs.py` and `reasons/export_markdown.py` round-trip beliefs.md, so markdown changes are not always docs-only and blanket `**.md` ignores can suppress relevant test runs.
