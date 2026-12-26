---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Learn which `actions/checkout` refs, such as PR head SHAs, introduce attacker-controlled code into a job.

## The Trust Model: Who Controls the Ref?

The security question for any `actions/checkout` step boils down to: **who controls the commit being checked out?** Two things decide it:

1. **The `ref:` input.** When omitted, the action checks out whatever commit triggered the workflow (`github.sha` / the event's merge ref). When `ref:` is present and interpolated from `github.event.*`, the value may be attacker-supplied.
2. **The trigger.** The same default resolves to different commits — with very different trust levels — depending on the event:

| Trigger | Default checkout resolves to | Attacker-controlled? | Secrets exposed? |
|---|---|---|---|
| `push` | The pushed commit | No — requires write access | Yes |
| `pull_request` (fork) | Merge commit `refs/pull/N/merge` — PR head merged into base | **Yes** | No (withheld from forks; read-only token) |
| `pull_request_target` | Base branch HEAD (trusted) | Not by default — but `ref: ${{ github.event.pull_request.head.sha }}` pulls attacker code into a secrets-enabled context (the classic "pwn request") | Yes |
| `workflow_run` | Default branch HEAD (trusted) | Not by default — but `ref: ${{ github.event.workflow_run.head_sha }}` or artifact downloads do | Yes |
| `schedule` / `workflow_dispatch` | Default branch HEAD | No | Yes |

So the audit procedure is: (a) enumerate every checkout, (b) check for explicit `ref:` inputs, (c) check for `github.event` interpolation, (d) check which triggers exist. The observations ran exactly this audit.

## Applying It to This Repo

`.github/workflows/tests.yml` is the **only** workflow in the repository (`.github/` contains just the `workflows/` dir and this one file), and it has exactly three checkout steps:

- `.github/workflows/tests.yml:17` — `uses: actions/checkout@v4`
- `.github/workflows/tests.yml:46` — `uses: actions/checkout@v4`
- `.github/workflows/tests.yml:63` — `uses: actions/checkout@v4`

Checking each audit step against the observations:

1. **No explicit refs.** The `ref:` search returned **zero matches**, so all three steps use the default ref.
2. **No `github.event` interpolation.** Zero matches — no attacker-supplied event payload (PR head SHA, head branch name, etc.) reaches ref selection, or indeed any other step input in the file.
3. **No PR-family triggers.** Zero matches for `pull_request`, `workflow_run`, *and* `pull_request_target`.

**Conclusion: none of the three checkouts can currently resolve to attacker-controlled code.** With no PR-family triggers, every run's `github.sha` is a commit on a repository branch or the default branch — writable only by collaborators. The dangerous pwn-request pattern requires two ingredients (`pull_request_target` + an explicit head-SHA ref), and this file has neither. Even the milder `pull_request` case (attacker code checked out, secrets withheld) can't occur because the trigger doesn't exist.

This matters concretely: whatever follows each checkout — presumably the test command from `CLAUDE.md` (`uv run --extra test pytest tests/ -v`, 211 tests) — *executes* the checked-out tree, so the ref's trust level is the trust level of everything the job runs. Today that's collaborator code; the file is one pull request away from being otherwise.

## What the Observations Don't Tell Us

- **The `on:` block was never read.** The negative searches tell us what the trigger *isn't*; they don't confirm what it *is* (`push`? `schedule`? `workflow_dispatch`?). Both trusted, but worth confirming.
- **Job boundaries are unknown.** We can't tell whether lines 17, 46, 63 are three separate jobs or which steps execute after each checkout.
- **No data on secrets, `permissions:` blocks, or `persist-credentials`.** These determine the blast radius *if* an attacker-controlled ref were ever introduced. Note that `actions/checkout` leaves the `GITHUB_TOKEN` in `.git/config` by default — harmless while all code is trusted, a token-harvesting vector the moment it isn't.
- **Tag pinning.** All three steps pin `actions/checkout@v4` by **mutable tag**, not commit SHA — a supply-chain boundary adjacent to (but distinct from) the ref question.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the `on:` block and job structure to confirm which trusted trigger(s) exist and which jobs own the checkouts at lines 17, 46, and 63.
- [general] `pwn-request-pattern` — How `pull_request_target` plus an explicit `ref: ${{ github.event.pull_request.head.sha }}` combines trusted secrets with untrusted code — the two-halves pattern this repo currently lacks.
- [general] `github-context-trust-boundaries` — Which `github.event.*` fields are attacker-controlled per trigger (`pull_request.head.sha` vs `pull_request.base.sha`, `workflow_run.head_sha`) and how they can flow into `ref:`, `run:` steps, and artifact paths.
- [general] `checkout-persist-credentials` — Why `actions/checkout` leaves the `GITHUB_TOKEN` in `.git/config` by default, and when `persist-credentials: false` becomes necessary.
- [repo] `repo-write-permissions-and-secrets` — Branch protection and configured secrets determine the blast radius if a PR-family trigger is ever added to this workflow.

## Beliefs

- `checkout-default-ref-maps-to-github-sha` — All three `actions/checkout@v4` steps (`.github/workflows/tests.yml:17`, `:46`, `:63`) omit `ref:`, so each checks out the triggering event's default ref rather than any event-supplied SHA.
- `pr-trigger-absence-prevents-fork-code-checkout` — `.github/workflows/tests.yml` contains zero occurrences of `pull_request`, `pull_request_target`, and `workflow_run`, so none of its checkouts can resolve to a fork PR head SHA or merge commit.
- `tests-yml-contains-no-github-event-interpolation` — No `github.event.*` expression appears in `tests.yml`, blocking attacker-supplied event data from reaching ref selection or any other step input.
- `checkout-action-pinned-by-mutable-tag` — All three checkout steps reference `actions/checkout@v4` by mutable tag rather than a full commit SHA, leaving the action's own code resolved through a movable reference.
- `single-workflow-contains-all-checkouts` — `.github/workflows/` holds exactly one workflow file (`tests.yml`), so the repository's entire checkout-ref attack surface consists of its three checkout steps.
