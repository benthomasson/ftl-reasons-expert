---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Understand why `pull_request_target` and `workflow_run` can expose secrets when combined with untrusted code execution.

## Explanation

The observations are **insufficient to point to a concrete vulnerable workflow**. The only observed workflow file is `.github/workflows/tests.yml`, and every relevant search returned zero matches:

- `pull_request_target`: 0 matches
- `workflow_run`: 0 matches
- `secrets\.`: 0 matches
- `github.event.(pull_request|workflow_run)`: 0 matches
- `actions/checkout`: 0 matches

The observation set also does **not include workflow file contents or line numbers**, so there is no specific line to cite. Based on the gathered data, this codebase does not currently demonstrate either risky pattern or secret usage. To fully audit it, we would need the actual contents of `.github/workflows/tests.yml` and any other workflow files that may not have been listed.

Conceptually, the risk comes from mixing a **privileged workflow context** with **untrusted code or data execution**:

- `pull_request_target` runs in the context of the base repository. Unlike `pull_request` from a fork, it can have access to repository secrets and a write-capable token. If the workflow checks out or executes code from the pull request head, attacker-controlled PR code can run with those secrets available and exfiltrate them.
- `workflow_run` runs in the default-branch context after another workflow completes and can also have secrets or elevated permissions. If it downloads artifacts, caches, or checkout refs produced by an untrusted workflow and then executes or trusts that data while secrets are available, the untrusted workflow can poison the path that leads to secret exposure.

The dangerous pattern is therefore not just using `pull_request_target` or `workflow_run`; it is combining those privileged events with untrusted code execution, artifact consumption, or checkout of attacker-controlled refs while secrets are in scope.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only observed workflow file; inspect its triggers, checkout refs, secret usage, and shell commands for privileged-event plus untrusted-code combinations.
- [general] `pull-request-target-privileged-context` — Understand how base-repository secrets and tokens differ between `pull_request` and `pull_request_target`.
- [general] `workflow-run-artifact-trust-boundary` — Explore how artifacts or checkouts from a triggering workflow can become an untrusted input to a privileged `workflow_run` job.
- [general] `github-actions-secret-exposure-audit` — Review patterns that combine `secrets.*` with checkout or execution of PR-controlled code.
- [general] `untrusted-checkout-refs` — Learn which `actions/checkout` refs, such as PR head SHAs, introduce attacker-controlled code into a job.

## Beliefs

- `github-workflows-contains-tests-yml` — The only observed workflow entry is `.github/workflows/tests.yml`.
- `pull-request-target-not-observed` — No observed workflow content matches `pull_request_target`.
- `workflow-run-not-observed` — No observed workflow content matches `workflow_run`.
- `workflow-secrets-not-observed` — No observed workflow content matches `secrets\.`.
- `workflow-checkout-not-observed` — No observed workflow content matches `actions/checkout`.
