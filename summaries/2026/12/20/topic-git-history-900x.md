---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Search commit messages, PRs, issues, and external benchmark files because current-tree file search found no `"900x"`.

# Why the `"900x"` Search Moves Beyond the Working Tree

## The one place "900x" exists

Strictly speaking, current-tree search found *one* literal match for `"900x"` — but it's the claim itself, not evidence for it. In evidentiary terms, the tree search came up empty:

```
reasons/mcp_server.py:258 — output_format: "default" or "names-only" for bare IDs (900x compression)
```

This is a docstring on an MCP server tool parameter: when `output_format` is `"names-only"`, the tool returns bare node IDs instead of full output, and the parenthetical asserts this achieves "900x compression" — presumably a token-compression ratio for the LLM consuming the tool response. There is no derivation, no test, no benchmark citation, nothing. It's an unsubstantiated premise sitting in a belief-tracking system — mildly ironic given that the whole point of this project (per `CLAUDE.md`) is recording *why* beliefs hold, and that `reasons/contradictions.py:41` explicitly demands rigor about "X is fast"-style claims.

## What the broader searches ruled out

Every widening of the search eliminated another possible in-tree source:

1. **Broadening to `"900"` produced pure noise.** Four of the five matches are commit-SHA substrings in git metadata: `b3900cb134d9…` (`.git/packed-refs:30`, branch `feature/wire-propose-update-to-proposals`) and `29003aec…` (`.git/packed-refs:106`, branch `semantic-contradictions`), mirrored in `.git/FETCH_HEAD:31,109`. These are hexadecimal coincidences, not content.

2. **There are no benchmark files.** The `"benchmark"` search returned **zero matches** across the entire tree. Whatever measurement produced "900x" does not live in this repo.

3. **No supporting performance claims exist.** The `speedup|faster|performance` search's six matches are all unrelated: `reasons/contradictions.py:41` is prompt text, `reasons/cli.py:3876` is a `--help` string about git-SHA staleness detection, and `tests/test_cluster.py:60` plus `tests/test_api.py:1162–1186` merely contain a test-fixture node named `database-query-performance`.

4. **The docs don't cover it.** `CHANGELOG.md` (140 lines, through v0.18.0) never mentions the MCP server, `output_format`, `names-only`, or any compression ratio. More telling: `CLAUDE.md`'s project-structure listing doesn't include `reasons/mcp_server.py` *at all* — the module carrying the claim is undocumented in the repo's own instructions, suggesting it's recent or in-flight work that bypassed the documented feature set.

## Why git history, PRs, issues, and external benchmarks are the next surface

- **Rich branch namespace.** `.git/packed-refs` lists dozens of issue-named remote branches (`issue-186-search-sources`, `issue-49-claude-submodels`, etc.). This project's habit of branching per issue means commit messages and PR/issue threads are where design rationale — and measured numbers — are likely recorded.
- **Pickaxe search will find the introducing commit.** Since `mcp_server.py` is absent from both `CLAUDE.md` and `CHANGELOG.md`, `git log --follow reasons/mcp_server.py` and `git log -S"900x" --all` should identify when the claim entered the codebase and in what message.
- **The benchmark is external by necessity.** With zero in-tree "benchmark" matches, the figure's origin must be a separate eval harness, an issue comment, or a PR description on the remote (`github.com:benthomasson/ftl-reasons`, confirmed by `.git/FETCH_HEAD`).

## What the observations cannot answer

- We've seen only line 258 of `reasons/mcp_server.py` — not the enclosing tool function, not how `output_format` is implemented, and not whether the docstring cites a source.
- `.claude/skills/reasons/SKILL.md` exists (per the directory listing) but its content was never read; it may quote the same figure with provenance.
- Critically, the compression metric is undefined: "900x" of *what* — tokens, characters, bytes? On what fixture? Without a numerator and denominator, the figure isn't reproducible from the tree even in principle. My working hypothesis (unverifiable from these observations) is default-output tokens ÷ names-only tokens measured against `reasons/compact.py`'s token-accounting conventions — but that's speculation until the history search runs.

---

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read the tool definition around line 258 to see how `output_format` is implemented and whether "900x" is computed anywhere or is pure docstring prose.
- [file] `.claude/skills/reasons/SKILL.md` — Exists but unread; skill docs often repeat benchmark-derived guidance and may name the source of the 900x figure.
- [file] `reasons/compact.py` — Implements token-budgeted summarization; defines the repo's token-accounting conventions that any compression ratio would be measured against.
- [general] `git-history-search` — Run `git log -S"900x" --all` (pickaxe) and `git log --follow reasons/mcp_server.py` across the issue-named remote branches in `.git/packed-refs` to find the introducing commit.
- [repo] `github.com:benthomasson/ftl-reasons` — The remote confirmed by `.git/FETCH_HEAD`; search its issues and PRs for "900x", "names-only", and "compression" to locate the benchmark discussion.

## Beliefs

- `mcp-server-docstring-claims-900x-compression` — `reasons/mcp_server.py:258` is the only occurrence of "900x" in the working tree, asserting that `output_format: "names-only"` (bare IDs) achieves 900x compression.
- `repo-contains-no-benchmark-artifacts` — A whole-tree search for "benchmark" returned zero matches, so no in-tree benchmark substantiates the 900x figure.
- `git-900-matches-are-sha-substrings` — The four non-source "900" matches are commit-hash substrings in `.git/packed-refs:30,106` and `.git/FETCH_HEAD:31,109`, not repository content.
- `mcp-server-absent-from-claude-md-and-changelog` — `reasons/mcp_server.py` appears in neither `CLAUDE.md`'s project structure nor `CHANGELOG.md` (through v0.18.0), so the module and its compression claim are undocumented in project docs.
- `compression-metric-undefined-in-tree` — Nothing in the working tree defines how the 900x ratio is measured (tokens, bytes, or characters) or on what fixture, making the figure unreproducible without external history.
