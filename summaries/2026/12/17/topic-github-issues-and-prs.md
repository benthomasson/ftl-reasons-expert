---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Search actual issue tracker and PR comments for migration reports, `ModuleNotFoundError`, `ImportError`, or `rms` confusion.

## Answer

The observations do **not** contain actual issue tracker or PR comment data. They are local file searches. `.github/` contains only `.github/workflows/tests.yml`; the only issue/PR-related doc hits are policy text in `CONTRIBUTING.md:30-33` and `CODE_OF_CONDUCT.md:47`. So we cannot confirm from these observations whether users actually reported migration problems, `ModuleNotFoundError`, `ImportError`, or `rms` confusion. To answer that, you need the real GitHub issues/PR comments.

What the local code and docs do show:

### 1. `ImportError` / `ModuleNotFoundError`

The search found 25 `ImportError` mentions and **no explicit `ModuleNotFoundError` literal**. Since `ModuleNotFoundError` is a subclass of `ImportError`, catches such as `except ImportError` will still catch missing-module failures, but the code does not name `ModuleNotFoundError`.

The relevant `ImportError` sites are optional-dependency guards:

- `reasons/cluster.py:17` catches import failure and `reasons/cluster.py:28` raises an install hint.
- `reasons/llm.py:23,30,37,44` guard optional LLM integrations; `reasons/llm.py:208,215,252` raise `ImportError` with dependency-specific messages.
- `reasons/mcp_client.py:17,23` and `reasons/mcp_server.py:17,18` guard MCP dependencies.
- `reasons/pg.py:18,92` guard PostgreSQL support.
- `reasons/cli.py:1891` catches `ImportError` at the CLI layer.

Tests pin down expected install-hint strings that are good issue-tracker search terms:

- `tests/test_cluster.py:28` expects `ftl-reasons[cluster]`.
- `tests/test_llm.py:238` expects `langchain-anthropic`.
- `tests/test_llm.py:243` expects `langchain-google-vertexai`.

So if users reported install failures, search for those strings in issues/PR comments.

### 2. “Migration” in the code is mostly data migration, not package migration

The migration hits are dominated by a database/data migration:

- `reasons/api.py:1621` defines `migrate_retract_to_defeaters`.
- `reasons/api.py:1632-1721` implements converting string `retract_reason` data into graph-native defeaters.
- `reasons/cli.py:285` defines `cmd_migrate_defeaters`.
- `reasons/cli.py:3492-3494` registers the `migrate-defeaters` command.
- `reasons/cli.py:4380` maps the command name to the handler.
- `tests/test_migrate_defeaters.py:1` covers that command.

That migration is **not** the same as the `rms` → `reasons` package rename. Confusing those two would lead to wrong conclusions when reading issue reports.

There is also a registry migration mention in `.claude/skills/reasons/SKILL.md:127`: migrating research registries from `beliefs` to `reasons`. That is again different from the package rename.

### 3. `rms` confusion is documented, but the search is noisy

The `rms` search returned 273 matches, but most are substring false positives such as “terms”, “forms”, and “performs”. The meaningful rename references are:

- `CHANGELOG.md:109`: “Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study”.
- `CLAUDE.md:98`: “Tool name `reasons` chosen over `rms` based on 5pp accuracy improvement in ablation study”.

The observed compatibility shim is `reasons_lib`, not `rms`:

- `reasons_lib/__init__.py:1-2` says it is a backwards-compatibility shim and re-exports from `reasons`.
- `reasons_lib/api.py:1-2` re-exports from `reasons.api`.
- `CLAUDE.md:24,35` describes `reasons` as importable and `reasons_lib` as the backwards-compat alias.

No `rms` package shim appears in the observed matches. So an old `import rms` would plausibly fail with `ModuleNotFoundError: No module named 'rms'`, while `import reasons_lib` should still work. That is an inference from the code, not confirmation from issue comments.

### What is missing

To actually search the issue tracker and PR comments, we need:

- the GitHub repository owner/name,
- access to issue bodies and comments,
- PR conversation comments and review comments,
- ideally a `gh` CLI or GitHub API query.

Useful search targets would be:

- `ModuleNotFoundError`
- `ImportError`
- `rms`
- `reasons_lib`
- `ftl-reasons[cluster]`
- `langchain-anthropic`
- `langchain-google-vertexai`
- `migrate-defeaters`
- `renamed from rms`
- `0.3.0`

Example commands, once the repo is known:

```bash
gh search issues --repo OWNER/REPO 'ModuleNotFoundError OR ImportError'
gh search issues --repo OWNER/REPO 'rms OR reasons_lib OR "ftl-reasons"'
gh search prs    --repo OWNER/REPO 'migration OR migrate OR renamed'
```

For actual PR comments and review threads, use the GitHub API endpoints for issue comments, pull request review comments, and reviews.

## Topics to Explore

- [repo] `OWNER/REPO` — Run the real GitHub issue/PR search for `ModuleNotFoundError`, `ImportError`, `rms`, `reasons_lib`, and migration terms.
- [file] `CHANGELOG.md` — Contains the documented `rms` → `reasons` rename at line 109 and many issue/PR references elsewhere.
- [function] `reasons/api.py:migrate_retract_to_defeaters` — Implements the data migration from string retraction reasons to graph defeaters, separate from package rename migration.
- [file] `reasons_lib/__init__.py` — Shows the backwards-compatibility shim is `reasons_lib`, not `rms`.
- [general] `github-comment-api` — Needed to fetch actual issue comments, PR conversation comments, and review comments rather than only local file text.

## Beliefs

- `changelog-documents-rms-to-reasons-rename` — `CHANGELOG.md:109` records the rename from `rms` to `reasons` in version 0.3.0.
- `reasons-lib-shim-reexports-reasons` — `reasons_lib/__init__.py:2` and `reasons_lib/api.py:2` re-export APIs from the `reasons` package.
- `optional-dependency-guards-raise-importerror` — `reasons/cluster.py:28` and `reasons/llm.py:208,215,252` raise `ImportError` with dependency-specific install hints.
- `migrate-defeaters-migrates-retraction-reasons` — `migrate_retract_to_defeaters` converts string-based `retract_reason` data into graph-native defeaters; the CLI handler is at `reasons/cli.py:285`.
- `no-explicit-modulenotfounderror-literal` — The observed search found only `ImportError` matches and no literal `ModuleNotFoundError` in the searched files.
