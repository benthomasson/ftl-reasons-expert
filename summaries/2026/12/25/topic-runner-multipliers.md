---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Clarifies standard runners vs larger runners vs self-hosted runners.

# Standard vs Larger vs Self-Hosted Runners — How This Repo Uses (Only) the First Kind

## TL;DR

This repository runs its entire CI on **standard GitHub-hosted runners**. The `.github/workflows` directory contains exactly one file — `tests.yml` — and all three of its jobs request the same runner:

- `.github/workflows/tests.yml:11` — `runs-on: ubuntu-latest`
- `.github/workflows/tests.yml:29` — `runs-on: ubuntu-latest`
- `.github/workflows/tests.yml:60` — `runs-on: ubuntu-latest`

There are **zero** references to self-hosted runners and **zero** references to larger runners anywhere in the codebase. If you came here wondering which of the three runner families this project depends on: it's the standard one, uniformly, with no per-job specialization.

## The taxonomy, concretely

`runs-on` is a label expression, and it's the *only* knob in a workflow file that decides which machine executes a job. The three families differ in who owns the machine, how it's selected, and how it's billed:

| | Standard | Larger | Self-hosted |
|---|---|---|---|
| **Who hosts it** | GitHub | GitHub | You |
| **Hardware** | Small fixed-spec VM (classically 2 vCPU / 7 GB RAM on Linux; GitHub has been raising specs for public repos) | 4–64 vCPU, with memory- and storage-optimized variants | Whatever you register |
| **Selection syntax** | `runs-on: ubuntu-latest`, `ubuntu-24.04` | `runs-on: ubuntu-latest-4-core` (or custom labels; must be explicitly assigned to the repo/org) | `runs-on: self-hosted` or `[self-hosted, linux, x64]` |
| **Lifecycle** | Ephemeral — fresh VM per job | Ephemeral — fresh VM per job | Persistent by default (ephemeral mode is opt-in config) |
| **Cost** | Free on public repos; draws the included minutes quota on private | Billed per-minute *even on public repos* | No Actions-minute billing, but you pay for the infrastructure |
| **In this repo?** | ✅ All 3 jobs | ❌ 0 matches | ❌ 0 matches |

## What the observations actually prove

The negative results here are as informative as the positive ones:

- **`find_self_hosted_references` → 0 matches.** No workflow targets `self-hosted`, so no job can land on contributor- or org-owned hardware.
- **`find_larger_runner_references` → 0 matches** for `larger|ubuntu-latest-[0-9]|premium`. That pattern covers the canonical larger-runner label shape (`ubuntu-latest-4-core` starts with `ubuntu-latest-4`), so nothing is slipping through.
- **`find_runs_on_in_yaml` → 0 matches.** There are no `.yaml`-extension workflow files; the `runs-on` search over `.yml` files is complete coverage. Nothing hides in a differently-named file.
- **Three separate `runs-on` lines** at lines 11, 29, and 60 strongly implies three distinct jobs — a matrix strategy would produce only one `runs-on` line per job definition.

One subtlety worth internalizing: `ubuntu-latest` is a **reserved label** that only GitHub's standard hosted fleet can satisfy. A self-hosted runner can never claim it, and larger runners live in their own label namespace. So regardless of what runners exist in org-level settings — which aren't visible in-repo — these three jobs can *only* ever execute on a standard GitHub-hosted VM. The label namespaces are what keep the three categories from colliding.

## Why standard runners are the right call for this workload

- The test suite is pure Python: 211 tests via pytest with pytest-cov as the only plugin (per `CLAUDE.md` and `CONTRIBUTING.md`). Nothing is CPU- or RAM-bound, so a 2–4 vCPU VM is not a bottleneck.
- `CONTRIBUTING.md` describes a fork-and-PR flow against `github.com/benthomasson/ftl-reasons`, i.e. a public GitHub repo — where standard runner minutes are free. A larger runner would introduce per-minute billing for zero benefit.
- Self-hosted runners would only make sense if the project needed something GitHub doesn't offer (GPUs, internal network access, warm build caches) — none of which applies to a SQLite-backed belief-tracking library.

If the suite ever grows slow, the sensible escalation path is: parallelize within a job (pytest-xdist) → split into a matrix → *then* consider a larger runner for the heaviest job.

## The one gotcha with the current configuration

`ubuntu-latest` is a **rolling alias, not a pin**. GitHub migrated it from 22.04 to 24.04 in late 2024 and will migrate it again. That means the CI environment can change underneath the repo with no diff to review. Since this project depends on SQLite (via Python's stdlib binding), an OS-level Python/SQLite bump is the kind of silent change that could break a test. Pinning `runs-on: ubuntu-24.04` is the defensive alternative.

## What's missing from the observations

I can only see the `runs-on` lines, not the full workflow file — so the **job names, steps, actions used, triggers, caching, timeouts, and concurrency settings are unknown**. I can tell you precisely what the jobs run *on*, but not what they *do*. Additionally, neither `CLAUDE.md` (99 lines — entirely about the TMS design, commands, and test structure) nor `CONTRIBUTING.md` (45 lines — local venv + `pytest` setup only) documents CI at all, and the README contains zero "runner" mentions. Contributors have no in-repo documentation of the CI environment.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full workflow to learn what the three jobs at lines 11, 29, and 60 actually do (test, lint, build?), and whether they use caching, timeouts, or concurrency controls.
- [general] `ubuntu-latest-alias-drift` — How GitHub's `ubuntu-latest` alias migrates between Ubuntu versions over time, and when pinning an explicit version like `ubuntu-24.04` is worth losing the free upgrades.
- [general] `larger-runner-provisioning` — How GitHub-hosted larger runners are configured at the org/repo level, their default label format (`ubuntu-latest-4-core`), autoscaling, static IPs, and per-minute billing even on public repos.
- [repo] `actions/runner` — The open-source agent that self-hosted runners execute; its docs clarify the security model and why public repos with fork PRs should not expose self-hosted runners.
- [file] `CONTRIBUTING.md` — Contributor documentation covers only local `pytest`; consider whether CI expectations (and the runner environment) should be documented for contributors.

## Beliefs

- `all-ci-jobs-use-standard-runners` — Every `runs-on` directive in the repo (`.github/workflows/tests.yml` lines 11, 29, 60) requests `ubuntu-latest`, a standard GitHub-hosted runner.
- `ubuntu-latest-is-reserved-hosted-label` — The `ubuntu-latest` label can only be satisfied by GitHub's standard hosted fleet, so these jobs can never land on larger or self-hosted runners regardless of org-level runner configuration.
- `workflows-dir-contains-single-workflow` — `.github/workflows` contains exactly one file (`tests.yml`), so all runner selection logic is centralized in one place.
- `repo-references-no-alternate-runner-types` — Repo-wide searches for `self-hosted` and for larger-runner labels (`larger`, `ubuntu-latest-<digit>`, `premium`) both return zero matches.
- `contributing-docs-omit-ci-runners` — Neither `CONTRIBUTING.md` nor `CLAUDE.md` mentions CI or its runners; contributor documentation covers only local `pytest` execution.
