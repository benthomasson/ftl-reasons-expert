---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Fetch and diff issues 171–210 against their branch names to measure how much intent branch slugs drop

## What the request implies

The task asks for four capabilities:

1. Fetch GitHub issues numbered **171–210**.
2. Discover the **branch name** associated with each issue.
3. Convert each branch name into an **“intent branch slug.”**
4. Diff the original branch name against its slug and report how much information the slug drops.

That is a GitHub issue/PR analytics workflow. The observed codebase is not that.

## What the observations actually show

### 1. This repository is a belief-retraction engine, not a GitHub integration

`pyproject.toml` identifies the project as:

```toml
name = "ftl-reasons"
version = "0.59.0"
description = "Reasons — automatic belief retraction and dependency-directed backtracking"
```

It declares no runtime dependencies:

```toml
dependencies = []
```

There is no `requests`, `httpx`, `PyGithub`, `gh` wrapper, or GitHub API client declared.

The CLI in `reasons/cli.py` contains commands such as `cmd_init`, `cmd_add`, `cmd_add_justification`, `cmd_remove_justification`, `cmd_retract`, `cmd_mark_duplicate`, `cmd_mark_superseded`, and `cmd_defeat_justification`. These manipulate a reasons database, not GitHub issues or branches.

### 2. There is no GitHub issue-fetching code

The search for `api.github.com` returned:

```json
{
  "pattern": "api.github.com",
  "matches": [],
  "total_count": 0
}
```

So the codebase does not contain an obvious GitHub REST API call.

### 3. There is no “intent” concept

The search for `intent` returned:

```json
{
  "pattern": "intent",
  "matches": [],
  "total_count": 0
}
```

The phrase **“intent branch slug”** does not appear anywhere in the observed code. There is no tokenizer, parser, or metric that extracts “intent” from branch names.

### 4. The existing slug logic is unrelated to branches

The only slug-related code serves two unrelated purposes:

- **Nogood IDs** in `reasons/network.py:394-395` and `reasons/pg.py:2052-2053`:

  ```python
  slug = "-".join(sorted(node_ids))
  nogood_id = f"nogood-{slug}"
  ```

  This joins sorted node IDs to create an identifier for a nogood. It is not branch-name processing.

- **Wiki page filenames** in `reasons/build_wiki.py:551-560`:

  ```python
  used_slugs: dict[str, str] = {}
  ...
  slug = _page_name(label)
  if slug in _RESERVED_SLUGS:
      slug = f"{slug}-topic"
  while slug in used_slugs:
      slug = f"{slug}-2"
  used_slugs[slug] = label
  label_to_file[label] = slug + ".md"
  ```

  This generates filenames for wiki pages and resolves collisions by appending suffixes. It is not measuring branch-name information loss.

The related tests are `tests/test_build_wiki.py:298` (`test_index_slug_collision`) and `tests/test_build_wiki.py:311` (`test_duplicate_slug_collision`), again wiki-specific.

### 5. The only “branch” references are Git sample hooks

The returned `branch` matches are entirely under `.git/hooks/*.sample`, for example:

- `.git/hooks/pre-push.sample:36`
- `.git/hooks/pre-rebase.sample:12-19`
- `.git/hooks/push-to-checkout.sample:7`
- `.git/hooks/update.sample:19-22`

These are Git’s example hooks, not application logic. Even though the search reports `total_count: 166`, the returned application-code matches contain no branch parsing or GitHub branch handling.

### 6. The available directories do not suggest a hidden integration

- `.claude/skills` contains only `.claude/skills/reasons/SKILL.md`.
- `.github/workflows` contains only `.github/workflows/tests.yml`.

There is no observed workflow for fetching issues, syncing branches, or producing analytics.

## Conclusion: the observations are insufficient

You cannot implement or explain this task from the observed code alone. The codebase currently has:

- no GitHub issue fetcher,
- no branch-name extractor,
- no “intent” representation,
- no slug-diffing metric,
- no report generator for issues 171–210.

To build this, you would need to add or create:

1. **A GitHub API client** — either add a dependency to `pyproject.toml` or use `urllib.request`.
2. **Issue selection** — fetch issues in the range `171..210`, likely via `/repos/{owner}/{repo}/issues`.
3. **Branch discovery** — GitHub issues do not inherently have a branch name. You need a mapping strategy, such as linked PRs, timeline cross-references, or an issue-body convention.
4. **Slug definition** — define what an “intent branch slug” is: lowercasing, delimiter normalization, token stripping, length limits, etc.
5. **Diff metric** — compare original branch tokens to slug tokens and compute a drop rate, for example token recall, Jaccard distance, or percent of characters/tokens removed.
6. **Output format** — per-issue and aggregate results, likely JSON or Markdown.

Without those pieces, “fetch and diff issues 171–210 against their branch names” is not an existing operation in this repository.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Contains the only real slug-normalization and collision-resolution logic, at lines 551–560; useful as a reference for how the project currently defines “slug.”
- [file] `pyproject.toml` — Confirms the project has an empty runtime dependency list, so any GitHub/HTTP integration would require adding a dependency or using the standard library.
- [general] `github-issue-to-branch-mapping` — The missing design decision: issues do not carry branch names directly, so linked PRs or timeline events must be used.
- [general] `intent-slug-metric` — The missing measurement definition: what counts as “intent,” what tokens are dropped, and whether the metric is token-based, character-based, or semantic.
- [repo] `ftl-reasons` — Search outside the observed paths for any hidden scripts or developer tooling that might already fetch GitHub metadata.

## Beliefs

- `no-github-api-client` — The observed codebase contains zero matches for `api.github.com` and declares no HTTP client dependency in `pyproject.toml`.
- `slug-logic-is-unrelated-to-branches` — The only slug-generation code creates nogood IDs in `reasons/network.py:394-395` and `reasons/pg.py:2052-2053`, or wiki filenames in `reasons/build_wiki.py:551-560`.
- `intent-concept-absent` — The pattern `intent` has zero matches across the observed codebase.
- `cli-implements-belief-operations-not-issue-fetching` — `reasons/cli.py` exposes commands such as `cmd_init`, `cmd_add`, `cmd_retract`, and `cmd_defeat_justification`, but no issue-fetch or branch-diff command.
- `branch-search-results-contain-only-git-sample-hooks` — All returned `branch` matches are under `.git/hooks/*.sample`, with no application-code branch parsing shown.
