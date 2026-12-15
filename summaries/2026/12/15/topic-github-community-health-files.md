---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: How GitHub auto-surfaces root-level `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, and issue/PR templates, and why file location and filename matter.

## How GitHub auto-surfaces these files

GitHub uses a convention-based “community health” lookup on the repository’s default branch. It does **not** run code in this repository to decide what to show; it scans for recognized filenames in recognized locations and then links or pre-fills them in the GitHub UI.

From the observations:

- `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md` are present at the repository root. `check_root_level_files` reports them among 11 root entries.
- `CONTRIBUTING.md` was read as lines 1–44 of 45 and contains setup, test, and pull-request instructions, including creating a branch from `main` and opening a PR against `main`.
- `CONTRIBUTING.md` also links to `CODE_OF_CONDUCT.md` with a relative markdown link.
- `CODE_OF_CONDUCT.md` was read as lines 1–60 of 133 and contains a Contributor Covenant-style code of conduct.
- `.github` contains only `workflows/` and `workflows/tests.yml` — 2 total entries. It has no `ISSUE_TEMPLATE` directory and no `PULL_REQUEST_TEMPLATE` file.
- `grep_issue_template_references` searched for `ISSUE_TEMPLATE|PULL_REQUEST_TEMPLATE|issue_template|pull_request_template` and returned `total_count: 0`.

So, in this repo, GitHub can recognize the root-level `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md` as community-health files, but there are currently **no issue or PR templates** present to auto-surface.

A useful mental table:

| File type | GitHub-recognized location | What GitHub does | In this repo |
|---|---|---|---|
| `CODE_OF_CONDUCT.md` | root, `docs/`, or `.github/` | Links from community profile / code-of-conduct surfaces | Present at root |
| `CONTRIBUTING.md` | root, `docs/`, or `.github/` | Links as contribution guidance for issues/PRs | Present at root |
| Issue templates | typically `.github/ISSUE_TEMPLATE/` | Builds the “new issue” template chooser | Absent |
| PR template | root, `docs/`, or `.github/` as `PULL_REQUEST_TEMPLATE.md` | Pre-fills the pull request body | Absent |

### Why filename and location matter

GitHub’s lookup is filename-and-path based, not content based. A file named `CONTRIBUTING.md` at the root is eligible for GitHub’s contributing link. A file named `CONTRIBUTING_GUIDE.md`, or placed in an arbitrary nested directory, is still browsable in the repo but is not guaranteed to be picked up by GitHub’s community-health UI.

Similarly:

- For issue templates, the special path is usually `.github/ISSUE_TEMPLATE/`. A random markdown file in `.github/` is not an issue template.
- For PR templates, GitHub looks for the recognized `PULL_REQUEST_TEMPLATE.md` name in supported locations such as the repository root or `.github/`.
- The `.github` directory is just a container for GitHub-specific configuration. Its presence alone does not make every file inside it special. `tests.yml` is a workflow because it lives under `.github/workflows/`; it is not a community-health file.
- GitHub reads these from the default branch. The `CONTRIBUTING.md` content references `main`, but the observations do not independently confirm the default branch metadata.

### What the observations do and do not prove

The observations prove file presence/absence and content headers. They do **not** include GitHub’s community-profile API response, the rendered “new issue” UI, the rendered PR template, or repository default-branch metadata, so we cannot empirically verify GitHub’s current UI rendering from these observations alone. Also, no application function implements this behavior; the only grep hit for “contributing” in code was `reasons/derive.py:111`, an unrelated docstring: `"ALL contributing agents agree."`

## Topics to Explore

- [file] `CONTRIBUTING.md` — Shows the contribution guidance GitHub would link and contains a relative link to `CODE_OF_CONDUCT.md`.
- [file] `CODE_OF_CONDUCT.md` — Root-level Contributor Covenant text; useful for checking how GitHub’s community profile treats root-level vs `.github/` placement.
- [file] `.github/workflows/tests.yml` — The only current `.github` file; demonstrates that `.github` contains GitHub config, but workflows are unrelated to issue/PR template lookup.
- [general] `github-community-health-paths` — Verify GitHub’s exact supported filenames and locations for code of conduct, contributing, issue templates, and PR templates.
- [general] `issue-template-chooser` — Explore how `.github/ISSUE_TEMPLATE/*.md` and `config.yml` control the new-issue template chooser.

## Beliefs

- `contributing-md-is-root-level` — `CONTRIBUTING.md` exists at the repository root and contains setup, test, and pull-request instructions.
- `contributing-links-code-of-conduct` — `CONTRIBUTING.md` includes a relative markdown link to `CODE_OF_CONDUCT.md`.
- `code-of-conduct-is-present-at-root` — `CODE_OF_CONDUCT.md` is a 133-line root-level Contributor Covenant document.
- `github-dir-contains-only-workflows` — The `.github` directory contains only `workflows/` and `workflows/tests.yml`, with no issue or PR template entries.
- `issue-pr-template-references-absent` — Searching for `ISSUE_TEMPLATE|PULL_REQUEST_TEMPLATE|issue_template|pull_request_template` returned zero matches.
