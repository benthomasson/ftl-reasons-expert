---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# File: CONTRIBUTING.md

# `CONTRIBUTING.md` — Contributor Onboarding Contract

## 1. Purpose

`CONTRIBUTING.md` is the **entry-point document for external contributors**. It owns exactly one responsibility: telling a newcomer how to go from "found the repo" to "merged pull request" without needing to read the source.

It is *not* code, and it is *not* read at runtime. Its consumers are:

- **Humans** opening a first PR (setup + workflow contract).
- **GitHub** — the file is auto-linked in the "New issue" / "New PR" UI and in the repo sidebar, so it is effectively the default answer to "how do I help?".
- **Automation/agents** — note `.claude/skills` and `CLAUDE.md` exist in this repo; a contributing doc that states `pytest` is the gate gives those agents a machine-checkable definition of "done".

What it deliberately does *not* own: architecture explanation (`README.md`, `CLAUDE.md`), release notes (`CHANGELOG.md`), or behavioural norms (`CODE_OF_CONDUCT.md`, which it delegates to).

## 2. Key Components

The file has five sections, each a small contract.

### Setup block (`## Setting up`)
```bash
git clone https://github.com/benthomasson/ftl-reasons.git
cd ftl-reasons
python -m venv .venv
source .venv/bin/activate
pip install -e ".[test]"
```
- Pins the **canonical upstream URL** and the **editable-install** expectation (`-e`), meaning contributors are expected to run the working tree, not a wheel.
- The `[test]` extra is a *hard dependency on `pyproject.toml`*: it must define an extra literally named `test` that pulls in `pytest` (and `pytest-cov`). If someone renames that extra, this document silently breaks.
- `source .venv/bin/activate` is POSIX-only — Windows contributors are implicitly unsupported/on their own, an unstated assumption.

### Test block (`## Running tests`)
```bash
pytest
```
- Contract: **bare `pytest` from the repo root is sufficient**. No `-m unittest`, no Makefile, no tox/nox, no `--cov` flag required. That implies `tests/conftest.py` + default rootdir discovery (`pyproject.toml` present ⇒ rootdir) handle path setup so `import reasons` / `import reasons_lib` resolve without `PYTHONPATH` tweaks.
- The parenthetical "no additional plugins beyond pytest-cov" is a **dependency constraint on `pyproject.toml`'s `test` extra**: it forbids `pytest-xdist`, `pytest-asyncio`-style plugins, etc. Without that constraint, parallel collection (`-n auto`) or async test support wouldn't be assumed elsewhere.

### Submission workflow (`## Submitting changes`) — numbered 1–4
- Branch *from* `main`, PR *against* `main` ⇒ trunk-based-ish model, PRs are the only integration path.
- **Step 2 is a requirement, not advice**: "Add tests for any new behaviour or bug fix." This is the enforcement mechanism for the `tests/` tree (~70 files listed, one per module/feature — `test_derive.py`, `test_verify.py`, `test_mcp_server.py`, …). The convention is visible in the layout: `reasons/derive.py` ⇒ `tests/test_derive.py`.
- **Step 3** defines the merge gate as the *full* suite, and **step 4** requires PR descriptions to state *what changed and why* (rationale, not just diff narration).
- Closing line: "one logical change per PR" — a scope rule, not a technical one.

### Bug reporting (`## Reporting bugs`)
- Channel: GitHub issues.
- The explicitly requested artifact is a **minimal reproduction** — "a short command sequence or test case". This is the doc's only error-reporting contract: a bug report should be convertible into a `tests/test_*.py` case or a `reasons <cli>` invocation (see `reasons/cli.py`).

### CoC section
- One-line delegation to `CODE_OF_CONDUCT.md` (Contributor Covenant) with "by participating you agree" — the act of participating is the acceptance mechanism, no CLA/sign-off mentioned anywhere.

## 3. Patterns

- **Progressive-disclosure doc**: setup → verify → change → report → conduct. Each section is short enough to skim; no section assumes the previous one's internals.
- **Delegation / single-responsibility for docs**: conduct rules live in `CODE_OF_CONDUCT.md`, not duplicated here. Same idiom as the codebase splitting `review.py` / `review_premises.py` / `review_justifications.py` — one file, one concern.
- **Documentation-as-gate**: the commands in the doc are literally the CI commands. `pytest` in `CONTRIBUTING.md` and the workflow under `.github/workflows/` should be the same invocation; divergence is the main doc-rot risk.
- **Convention by example**: the doc never spells out the `reasons/<module>.py` ↔ `tests/test_<module>.py` naming rule, but the two-line "tests live in `tests/`" plus the repo layout teaches it.
- **Copy-pasteable fenced blocks**: every command is in a fenced `bash` block with no placeholders to edit — the setup block is runnable verbatim.

## 4. Dependencies

**No imports** — it is prose, so it has no runtime dependency graph, no `imported_by`, and cannot raise. Its *documentation* dependencies are real, though:

Depends on (must stay true or the doc lies):
- `pyproject.toml` — provides the `test` extra and the project metadata that makes `pip install -e ".[test]"` work, and defines rootdir for pytest.
- `tests/` + `tests/conftest.py` — makes bare `pytest` pass and gives fixtures for the ~70 test modules.
- `CODE_OF_CONDUCT.md` — the CoC link target.
- The GitHub remote `https://github.com/benthomasson/ftl-reasons.git` and the `main` default branch.
- `.github/workflows/` — implicitly, CI must run the same `pytest` for the "make sure the full test suite passes" claim to be verifiable pre-merge.

Depended on by:
- GitHub's contribution UI (auto-surfaced on issues/PRs).
- `.claude/skills` / `CLAUDE.md` workflows, if they instruct agents to read contributing guidance.
- Nothing in `reasons/` or `reasons_lib/` — no code reads this file, so no import cycle or load-order concern.

## 5. Flow

There is no control flow, but there is an intended **linear human workflow** with a feedback loop at the end:

1. `git clone` → `python -m venv .venv` → `source .venv/bin/activate` → `pip install -e ".[test]"` (environment creation; editable install so subsequent edits are live).
2. `pytest` (baseline sanity — establishes green before touching anything).
3. Fork + branch from `main` → edit `reasons/`/`reasons_lib/` → add `tests/test_<thing>.py` → `pytest` again.
4. Push → open PR against `main` with a what+why description → review → merge.
5. If broken in the wild: open an issue with a repro → that repro becomes a new test (loop back to step 3).

Data transformation is only textual: a bug report becomes a failing test; a failing test becomes a commit on a branch; the branch becomes a PR.

## 6. Invariants

Rules the document asserts (and which a maintainer must keep enforced):

- **`main` is the only integration branch** — both the branch source and the PR target.
- **The full test suite must pass before merge.** Not "the new tests" — the whole `pytest` run.
- **New behaviour and bug fixes carry tests.** No untested feature PRs by policy.
- **One logical change per PR.** Bundling unrelated changes is a stated review obstruction.
- **PR descriptions must include rationale**, not just a diff.
- **Bug reports must be minimal** — a short command sequence or a test case; a prose-only report is under-specified by this doc's own standard.
- **The `test` extra name is fixed** at `"test"` and its plugin surface is pinned to `pytest` + `pytest-cov`.
- **Participation implies CoC acceptance** (no separate signature).
- **Editable install is the supported dev mode** (`-e`), so local `reasons/` edits take effect without reinstall.

## 7. Error Handling

No code path, so no exceptions — but the doc defines the *human* error-handling protocol:

- **Failures surface as process exit codes** from `pytest`; the doc gives no guidance on interpreting them, no `-x`/`--lf`/`-k` refinement, and no note on `pytest-cov` `--cov-fail-under` thresholds (none claimed).
- **No escalation path is defined** beyond "open an issue" — no maintainer contact, no discussion forum, no security-disclosure address (a genuine gap: vulnerabilities are not routed anywhere in this file).
- **No retry/flake policy** is stated; a flaky suite would stall step 3 with no documented remedy.
- **Silent failure modes a maintainer should watch**: (a) `[test]` extra renamed in `pyproject.toml` ⇒ setup block fails with `pip` "no such extra"; (b) `main` renamed ⇒ branch instructions wrong; (c) a pytest plugin added to the extra ⇒ the "no additional plugins" sentence becomes false; (d) a contributor's bare `pytest` failing due to missing `conftest.py` path setup would look like their bug, not a doc bug.

**Maintenance notes worth flagging:** the doc omits linting/formatting (`ruff`, `black`, `mypy`), the dual `reasons/` vs `reasons_lib/` package layout (a newcomer will hit this immediately and won't know which to edit), CLI-registration steps for adding a `reasons` subcommand, and any reference to `.github/workflows/` CI job names.

## Topics to Explore

- [file] `pyproject.toml` — Confirms the `test` extra exists, which pytest/coverage deps it pins, and whether lint/type-check tooling is declared but undocumented.
- [file] `tests/conftest.py` — Explains how bare `pytest` resolves `reasons` and `reasons_lib` imports without `PYTHONPATH` (the assumption the Setup section relies on).
- [general] `reasons-vs-reasons_lib-layout` — Two near-identical package trees; contributors need to know which one is canonical, whether they're mirrored, and whether both must be edited together.
- [general] `ci-workflow-parity` — Compare `.github/workflows/` invocation against the documented `pytest` command; divergence means the doc's merge gate is stale.
- [function] `reasons/cli.py:main` — The concrete entry point a "short command sequence" bug repro would target.

## Beliefs

- `contributing-md-requires-pyproject-test-extra` — `pip install -e ".[test]"` only works if `pyproject.toml` defines an extra named exactly `test`.
- `bare-pytest-is-the-merge-gate` — The document designates an unadorned `pytest` run from the repo root as the sole required pre-merge check.
- `test-plugin-surface-is-pinned-to-pytest-and-cov` — The doc asserts no pytest plugins beyond `pytest-cov` are used, constraining the `test` extra.
- `contributing-md-delegates-conduct-to-code-of-conduct` — Behavioural rules are defined solely in `CODE_OF_CONDUCT.md` and referenced, not restated.
- `new-tests-required-per-change` — The submission policy mandates tests for every new behaviour or bug fix, matching the one-`test_<module>.py`-per-module layout under `tests/`.
- `pull-requests-target-main-exclusively` — Both branch creation and PR submission are specified against `main`, with no release/backport branches documented.
