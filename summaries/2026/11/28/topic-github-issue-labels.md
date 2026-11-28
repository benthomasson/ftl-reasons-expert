---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Query `gh label list` and search issues for `reasons_lib`; server-side labels are the only plausible remaining home for a shim-removal policy

## What this query is testing

This is an investigation step, not a code path. `gh label list` asks GitHub for repository label metadata, and searching issues for `reasons_lib` asks GitHub’s issue/PR search index for discussion of the shim. Neither can be answered from a local grep: the observations contain no captured output from either command.

The claim being tested is:

> The repo contains `reasons_lib` compatibility shims, but the policy for removing them is not in code. If it exists, GitHub labels/issues are the likely remaining place to find it.

That is a reasonable hypothesis, but the observations do **not** prove it yet.

## Evidence from the repo

The local evidence is clear that `reasons_lib` is a compatibility layer:

- `reasons_lib/__init__.py:1` says:  
  `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
- `reasons_lib/__init__.py:2` does:  
  `from reasons import *`
- The shim scan reports `shim_references.total_count: 33`, with many listed matches such as `reasons_lib/api.py:1`, `reasons_lib/ask.py:1`, `reasons_lib/cli.py:1`, etc. All are line-1 docstrings saying “Backwards-compatibility shim — use `from reasons...` instead.”
- The real package is `reasons/__init__.py`, which defines the actual `Justification`, `Node`, and `Nogood` dataclasses.
- `CLAUDE.md` documents `reasons_lib/` as “backwards-compat shim — re-exports from `reasons/`” and says `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat.”

There is no visible removal policy in the observed code. In particular:

- `gh_label_usage.total_count` is `0`.
- `gh_issue_usage.total_count` is `0`.

So there is no code in the repository that calls `gh label` or `gh issue`. If a shim-removal policy exists, it is not enforced by an in-repo GitHub CLI workflow.

One caveat: the `reasons_lib_references` scan reports `total_count: 0`, even though `CLAUDE.md` contains the literal text `reasons_lib` and shim paths contain it. That likely means the scan was scoped to source identifiers/imports or excluded docs/paths. It should not be read as “nothing in the repo mentions `reasons_lib`.”

## Why server-side labels/issues are the remaining likely place

`gh label list` is a GitHub API query. Labels are server-side metadata; they do not appear in the working tree. Likewise:

```bash
gh issue list --search 'reasons_lib' --state all --limit 100
```

queries GitHub issues/PRs for discussion of the shim. Since the local code only says “this is a backwards-compatibility shim” and does not say “remove after version X” or “remove once no downstream users remain,” the removal policy would naturally live in issue tracker metadata, issue discussion, PR discussion, or label descriptions.

However, labels alone are not policy text. A label such as `deprecation`, `tech-debt`, `backwards-compat`, `breaking-change`, or `shim-removal` only points to issues. To find policy, you need both:

```bash
gh label list --limit 100
gh issue list --search 'reasons_lib' --state all --limit 100
```

Possibly also:

```bash
gh issue list --label '<candidate-label>' --state all
gh pr list --search 'reasons_lib' --state all --limit 100
```

If those return nothing, then no server-side shim-removal policy was found; removing the shims would require an explicit owner decision or a new deprecation issue.

## What is missing

The observations are insufficient to conclude that server-side labels are the “only plausible remaining home.” Missing items include:

- Actual output of `gh label list`.
- Actual output of an issue/PR search for `reasons_lib`.
- The repository owner/name if `gh` is not already scoped.
- The content of `.claude/skills/reasons/SKILL.md`, which is present but not shown.
- Git history or PRs showing when the shims were introduced and whether a removal plan was discussed.
- Confirmation of what the `reasons_lib_references` scan included, since it reports zero despite `CLAUDE.md` containing `reasons_lib`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Shows the core shim pattern: line 1 declares backwards compatibility and line 2 re-exports from `reasons`.
- [file] `CLAUDE.md` — Documents `reasons_lib` as a compatibility alias and describes the intended project structure.
- [file] `.claude/skills/reasons/SKILL.md` — Not included in the observations; may contain operational conventions or removal instructions.
- [general] `git-history-of-reasons_lib-shims` — Commit and PR history may reveal deprecation intent, downstream migration notes, or a planned removal date.
- [general] `github-label-and-issue-output` — The actual `gh label list` and issue-search results are required to verify whether a server-side removal policy exists.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py:1` declares the package a backwards-compatibility shim and `:2` wildcard-imports from `reasons`.
- `reasons-lib-shim-scan-total-count-33` — The `shim_references` observation reports `total_count: 33` line-1 “Backwards-compatibility shim” matches under `reasons_lib/`.
- `gh-label-and-issue-cli-unused-in-repo` — The observed codebase contains zero `gh label` matches and zero `gh issue` matches.
- `reasons-lib-literal-scan-returned-zero` — The `reasons_lib_references` observation reports `total_count: 0`, despite `CLAUDE.md` containing `reasons_lib`, so the scan scope is likely narrower than all repo text.
- `claude-md-documents-reasons-lib-alias` — `CLAUDE.md` states that `reasons/` is importable as `import reasons` and is also aliased as `reasons_lib` for backwards compatibility.
