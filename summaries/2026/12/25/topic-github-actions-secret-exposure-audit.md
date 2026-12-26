---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Review patterns that combine `secrets.*` with checkout or execution of PR-controlled code.

# Reviewing `secrets.*` in Combination with PR-Controlled Code

## The pattern and why it matters

GitHub Actions has two trust models for pull-request events, and the entire security review hinges on which one a workflow uses:

| Trigger | Secrets available? | Code on runner by default | Risk when combined with `secrets.*` |
|---|---|---|---|
| `pull_request` (from a fork) | No — GitHub withholds secrets | PR merge ref | Low (safe by design) |
| `pull_request` (same-repo branch) | Yes | PR merge ref | Real — PR code executes with secrets in scope |
| `pull_request_target` | Yes — full secret access, write-capable token | Base branch ref, *unless overridden* | High — the classic "pwn request" |
| `workflow_run` after a PR workflow | Yes | Whatever the workflow checks out | High — stealth variant |

The dangerous combination — the thing a reviewer greps for — is a workflow where **all three** ingredients coexist:

1. **An attacker-influenced trigger** where secrets are available (`pull_request_target`, same-repo `pull_request`, `workflow_run` after PR),
2. **PR-controlled code materialized onto the runner** (`actions/checkout` of `head.sha`/`head.ref`, or executing repo code: `make`, `npm test`, Docker builds), and
3. **A secret read** (`${{ secrets.* }}`) reachable from that execution context.

The canonical anti-pattern:

```yaml
on: pull_request_target        # secrets available; runs on base branch
steps:
  - uses: actions/checkout@v4
    with:
      ref: ${{ github.event.pull_request.head.ref }}  # ❌ PR-controlled code
  - run: npm test              # ❌ executes PR code
    env:
      TOKEN: ${{ secrets.NPM_TOKEN }}  # ❌ exfiltratable by the PR author
```

Each observation grep probes one ingredient of this conjunction:

| Grep pattern | What it detects | Matches found |
|---|---|---|
| `secrets\.` | Secret reads — the exfiltration target | **0** |
| `pull_request` | PR triggers; substring match also catches `pull_request_target` | **0** |
| `actions/checkout` | Code materialized onto the runner | **0** |
| `github\.event\.pull_request` | PR-context refs/titles — head checkouts and injection vectors | **0** |
| `permissions:` | Explicit GITHUB_TOKEN scoping (defense-in-depth) | **0** |

## What the observations show for this repo

The repository's entire Actions surface is a single file: `.github/workflows/tests.yml`. Every risk-probing grep returned zero matches, and because there are no matches, there are **no line numbers to cite** — the absence itself is the finding.

Read as a conjunction test: the dangerous pattern requires PR trigger **AND** secrets **AND** PR-code execution. Here, *each conjunct independently fails*. Per this evidence:

- No workflow reads any secret, so there is no exfiltration target.
- No `pull_request`/`pull_request_target` trigger exists, so no workflow runs in response to PR events at all.
- No `actions/checkout` step and no `github.event.pull_request` reference exists, so no PR-controlled code path enters a runner.
- The `pull_request_target` pwn-request trigger specifically would have been caught by the `pull_request` grep (substring match), so its absence is reasonably supported.

**Verdict: the `secrets.*` + PR-code combination does not occur in the searched scope.** The attack surface this review pattern targets appears absent.

## Confidence limits — what the observations do not tell us

1. **The content of `tests.yml` was never read.** All conclusions rest on zero-match greps, not file inspection. The grep scope (repo root vs. `.github/workflows`, hidden-directory inclusion, YAML file-type filters) is unstated.
2. **Zero matches for `actions/checkout` in a repo with a *tests* workflow is atypical.** Most test workflows check out code. Either (a) the grep scope excluded `.github/` or `.yml` files — which would invalidate all five results — or (b) the workflow genuinely delegates (reusable workflow via `workflow_call`, a `uses:` action that fetches itself, or a dispatch-only workflow).
3. **Greps that would miss real variants:** a `workflow_run` pwn request (checks out `github.event.workflow_run.head_sha` — contains neither probed pattern); indirect code execution (`git clone` in a `run:` step, Docker build contexts, local composite actions under `.github/actions/`, which were never enumerated); secrets usage in reusable workflows defined outside `.github/workflows`.
4. **No `permissions:` block** means GITHUB_TOKEN scopes fall back to repo/org defaults — a separate (lesser) finding worth confirming.

The single highest-value missing observation is the raw YAML of `.github/workflows/tests.yml`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only workflow in the repo; its actual triggers, steps, and `env` blocks are the ground truth behind every zero-match grep, and a tests workflow with no `actions/checkout` is unusual enough to verify directly.
- [general] `workflow-run-pwn-requests` — How `workflow_run` chains after a PR-triggered run to regain secret access while checking out the PR head SHA; this variant contains neither `pull_request` nor `github.event.pull_request` and is invisible to the greps used here.
- [general] `indirect-code-execution-paths` — Ways PR-controlled code reaches a runner without matching `actions/checkout`: `git clone` in `run:` steps, Docker build contexts, local composite actions (`uses: ./.github/actions/...`), and reusable workflows via `workflow_call`.
- [general] `default-github-token-permissions` — With zero `permissions:` blocks, effective token scopes come from repository/organization defaults; confirm whether those defaults are read-only or read-write.
- [general] `grep-scope-verification` — All five greps returned zero, including patterns nearly ubiquitous in CI; confirm the search included the hidden `.github/` directory and `.yml` files before trusting the absence evidence.

## Beliefs

- `repo-defines-single-workflow` — The repository's entire GitHub Actions surface consists of exactly one file, `.github/workflows/tests.yml`, with no other workflow files under `.github/workflows`.
- `no-secrets-reference-found` — The `secrets\.` grep returned zero matches, so no workflow in the searched scope reads any repository, organization, or environment secret.
- `no-pull-request-trigger-found` — Zero matches for `pull_request` means neither `pull_request` nor `pull_request_target` triggers exist in the searched scope, so no workflow runs in response to PR events.
- `no-permissions-block-found` — No workflow defines a `permissions:` block, so GITHUB_TOKEN scopes fall back to repository/organization default settings.
- `tests-yml-content-unobserved` — The raw content of `.github/workflows/tests.yml` was never directly read; every security conclusion in this review rests on zero-match greps whose search scope is unstated.
