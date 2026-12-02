---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Verify whether the tracker search covers open/closed issues, PRs, titles, bodies, and comments.

# Verification: Does the "tracker search" cover open/closed issues, PRs, titles, bodies, and comments?

## Short answer

**No — and there is no tracker search at all in the observed code.** Every occurrence of the word `tracker` in the codebase refers to the *LLM cost tracker*, not to a GitHub/issue tracker. None of the search implementations that do exist query issues, PRs, titles, bodies, or comments.

## Evidence

### 1. "tracker" is a false lead — it's `_cost_tracker`

All 54 matches from `locate_tracker_references` are in `reasons/llm.py` and `reasons/cli.py`, and all refer to an LLM cost-accounting dict:

- `reasons/llm.py:59` — `_cost_tracker = {`
- `reasons/llm.py:69` — `def reset_cost_tracker():`
- `reasons/llm.py:106-116` — increments `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `by_model`
- `reasons/llm.py:324-326` — accumulates `elapsed_seconds`
- `reasons/cli.py:1683, 2291, 2327, 2360, 2471` — all call `reset_cost_tracker()` before invoking LLM subcommands

There is no `search_issues`, `search_prs`, `search_tracker`, or similar in the observed matches. Note the search implementations found by `locate_search_implementations` do **not** include any `search_tracker*` symbol.

### 2. The actual search implementations don't touch issues/PRs

| Function | File:line | What it searches |
|---|---|---|
| `search_source_chunks` | `reasons/ask.py:219` | FTS5 over a `chunks` table (filename/section/text — documentation/code chunks) |
| `_search_source_chunks` | `reasons/ask.py:251` | delegated helper for the above |
| `search` (MCP) | `reasons/mcp_server.py:58` | delegates to `api.search` → belief network |
| `search` (PG) | `reasons/pg.py:736` | belief network with `visible_to` filtering |
| `search` | `reasons/api.py:3087` | belief network; delegates to the four backends below |
| `_fts_search` | `reasons/api.py:3271` | belief network FTS |
| `_substring_search` | `reasons/api.py:3305` | belief network |
| `_or_search` | `reasons/api.py:3315` | belief network |
| `_regex_search` | `reasons/api.py:3331` | belief network |
| `cmd_search` | `reasons/cli.py:1326` | CLI wrapper over `api.search` |
| `cmd_search_sources` | `reasons/cli.py:1351` | CLI wrapper over `search_source_chunks` |

None of these accepts filters for `state=open|closed`, `type=issue|pr`, or targets fields like title/body/comment.

### 3. `search_source_chunks` schema confirms it is not issue data

The test file `tests/test_search_sources.py` shows the schema built is:

```sql
CREATE TABLE chunks (id, text, cluster, filename, section)
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)
```

Rows are documentation chunks like `"Retraction cascades propagate through the dependency graph"`, `"architecture.md"`, `"usage.md"`. There are no `issue`, `pr`, `title`, `body`, `comment`, or `state` columns.

### 4. "issues" and "comments" hits are unrelated

`find_issue_pr_comment_terms` only turns up:

- `reasons/report_gated.py:1, 12, 15` — "problems/open-issues report from gated beliefs" (report over *belief network* problems, not GitHub issues)
- `reasons/api.py:4108` and `reasons/cli.py:3827` — the same report-gated feature exposed via API/CLI
- `reasons/storage.py:353` — a comment about ordering issues
- `tests/test_propose_update.py:231` — "issues with these beliefs"
- `tests/test_review.py:514` — flags for belief issues

No `pull_request`, `github.com/issues`, or tracker-API string appears anywhere.

### 5. The network module has zero GitHub/tracker/search hits

`inspect_network_github_search_code` (pattern `github|tracker|search` in the network module) returned **0 matches**, further indicating there is no external tracker integration in that layer.

## What's missing / insufficient

To be fully certain, the following were not provided and would close the remaining gap:

- The bodies of `reasons/api.py:3087` (`search`) and `reasons/mcp_server.py:58` (`search`) — only line markers were returned. But downstream tests (`tests/test_mcp_server.py:129 test_search_beliefs_unchanged`, `tests/test_pg.py:285 test_search_by_text`) confirm both operate on beliefs.
- Full text of `reasons/llm.py:59–116` — not needed, since names (`_cost_tracker`, `reset_cost_tracker`) are unambiguous.
- A repo-wide grep for `github`, `gh `, `octokit`, `pygithub`, `api.github.com` — not present in observations. If this returns nothing elsewhere, there is conclusively no GitHub integration.

Given the observations, the only defensible conclusion is: **the codebase has no tracker search, so it necessarily does not cover open/closed issues, PRs, titles, bodies, or comments.** The "tracker" a colleague may be thinking of is `_cost_tracker`, which tracks LLM spend, not issues.

## Topics to Explore

- [file] `reasons/llm.py` — Source of all `_cost_tracker` references; confirms the ambiguity between "tracker" and issue tracking
- [function] `reasons/api.py:search` — The belief-network search entry point; verify it accepts no issue/PR/state filters
- [function] `reasons/ask.py:search_source_chunks` — Only non-belief search; operates on documentation chunks, not tracker data
- [general] `github-integration-presence` — Repo-wide grep for `github`, `api.github.com`, `pygithub`, or tracker SDKs to definitively rule out an external tracker client
- [file] `tests/test_search_sources.py` — Confirms the `chunks` schema (filename/section/text) used by the only content search

## Beliefs

- `tracker-references-are-cost-tracking` — Every "tracker" match in `reasons/llm.py` and `reasons/cli.py` is part of the LLM `_cost_tracker`, unrelated to an issue/PR tracker.
- `no-issue-pr-search-found-in-module` — Pattern `github|tracker|search` returned 0 matches in the network module, indicating no GitHub issue/PR search there.
- `search-implementations-operate-on-beliefs-or-chunks` — `api.search`, `mcp_server.search`, `pg.search`, and `search_source_chunks` all target belief networks or documentation chunks, not issues/PRs.
- `search-source-chunks-has-filename-section-text-schema` — The `chunks` table searched by `search_source_chunks` exposes `filename`, `section`, `text` only — no issue title/body/comment/state fields.
- `report-gated-issues-are-belief-issues` — "issues" in `report_gated.py:1` and `cli.py:3827` refers to belief-network problems, not GitHub issues.
