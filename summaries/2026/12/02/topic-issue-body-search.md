---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Run `gh search issues "reasons_lib"` to actually cover the issue/PR-body half of the objective, which no current observation touches

## Explanation

The instruction calls out a gap in the observations, not a gap in the code. Here is what it means.

### What `reasons_lib` is

`reasons_lib` is a **backwards-compatibility shim package**, not a first-class module. The evidence:

- `CLAUDE.md` (line ~13 in the "Project Structure" block): `reasons/  # importable as 'import reasons' (also aliased as reasons_lib for backwards compat)`.
- `pyproject.toml` explicitly ships both: `packages = ["reasons", "reasons_lib"]` (under `[tool.setuptools]`).
- `CHANGELOG.md` under **0.3.0**: `Renamed from 'rms' to 'reasons' (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study`. This is the rename event that made a compat alias necessary.
- There is no `reasons_lib/` file listed in `CLAUDE.md`'s tree beyond the single line "backwards-compat shim — re-exports from reasons/".

So "find/verify all references to `reasons_lib`" is the objective. That objective has two halves: (a) references inside the repo's code, and (b) references in GitHub issue/PR bodies.

### Half (a) — local code — is what the observations actually cover

- `search_all_reasons_lib_references` returned `total_count: 0`. This is expected, not surprising: a re-export shim of the form `from reasons import *` / `from reasons import Node, Network, ...` contains no literal string `reasons_lib` in its file contents. A content regex therefore finds nothing even though the directory exists (and `pyproject.toml` proves it exists by listing it in `packages`).
- `search_objective_and_issue_pr_language` (`objective|issue/PR|PR-body|gh search issues|search issues`) also returned `0` matches — meaning the codebase itself contains no test harness, script, or note that would exercise the GitHub side of the search.
- `search_code_for_issue_pr_objective_terms` returned 24 hits, but every one is incidental: comments in `reasons/derive.py` (lines 47, 58) about "negative claim (bug/issue/gap)", docstrings in `reasons/report_gated.py` referencing "problems/open-issues report", test docstrings like `tests/test_access_tags.py` "(issue #38)" and `tests/test_check_stale_issue25.py` "(issue #25)". None of these are references to `reasons_lib` — they just happen to match the word "issue".

So local content search has been exhausted and yielded nothing useful for the objective.

### Half (b) — issue/PR bodies — is untouched

None of the observations run a GitHub query. `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `pyproject.toml`, and `.github/workflows/tests.yml` were all read from disk. The only `.github` entry is `tests.yml` — no issue templates or PR-body content. There is no observation entry with `gh search issues ...` output, and no repo/owner identifier was captured for a `gh` command to target.

That is precisely why the instruction says:

> Run `gh search issues "reasons_lib"` to **actually cover the issue/PR-body half of the objective, which no current observation touches**.

`gh search issues` searches issue **and** PR titles/bodies (PRs are issues in GitHub's API), so a single command covers both. The rename in `CHANGELOG.md` 0.3.0 (`rms` → `reasons`) almost certainly generated issue/PR chatter referencing the old alias — e.g., discussion of whether to keep `reasons_lib`, deprecation tickets, or import-path bugs. That context cannot be reconstructed from local files.

### What is missing from the observations

1. **No GitHub output.** There is no observation of results from `gh search issues`, so we cannot assert whether `reasons_lib` appears in any issue/PR body.
2. **No repository identifier.** `gh search issues` needs an `owner/repo` qualifier (or a current working directory inside the repo); the observations don't include `git remote -v` or a `.git/config` read.
3. **No shim source.** `reasons_lib/__init__.py` was never read, so we don't know exactly which symbols are re-exported — relevant if the objective includes assessing whether the shim is still needed.
4. **No `git log`/`git blame` for the 0.3.0 rename**, which would reveal the PR that introduced `reasons_lib` (likely referenced in `CHANGELOG.md` 0.3.0 but with no issue number attached there).

Without running `gh search issues "reasons_lib"` (and without the repo qualifier), the issue/PR half of the objective is objectively incomplete — the local evidence cannot substitute for it.

## Topics to Explore

- [general] `gh search issues reasons_lib` — The missing observation: run it with the repo qualifier (e.g., `<owner>/<repo>`) to enumerate issue/PR bodies mentioning the shim.
- [file] `reasons_lib/__init__.py` — Inspect exactly which symbols the backwards-compat shim re-exports, to judge whether it is still load-bearing or removable.
- [file] `pyproject.toml` — Confirm the `packages = ["reasons", "reasons_lib"]` entry and the `project.scripts` (`reasons`, `reasons-mcp`) that define the public surface.
- [file] `CHANGELOG.md` — The 0.3.0 entry documents the `rms`→`reasons` rename that created the need for `reasons_lib`; PR/issue numbers attached to later entries show the changelog's GitHub conventions.
- [general] `deprecation-plan-for-reasons-lib` — Whether the shim has a stated removal target, which would be the likely subject of any issue/PR body mentioning it.

## Beliefs

- `pyproject-lists-reasons-lib-as-package` — `pyproject.toml`'s `[tool.setuptools]` section sets `packages = ["reasons", "reasons_lib"]`, so the shim is shipped in the distribution as `ftl-reasons`.
- `reasons-lib-is-backwards-compat-shim` — Per `CLAUDE.md`, `reasons_lib/` is a backwards-compat shim that re-exports from `reasons/`, making `import reasons_lib` equivalent to `import reasons`.
- `reasons-renamed-from-rms-in-0.3.0` — `CHANGELOG.md` 0.3.0 records the rename from `rms` to `reasons` for CLI, library, and package, which is the event that motivated the `reasons_lib` alias.
- `reasons-lib-content-search-finds-zero-matches` — `search_all_reasons_lib_references` returned `total_count: 0`, consistent with a shim whose files contain no literal `reasons_lib` string.
- `no-observation-queries-github-issues-or-prs` — Every observation is a local file read or repo-wide content search; `search_objective_and_issue_pr_language` returned 0 matches, so the issue/PR-body half of the objective has no supporting evidence yet.
