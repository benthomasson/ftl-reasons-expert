---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Where to look for external consumers that GitHub code search cannot reach.

# Where to Look for External Consumers GitHub Code Search Cannot Reach

GitHub code search only indexes source inside repositories it can reach. For a tool like `ftl-reasons`, the actual integration surface is mostly *outside* this repo — installed packages, user-home configs, runtime databases, and LLM plumbing. Below is where to look, ordered by how explicitly the repo advertises the surface.

## 1. Installed-package consumers (PyPI / editable installs)

- `pyproject.toml` declares `name = "ftl-reasons"` with an importable package. Once installed, any project doing `import reasons` or `import reasons_lib` is a consumer that won't appear in this repo's GitHub search.
- The `reasons_lib/` directory is described in `CLAUDE.md` (Project Structure section) as a *"backwards-compat shim — re-exports from reasons/"*, and `pyproject.toml` `[tool.setuptools]` ships both `reasons` and `reasons_lib` packages. A shim only exists because some external consumer imported the old name — that's the strongest in-repo hint that unseen consumers exist.
- `CHANGELOG.md` line 136 states the Python API layer (`reasons_lib.api`) returns dicts *"for CLI and tool-call consumers"*, confirming non-CLI consumers are expected.
- **Where to search instead:** PyPI download stats for `ftl-reasons`, GitHub's *dependency graph* across org repos, and `pipdeptree` dumps in sibling repos.

## 2. MCP clients (stdio servers)

- `pyproject.toml` `[project.scripts]` registers a second entry point: `reasons-mcp = "reasons.mcp_server:main"`, and the `mcp = ["mcp>=1.0"]` extra gates it.
- Notably, the provided docs search for `MCP|mcp client|mcp_server|mcp` returned **0 matches**, and README.md does not document `reasons-mcp` at all. So the MCP integration exists as code with no user-facing documentation — a clear coverage gap.
- MCP clients (Claude Desktop, Cursor, Zed, etc.) are configured in **user-home JSON/TOML files** (e.g. `claude_desktop_config.json`, `~/.config/…`), not in any repo. They spawn `reasons-mcp` over stdio.
- **Where to look:** user dotfile repos, `mcp` server registries, and any internal "tool servers" doc index.

## 3. CLI invocations from external automation

- README shows `uvx ftl-reasons <command>` as a supported invocation path, so the tool is designed to be run ad hoc without installing into a project.
- `reasons` is invoked from shell scripts, Makefiles, Nix home-manager modules, cron jobs, and CI in *other* repos. Those call sites never import Python and never appear in this repo's search.
- The README's `import-beliefs ~/git/physics-pi-meta/beliefs.md` example explicitly names an **outside repository** (`physics-pi-meta`) — that repo is a known external consumer of the file format and CLI.
- **Where to look:** org-wide search for the string `reasons ` in `*.sh`, `Makefile`, `*.nix`, `.github/workflows/` of other repos; and `~/.bash_history` / `~/.zsh_history`.

## 4. File-format consumers (`beliefs.md` / `nogoods.md` / JSON)

- README documents `import-beliefs`, `export-markdown`, `import-json`, and `export` (JSON). These are wire formats — anything that parses them is a consumer.
- The nogood file is *"auto-detected next to beliefs.md"* (README), meaning paired-file conventions are assumed by downstream repos.
- The `physics-pi-meta` example again (README usage section) shows the exact directory layout expected outside this repo.
- **Where to look:** sibling repos containing `beliefs.md` / `nogoods.md`; any repo that runs `reasons export` and commits the artifact.

## 5. SQLite database consumers

- `CLAUDE.md` "Design Decisions" says *"SQLite (not markdown) for ACID transactions during propagation cascades"* — `reasons.db` is a durable artifact users will inspect or read from other tools.
- `pyproject.toml` also exposes a `pg` extra (`psycopg[binary]>=3.1`), so there is a Postgres backend for shared databases — a database can be consumed by services that never run `reasons`.
- **Where to look:** `.gitignore` entries for `*.db`, teammates' home dirs, and any dashboard/SQL tooling pointing at a shared Postgres instance.

## 6. HTTP / embedding integrations

- README "Semantic search" section: `reasons embed` and `reasons similar` call `POST {url}/v1/embeddings` on *"any OpenAI-compatible endpoint"*. Consumers here split two ways:
  - Outbound: local llama.cpp servers or OpenAI themselves (not in this repo).
  - Inbound: anything that ingests `reasons compact`, `reasons similar --format json`, or `reasons export` output into an LLM context window. The `compact --budget N` flag exists precisely for context-injection consumers.
- `pyproject.toml` optional deps `openai`, `llm`, `api` (langchain-anthropic), `vertex`, `langfuse`, `cluster` (sentence-transformers) all point at LLM ecosystems that live outside the repo.
- `CLAUDE.md` line about `api.py` ("returns dicts, for CLI + LangGraph") names **LangGraph** explicitly as a consumer.
- **Where to look:** LangGraph/LangChain agent repos, Langfuse projects, and any prompt templates that expect `compact` output.

## 7. Claude Code skill deployments

- `.claude/skills/reasons/SKILL.md` is shipped in-repo, but skills are *copied into* `~/.claude/skills/` at install time. The skill at line 20 says *"If beliefs depend on other beliefs, use `reasons`"* — meaning other skills invoking `reasons` are consumers whose source lives in users' home dirs, not here.
- **Where to look:** user-home `~/.claude/skills/**/SKILL.md`, and any team-internal skill repo.

## 8. GitHub Actions of downstream repos

- The only workflow *here* is `.github/workflows/tests.yml`. That tells you nothing about who runs `reasons` elsewhere. External CI that runs `reasons check-stale` or `reasons check-quotes` (both non-zero-exit commands — `check-quotes` "exits 1 on a missing one") is a prime unreachable consumer class.
- **Where to look:** org-wide search for `check-stale` / `check-quotes` in `action.yml` and workflow YAML.

## What's missing from these observations

To actually enumerate consumers, the observations are insufficient. You would need:

- PyPI download statistics / `pip index` metadata for `ftl-reasons`.
- A list of org repos (the earlier search only found *this* repo's files).
- The contents of `.claude/skills/reasons/SKILL.md` beyond line 20 (it may name an opinionated consumer workflow).
- Any docs for `reasons-mcp` (0 matches currently — likely an undocumented surface).
- The `reasons.mcp_server` module and `reasons/api.py` signatures, to know exactly what dict shapes external consumers depend on.

## Topics to Explore

- [file] `pyproject.toml` — The `[project.scripts]` and `[project.optional-dependencies]` sections enumerate every external integration surface (`reasons-mcp`, `mcp`, `api`, `pg`, `openai`, `cluster`).
- [function] `reasons/mcp_server.py:main` — The undocumented MCP entry point; its tool-call signatures define the contract MCP clients rely on.
- [file] `reasons/api.py` — The dict-returning functional API that CLAUDE.md says LangGraph and "tool-call consumers" use; its response shapes are the real external contract.
- [general] `physics-pi-meta-beliefs` — README names `~/git/physics-pi-meta/beliefs.md` as a real import source; that repo is a concrete external consumer of the file format.
- [general] `downstream-ci-usage` — Whether any downstream repo runs `reasons check-stale` or `check-quotes` in CI (they exit non-zero, so they're load-bearing in pipelines outside this repo).

## Beliefs

- `ftl-reasons-exposes-reasons-mcp-entrypoint` — `pyproject.toml` registers `reasons-mcp = "reasons.mcp_server:main"`, so MCP clients can spawn this repo as a tool server without the repo ever importing them.
- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/` re-exports `reasons/`, and both packages ship in `[tool.setuptools]`, which implies external code imported the pre-rename `reasons_lib` module.
- `reasons-db-is-a-durable-consumer-surface` — CLAUDE.md's Design Decisions choose SQLite over markdown for ACID propagation, so `reasons.db` is a persisted artifact readable by non-Python tools.
- `beliefs-md-format-must-roundtrip-externally` — README's `import-beliefs`/`export-markdown` pair and the `physics-pi-meta` example make `beliefs.md` a contract with repos outside this one.
- `mcp-integration-is-undocumented` — A docs search for `MCP|mcp client|mcp_server|mcp` returned 0 matches despite the `reasons-mcp` entry point existing, so the MCP client surface is currently unreachable via the docs a downstream user would search.
