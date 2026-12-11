---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: The missing observation: run it with the repo qualifier (e.g., `<owner>/<repo>`) to enumerate issue/PR bodies mentioning the shim.

## Explanation

The “missing observation” is not something the codebase can produce. It is an **external GitHub search** that must be run with a repository qualifier, e.g.:

```bash
gh search issues --repo <owner>/<repo> shim
gh search prs    --repo <owner>/<repo> shim
```

or equivalently via the GitHub web UI/API with `repo:<owner>/<repo> shim`.

### What the observations do show

- `reasons_lib/` is explicitly a backwards-compatibility package. The root shim is:
  - `reasons_lib/__init__.py:1` — `"""Backwards-compatibility shim — use ``import reasons`` instead."""`
  - `reasons_lib/__init__.py` is only 3 lines total and contains `from reasons import *  # noqa: F401,F403`.
- The same shim pattern repeats across 33 files, e.g.:
  - `reasons_lib/api.py:1` — `"""Backwards-compatibility shim — use ``from reasons.api`` instead."""`
  - `reasons_lib/ask.py:1` — `"""Backwards-compatibility shim — use ``from reasons.ask`` instead."""`
  - `reasons_lib/cli.py:1` — `"""Backwards-compatibility shim — use ``from reasons.cli`` instead."""`
  - …and 29 more. The `find_shim_references` search returned `total_count: 33`.
- The codebase itself has **no GitHub issue/PR search logic**:
  - `find_repo_qualifier_logic` searched for `repo[_ ]?qualifier|owner/|repo:` and returned `total_count: 0`.
  - `find_issue_pr_body_logic` searched for `issue|pull|body|github` and returned `total_count: 0`.
- The CLI entrypoint shown in `reasons/cli.py` (first 240 of 4468 lines) contains commands like `cmd_init`, `cmd_add`, `cmd_add_justification`, `cmd_retract`, `cmd_mark_duplicate`, etc. None of these enumerate GitHub issues or PRs.
- `reasons/network.py` implements a Doyle-style TMS network (`Network.add_node`, `Network.retract`, `Network.assert_node`). It has no GitHub integration.
- `reasons/import_agent.py` imports agent beliefs from markdown/JSON into namespaced nodes. It also has no GitHub issue/PR search.

### What is missing

The missing observation is the actual result set from a repo-qualified GitHub search: issue/PR numbers, titles, bodies, and comments that mention the shim. The provided observations only prove that:

1. The shim exists and is intentionally named “Backwards-compatibility shim” in 33 `reasons_lib/*.py` files.
2. No code in the observed repository implements repository-qualified issue/PR body enumeration.

To understand the shim’s history or usage, you must run the external search against the target repository. The observations alone are insufficient to enumerate issue/PR bodies because that data is not in the codebase.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The root compatibility shim; shows the `from reasons import *` re-export pattern that the other 32 shim modules mirror.
- [file] `reasons/cli.py` — Full CLI command surface; the first 240 lines show no issue/PR search, but the file has 4468 lines and may contain unrelated command definitions worth scanning.
- [general] `github-issue-pr-search` — How to run `gh search issues --repo <owner>/<repo> shim` or the GitHub API to retrieve the actual issue/PR bodies.
- [function] `reasons/network.py:Network.add_node` — Core TMS node creation; helps distinguish the real implementation from the `reasons_lib` compatibility layer.
- [repo] `<owner>/<repo>` — The actual repository whose issue/PR history may mention the shim; you need its owner/repo qualifier to run the missing observation.

## Beliefs

- `reasons-lib-is-a-compatibility-shim` — `reasons_lib/__init__.py` re-exports the `reasons` package via `from reasons import *` for backwards compatibility.
- `reasons-lib-contains-33-shim-modules` — The search found 33 files under `reasons_lib/` whose first line is a backwards-compatibility shim docstring.
- `codebase-lacks-github-issue-search` — Searches for repo qualifier logic and issue/PR body logic returned zero matches in the observed codebase.
- `cli-entrypoint-does-not-enumerate-issues` — The first 240 lines of `reasons/cli.py` define init/add/retract/mark commands, not GitHub issue/PR enumeration.
- `issue-pr-enumeration-requires-external-search` — Enumerating issue/PR bodies that mention the shim requires an external repo-qualified GitHub search because the codebase has no such capability.
