---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Add a scratch GitHub Actions workflow with both `branches` and `paths` under the same event to empirically confirm that both conditions must match.

# Proving `branches` × `paths` filter semantics with a scratch workflow

The question this task settles: when a single GitHub Actions event (say `push`) carries **both** a `branches` filter and a `paths` filter, does a run get created when *either* condition matches (OR), or only when *both* match (AND)?

GitHub's documented behavior is AND — a workflow runs "only when both filters are satisfied." But docs get misread (people assume OR because values *inside* one filter are OR'd), and the point of a scratch workflow is to watch the behavior directly. The experiment is a 2×2 matrix: push a commit into each combination of (branch matches / doesn't) × (paths match / don't) and observe which pushes create runs. Cells where only one leg matches are the discriminating cases.

## What the current repo tells us

From the observations:

- `.github/workflows/` contains exactly one file, `tests.yml`. The probe will be the second workflow, and can be named so it's obviously disposable.
- `find_branch_filters` (`branches:`) and `find_path_filters` (`paths:`) each returned **0 matches**. No workflow in this repo filters events today, so `tests.yml` triggers on everything. Two consequences: (a) the probe won't collide with existing conventions, and (b) **every experimental push will also trigger `tests.yml`** — you'll need to tell the runs apart by workflow name.
- `find_event_triggers` (`^on:|^  push:|^  pull_request:|workflow_dispatch`) also returned **0 matches**, which is anomalous for a working workflow. The likely explanation is a quoted trigger key (`"on":` — the common workaround for YAML 1.1 parsers that coerce bare `on` to boolean `true`) or unusual indentation. **We cannot confirm without reading the file**, and we should: both to match its style and to learn its `name:` for disambiguating runs. This is the main gap in the observations.
- `find_workflow_docs_mentions` returned 0 matches — neither CLAUDE.md (99 lines) nor CONTRIBUTING.md (45 lines) documents CI conventions. The only relevant guidance is CONTRIBUTING.md's "Submitting changes" section (≈ lines 25–34): fork, branch from `main`, PR against `main`, keep PRs to one logical change.
- The probe is pure CI config — nothing covered by the 211-test suite (CLAUDE.md, "Running Tests": `uv run --extra test pytest tests/ -v`) is touched.

The CONTRIBUTING.md conventions decide *where* to run this: **on your fork**. Pushes to your fork's `main` are unconstrained by upstream branch protection, and the scratch file never needs to appear in an upstream PR at all. (Prerequisite: new forks have Actions disabled by default — enable them on the fork's Actions tab first.)

## The scratch workflow

`.github/workflows/scratch-filter-probe.yml`:

```yaml
# TEMPORARY: empirical probe of GitHub Actions filter semantics.
# Delete after recording the 2x2 results. Do not merge upstream.
name: "Scratch: branches+paths probe"

# NOTE: deliberately NO `workflow_dispatch` — manual dispatch ignores
# `branches`/`paths` filters entirely, so it can't exercise what we test.
on:
  push:
    branches:
      - main
    paths:
      - "scratch/**"   # throwaway dir created for the probe
      - ".github/workflows/scratch-filter-probe.yml"  # the probe counts as a match

permissions:
  contents: read

jobs:
  probe:
    runs-on: ubuntu-latest
    steps:
      - name: Record triggering context
        run: |
          echo "event_name = ${{ github.event_name }}"
          echo "ref_name   = ${{ github.ref_name }}"
          echo "sha        = ${{ github.sha }}"
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # need history for the before..after diff
      - name: Files the paths filter actually saw
        run: |
          if git rev-parse --quiet --verify "${{ github.event.before }}^{commit}" >/dev/null 2>&1; then
            git diff --name-only "${{ github.event.before }}".."${{ github.sha }}"
          else
            echo "(first push to this ref — no 'before' commit)"
            git show --name-only --format='%h %s' "${{ github.sha }}"
          fi
```

Design notes:

- `branches: [main]` mirrors the repo's real integration branch (CONTRIBUTING.md ≈ line 30: "Open a pull request against `main`").
- The probe's own path is inside `paths` so that pushing the file to `main` is itself a matching push — the first push should immediately produce a run, proving the harness works.
- The final step prints `(ref, changed files)` — exactly the filter inputs that produced the run. Each run is self-documenting evidence.
- The `rev-parse` guard handles the all-zeros `github.event.before` you get on a ref's first push.

## The 2×2 experiment

Each cell is one push with exactly one commit touching exactly one file, so cells stay isolated:

| Cell | Push to | File(s) changed | Prediction if AND | Prediction if OR |
|------|---------|------------------|-------------------|------------------|
| 1 | `main` | `scratch/note.md` + probe file | run | run |
| 1b | `main` | probe file only | run (values *within* `paths` are OR'd) | run |
| 2 | `main` | `reasons/cli.py` only | **no run** | run |
| 3 | `probe/filter-semantics` | `scratch/note.md` only | **no run** | run |
| 4 | `probe/filter-semantics` | `reasons/cli.py` only | no run | no run |

Cells 2 and 3 are the discriminating cases — they're where AND and OR disagree. Cell 3 requires branching from `main` *after* the workflow file lands there, so the probe branch carries the workflow (push events use the workflow file at the pushed ref).

```bash
# fork with Actions enabled, then:
mkdir -p scratch && echo probe > scratch/note.md
git switch main
git add .github/workflows/scratch-filter-probe.yml scratch/note.md
git commit -m "scratch: add filter probe" && git push origin main          # cell 1 (+1b on iteration)

echo "# probe" >> reasons/cli.py
git commit -am "scratch: non-matching path on main" && git push origin main  # cell 2

git switch -c probe/filter-semantics
echo probe2 >> scratch/note.md
git commit -am "scratch: matching path off main" && git push origin probe/filter-semantics  # cell 3

echo "# probe" >> reasons/cli.py
git commit -am "scratch: nothing matches" && git push origin probe/filter-semantics          # cell 4
```

## Reading the results

```bash
gh run list --workflow scratch-filter-probe.yml --limit 20 \
  --json headBranch,headSha,event,conclusion

# per-commit verification (filters out tests.yml noise):
gh api repos/<you>/ftl-reasons/commits/<sha>/check-runs --jq '.check_runs[].name'
```

The critical nuance: a non-matching push creates **no run at all** — there is no "skipped" record. Absence *is* the data, so verify it per SHA via the check-runs API (expect `tests.yml`'s job present, "Scratch: branches+paths probe" absent for cells 2–4).

Expected outcome: runs exist only for cells 1 and 1b, matching the AND column — **confirmed: both conditions must match**. That agrees with the documented behavior, so the probe validates the docs and leaves a repeatable harness for anyone who doesn't trust prose. Two subtleties to record alongside:

- Values *inside* one filter are OR'd (cell 1b demonstrates this for `paths`; same for `branches` lists). AND applies only *across* the two filter types.
- Workflow syntax cannot express "branch match OR path match" for one event — duplicate YAML keys (`push:` twice) collide and the second silently replaces the first. The workaround is separate events (`push` + `pull_request`), each evaluating its own filters independently.

## Cleanup and the payoff for `tests.yml`

Delete the probe (`git rm` the file, `rm -rf scratch/`, push to the fork's `main`). Past runs remain visible under a "deleted workflow" label — that's your evidence trail. The scratch file never leaves the fork, so upstream PRs stay focused per CONTRIBUTING.md ≈ lines 33–34.

Why this matters here: `tests.yml` currently has zero filters (0 grep matches for both patterns), so it runs on every push and PR. If the team later wants to skip docs-only CI, the AND finding dictates the safe shape. `push: {branches: [main], paths: [...]}` would **silently disable CI on all feature-branch pushes** — the branches leg fails even for code changes, so contributors lose pre-PR feedback. `paths` alone preserves branch coverage; or pair `push: branches: [main]` with a separate `pull_request:` block.

## What the observations don't cover

1. **`tests.yml` contents** — the 0-hit trigger grep is anomalous (quoted `"on":` is the leading theory). Read it before the probe to match its style and learn its workflow name.
2. **Default branch / branch protection** on `main` — inferred from CONTRIBUTING.md, not confirmed. Protection blocking direct pushes is another reason to use a fork.
3. **Whether Actions is enabled** on the target repo — forks start with workflows disabled.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the trigger block to resolve the anomaly (0 grep matches for `on:`/`push:`/`pull_request:` suggests a quoted `"on":` key) and to learn its workflow `name` so probe runs can be distinguished from its runs
- [general] `push-vs-pull-request-paths-semantics` — On `pull_request`, `paths` evaluates the three-dot diff against the base branch and `branches` filters the PR's *base*, not its head — a second probe is needed to confirm PR-side behavior
- [general] `negative-filter-composition` — How `branches-ignore`/`paths-ignore` AND-compose with positive filters of the other type, and why `branches` + `branches-ignore` on the same event is invalid
- [diff] `.github/workflows/scratch-filter-probe.yml` — Review the filled-in 2×2 results table before deleting the probe, then verify removal keeps upstream PRs focused per CONTRIBUTING.md
- [general] `check-runs-api-observation` — Using `gh api repos/{owner}/{repo}/commits/{sha}/check-runs` to distinguish "no run created" (filter not matched) from "run created but job skipped"

## Beliefs

- `same-event-run-requires-branch-and-path-match` — Under a single event block, a workflow run is created only when the pushed ref matches the `branches` filter AND at least one changed file matches the `paths` filter (AND semantics)
- `filter-list-values-or-together` — Multiple values inside one `branches` or `paths` list are OR'd; the AND applies only across different filter types under the same event
- `tests-yml-is-unfiltered` — Repo-wide greps for `branches:` and `paths:` returned 0 matches, so the sole workflow, `tests.yml`, currently triggers on every push/PR regardless of branch or changed files
- `pr-workflow-targets-main` — CONTRIBUTING.md's "Submitting changes" section requires branching from and PRing into `main`, making `main` the correct value for the probe's `branches` filter
- `workflow-dispatch-bypasses-filters` — Manually dispatched runs ignore `branches`/`paths` filters, so the probe must rely on `push` events to exercise filter semantics
