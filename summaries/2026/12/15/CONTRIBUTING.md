---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# File: CONTRIBUTING.md

# `CONTRIBUTING.md` — Contributor Onboarding Guide

## Purpose

`CONTRIBUTING.md` is the project's **social contract for contributors**. It is a pure documentation file (no executable code), and it owns a single responsibility: describing the fastest path from "interested stranger" to "merged pull request" for the `ftl-reasons` repository.

Concretely it encodes five contributor-facing policies:

1. **Bootstrap** the dev environment (lines 8–14).
2. **Run** the test suite (lines 18–20, 22–23).
3. **Submit** a change via fork + branch + PR (lines 25–34).
4. **Report** bugs via GitHub issues (lines 36–39).
5. **Enforce** the Contributor Covenant (lines 41–44).

Note the repository is called `ftl-reasons` (line 1, line 9), while the Python packages shipped are `reasons/` and `reasons_lib/` (see repo tree). The guide never mentions either package name explicitly — it points only at the repository, the `[test]` extra, and `tests/`.

## Key Components

Because the file is markdown, "components" are its sections, code blocks, and outbound links. Treat each as an API in the sense that a reader must be able to follow it literally.

### 1. Setup block (lines 8–14)

```bash
git clone https://github.com/benthomasson/ftl-reasons.git
cd ftl-reasons
python -m venv .venv
source .venv/bin/activate
pip install -e ".[test]"
```

- **Contract**: a fresh clone plus this exact 5-command sequence produces a working dev environment.
- `pip install -e ".[test]"` requires a `[project.optional-dependencies]` table with a `test` key in `pyproject.toml`. That key is not defined in this file — it is an **implicit dependency on `pyproject.toml`**. If someone renames the extra (e.g. `dev` or `tests`), this doc silently breaks.
- Editable install (`-e`) means contributors run the in-repo code directly, which matches the presence of `reasons.db` and `tests/` at the repo root.
- Only POSIX shell syntax is given (`source .venv/bin/activate`). Windows contributors must translate (`\.venv\Scripts\activate`), a gap worth noting.

### 2. Test block (lines 16–23)

```bash
pytest
```

- Bare invocation → relies on pytest's default collection (`test_*.py` / `*_test.py` under `tests/`, per the repo tree).
- Explicitly constrains the plugin surface: **"no additional plugins beyond pytest-cov"** (line 22–23). This is a deliberate statement of hygiene — contributors must not accidentally introduce a plugin dependency that CI may not install.

### 3. PR checklist (lines 25–34)

Four numbered steps that act as gate requirements:

1. Fork and branch from `main`.
2. Add tests for any new behaviour or bug fix.
3. Full suite must pass locally.
4. PR against `main` with change + rationale.

Followed by a stylistic rule (lines 33–34): one logical change per PR.

### 4. Bug-report section (lines 36–39)

Requires a **minimal reproduction** — either a command sequence or a test case. This is intentionally stronger than "please describe the bug"; it implies that a failing test case in `tests/` is the preferred artefact, which pairs naturally with the "add tests" rule in step 2.

### 5. Code of Conduct (lines 41–44)

Links to `CODE_OF_CONDUCT.md` (a sibling file in the repo root) and states participation implies acceptance.

## Patterns

- **Linear onboarding ladder**: Setup → Test → Submit → Report → CoC. Each section is self-contained and prerequisite for the next; a returning contributor can jump straight to "Submitting changes".
- **Copy-pasteable fenced code**: Every executable step lives inside a ```` ```bash ```` block. This is the idiomatic GH-flavoured Markdown convention for guides that will be read both on GitHub and in editors.
- **Implicit contract-by-reference**: The guide delegates authoritative details to three other files — `pyproject.toml` (via `.[test]`), `tests/` (via pytest default rootdir), and `CODE_OF_CONDUCT.md` (via markdown link). This is the classic "docs-as-pointer" pattern: keep the guide short, keep truth in code/config.
- **Voice**: second-person, imperative, short sentences. Consistent with the Contributor Covenant ecosystem and GitHub's template guides.
- **Ending on conduct**: standard for OSS projects that want a "you must be civil" statement to be the last thing a reader sees.

## Dependencies

There are no `import`s, but there **are** coupling relationships worth naming.

**Depends on (outbound edge → target):**
- `pyproject.toml` — for the `test` extra referenced by `pip install -e ".[test]"`.
- `tests/` — for `pytest` to find anything to run.
- `CODE_OF_CONDUCT.md` — targeted by the markdown link on line 43.
- `https://github.com/benthomasson/ftl-reasons.git` — the git URL on line 9.
- `pytest` + `pytest-cov` — implied by lines 18–23.

**Depended on by (inbound edges):**
- Nothing in Python code. However, the GitHub UI surfaces `CONTRIBUTING.md` automatically in the new-issue / new-PR sidebars, so every external contributor passes through it.
- The repo's `README.md` and `CLAUDE.md` likely point at it too (typical for OSS repos), though that is not visible from this file.

**Notably absent dependencies** (things a contributor might expect but will not find here):
- No linter / formatter / type-checker (no `ruff`, `black`, `mypy`, `pre-commit`).
- No mention of `reasons_lib/` or how `reasons/` and `reasons_lib/` relate — a nontrivial omission given the duplicated module trees.
- No mention of `CLAUDE.md`, `CHANGELOG.md`, or the `reasons.db` fixture.
- No mention of the MCP server / HF integration flows in the repo.

## Flow

There is no runtime; the "flow" is the reader's journey through the doc and the sequence of commands it strings together:

1. Read intro → confirm repo is `ftl-reasons`.
2. Follow **Setting up** → clone, `cd`, create `.venv`, activate, editable install with test extras.
3. Follow **Running tests** → `pytest` picks up `tests/test_*.py` (≈80 files per the tree) and conftest fixtures from `tests/conftest.py`.
4. Follow **Submitting changes** → fork → branch from `main` → write code + tests → run `pytest` → open PR to `main`.
5. If instead something broke, follow **Reporting bugs** → open GitHub issue with minimal repro.
6. Read **Code of Conduct** → accept terms.

The intended state transition is: `anonymous reader → local dev environment → contributor with branch → PR author`.

## Invariants

Rules the document enforces on contributors (and, by extension, on maintainers who accept PRs against it):

- **Branch invariant**: every change branches from `main` and every PR targets `main` (lines 27, 30). No branch names other than `main` are stated as valid base branches.
- **Test invariant**: any new behaviour or bug fix **must** come with tests (line 28). There is no stated exemption (no "trivial docs changes" carve-out).
- **Green-suite invariant**: the full test suite must pass *locally* before the PR is opened (line 29).
- **PR-size invariant**: one logical change per PR (line 33–34). Bundle PRs are explicitly discouraged.
- **Plugin invariant**: no additional pytest plugins beyond `pytest-cov` (lines 22–23).
- **Repro invariant**: a bug report without a minimal reproduction is implicitly below the bar for what the guide considers helpful (lines 38–39).
- **CoC invariant**: participation implies acceptance of `CODE_OF_CONDUCT.md` (line 44).

These are soft-enforced (by review/rejection), not mechanically enforced by any script inside this file.

## Error Handling

The file is not executable, so there is no error handling in the code sense. What it *does* define is the **process by which errors in the project are handled**:

- Runtime bugs → GitHub issues, with a **minimal reproduction** (a command sequence or a failing test case) as the load-bearing artefact (lines 38–39).
- The guide contains no fallback path for environment-setup failures (e.g. broken `pytest` install, missing `test` extra). A contributor who hits one has no documented next step — only the implicit "open an issue".
- It contains no CI-policy failures either: the doc asserts "run `pytest` locally" but never says what happens if local and CI disagree (e.g. different Python versions or the `reasons.db` fixture being checked in).

The only explicit "error" artefact it prescribes is *a minimal failing test*, which conveniently is also the thing **Submitting changes** step 2 mandates for bug fixes — so bugs and fixes share the same shape (a new test file under `tests/`).

## Topics to Explore

- [file] `pyproject.toml` — Defines the `test` extra that `pip install -e ".[test]"` relies on; the guide literally does not work if this table is absent or misnamed.
- [file] `CODE_OF_CONDUCT.md` — The actual document behind the link on line 43; needed if you want to know the enforcement contacts and escalation path.
- [file] `tests/conftest.py` — Shared pytest fixtures used across the ~80 test modules; the "just run pytest" instruction assumes these fixtures work out of the box.
- [general] `reasons-vs-reasons_lib` — Investigate the two parallel module trees under `reasons/` and `reasons_lib/`; the contribution guide never says which one is installed by the editable install or which one contributors should edit.
- [file] `CLAUDE.md` — May contain additional agent-facing contributor conventions that this human-facing guide omits (lint rules, allowed imports, etc.).

## Beliefs

- `contributing-targets-main-branch` — All pull requests described by this file fork from and are opened against the `main` branch.
- `contributing-requires-tests` — Every new behaviour or bug fix must be accompanied by tests under `tests/`.
- `contributing-installs-test-extra` — The prescribed setup command `pip install -e ".[test]"` requires a `test` optional-dependency extra defined in `pyproject.toml`.
- `contributing-restricts-pytest-plugins` — The project uses pytest with no additional plugins beyond `pytest-cov`.
- `contributing-one-change-per-pr` — Each pull request is expected to contain exactly one logical change.
- `contributing-bug-report-needs-repro` — Bug reports must include a minimal reproduction (a short command sequence or a test case).
- `contributing-adopts-contributor-covenant` — The project's Code of Conduct is the Contributor Covenant, linked at `CODE_OF_CONDUCT.md`.
