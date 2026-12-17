---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The gap between `pyproject.toml` (no `[project.urls]`) and `.git/config` (real repo URL) explains why external services may not know where the source lives.

## Why external services may not know where the source lives

There are two different notions of "where this code lives" in the repo, and the gap between them is exactly the problem:

**The real answer is in `.git/config`, line 6:**
```ini
[remote "origin"]
    url = git@github.com:benthomasson/ftl-reasons.git
```

**The answer public consumers see is in `pyproject.toml`, and it's missing.** The `[project]` table (lines 4–11 of `pyproject.toml`) declares `name`, `version`, `description`, `readme`, `license`, `requires-python`, and `dependencies` — but there is **no `[project.urls]` table** anywhere in the file, and no `project_urls` equivalent. So when the package is built, the generated `METADATA` / `PKG-INFO` has no `Home-page`, `Repository`, `Source`, or `Bug Tracker` entries.

That metadata is the only thing PyPI, deps.dev, libraries.io, Snyk, the GitHub dependency graph, and similar services see. None of them can read `.git/config` — it's a local git artifact, never shipped in a wheel/sdist, and never surfaced by an index. The moment the package is uploaded, the repository identity is lost.

### The codebase doesn't bridge the gap either

The observations confirm there's no fallback path that recovers the URL from git:

- **`reasons/metadata.py` (56 lines)** — the single source of truth for export metadata — builds a `meta` dict in `build_meta` (lines 36–56) containing only `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`. The `generator` string comes from `_get_generator` (lines 12–19), which reads the *installed package version* via `importlib.metadata.version("ftl-reasons")` — not the source URL. So exported belief-network JSON and markdown produced by the CLI also carry no repository reference.
- **Search for `remote.origin|git config|git remote|origin.url` returned 0 matches.** Nothing in `reasons/` shells out to git to discover the remote. The only place the URL exists in this tree is `.git/config` line 6, and it's read by git itself, not by the package.
- **Search for `project\.urls|project_urls|Homepage|Repository|Source|urls` returned 179 matches**, but every hit is about *node-level* source fields — `reasons/export_markdown.py:66–72` (`- Source:` / `- Source URL:` lines), `reasons/import_beliefs.py:100–105` (round-tripping those lines), `reasons/report_belief.py:48` (`**Source:** ...`), `reasons/mcp_server.py:397–398` (`source` / `source_url` tool arguments). None of them are *package* metadata URLs. The codebase has a rich vocabulary for "where did this belief come from" and zero for "where did this package come from."
- **Search for `publish|twine|pypi|release|upload|project_urls|repository` returned 0 matches.** There is no release/publish workflow that could inject the URL into build metadata at release time. So even if a publishing step wanted to fill in the URL from `.git/config`, no such step exists.

### What this means in practice

When PyPI shows a package with no "Project links" sidebar and no `Home-page`, downstream tools assuming "PyPI package `X` ↔ GitHub repo `Y`" treat `ftl-reasons` as an opaque artifact. Users can't click through to the source from the package page; dependency scanners can't map CVEs back to `benthomasson/ftl-reasons`; the provenance story (`reasons.metadata`'s `generator: "ftl-reasons/0.59.0"` embedded in every exported JSON) stops at the version string and can't be traced to the repo that produced it.

The fix is a one-table addition to `pyproject.toml` (e.g. `[project.urls] Repository = "https://github.com/benthomasson/ftl-reasons"`), optionally plus a release workflow that keeps it in sync with `.git/config`. Nothing in the current code makes that connection.

## Topics to Explore

- [file] `pyproject.toml` — The `[project]` table at lines 4–11 is the entire public metadata surface; adding `[project.urls]` here is the minimal fix.
- [file] `reasons/metadata.py` — `build_meta` (lines 36–56) and `_get_generator` (lines 12–19) define every field exported with node data; adding a `repository` field here is the fix for exported artifacts.
- [function] `reasons/metadata.py:build_meta` — Shows the exact set of fields an external consumer sees when they load an exported belief network.
- [general] `pypi-metadata-surfacing` — How PyPI, deps.dev, and Snyk derive a "source repo" link from package METADATA, and what happens when `[project.urls]` is absent.
- [general] `release-workflow` — Whether to derive `.git/config`'s URL automatically at build time (e.g. via `setuptools_scm`) instead of hand-maintaining `[project.urls]`.

## Beliefs

- `pyproject-toml-lacks-project-urls` — `pyproject.toml` contains no `[project.urls]` table, so built wheel/sdist metadata has no `Home-page` or `Repository` entry.
- `git-config-holds-real-repo-url` — The only place the canonical repo URL (`git@github.com:benthomasson/ftl-reasons.git`) appears in the tree is `.git/config` line 6 under `[remote "origin"]`.
- `no-code-reads-git-remote` — A search for `remote.origin|git config|git remote|origin.url` across `reasons/` returns zero matches; nothing in the package discovers its repo URL from git.
- `build-meta-produces-no-repository-field` — `reasons/metadata.py:build_meta` returns a dict with `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator` and no repository/source URL field.
- `no-publish-workflow-exists` — A search for `publish|twine|pypi|release|upload` returns zero matches, so there is no release step that could inject the git URL into build metadata.
