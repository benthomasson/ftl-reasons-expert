---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: All 146 `ftl-reasons` string matches live under `.git/`; a pattern you should expect whenever a search hits only VCS metadata and no manifest or lockfile.

## What the supplied observations actually show

The quoted statement — “All 146 `ftl-reasons` string matches live under `.git/`” — is **not supported by the provided observations**. In fact, the observations are internally inconsistent:

- `locate_ftl_reasons_matches` reports `total_count: 0` with `matches: []`.
- `locate_ftl_reasons_in_git_metadata` also reports `total_count: 0`.
- `search_ftl_broad` for `"ftl"` reports `total_count: 0`.
- Yet the working tree clearly contains `ftl-reasons`:
  - `pyproject.toml:6` declares `name = "ftl-reasons"` under `[project]`.
  - `README.md:20`, `README.md:26`, and `README.md:32` contain `ftl-reasons` in install commands.
  - `.git/config:7` contains the origin URL `git@github.com:benthomasson/ftl-reasons.git`.

So the correct interpretation is: either the 146-match result came from a different search/snapshot than the one shown, or the search tool failed to include normal working-tree files. This repository **does have a manifest** (`pyproject.toml`), and that manifest contains `ftl-reasons`. The “no lockfile” part is plausible from `confirm_root_files` — the root listing has `pyproject.toml` but no `uv.lock`, `poetry.lock`, `package-lock.json`, etc. — but “no manifest” is false.

## What the “only `.git/` hits” pattern means

If a search genuinely returns matches only under `.git/`, you are looking at VCS metadata rather than live source files. That can happen for a few reasons:

1. **Remote URL metadata**: `.git/config:7` stores `git@github.com:benthomasson/ftl-reasons.git`. A cloned repo whose remote name contains `ftl-reasons` will always have at least that plain-text match in `.git/config`, even if the current working tree no longer uses that name.
2. **History metadata**: `.git/logs/HEAD` and object store entries can contain strings from previous commits, branch names, or reflog messages. The `list_git_metadata` observation shows `.git/logs/` and many `.git/objects/*` directories, but it does not provide a match list, so it cannot confirm 146 object hits.
3. **Search-scope bug or ignore behavior**: recursive search tools often skip hidden directories by default. If a search includes `.git` but excludes or fails to read normal files, it can look like all hits are under `.git`. Here that explanation is especially likely because `pyproject.toml` and `README.md` plainly contain `ftl-reasons`.
4. **Git objects are not reliable plain-text targets**: loose objects under `.git/objects/` are zlib-compressed and hash-addressed. A plain recursive `grep` usually will not find human-readable strings inside them; use `git log -S`, `git grep`, or `git cat-file` instead.

## Practical takeaway

Treat the “146 matches under `.git/` only” statement as a **search-scope artifact**, not as evidence about the project’s package identity. For this repository, the canonical manifest is `pyproject.toml`, and it says:

- project name: `ftl-reasons`
- version: `0.59.0`
- CLI scripts: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`

The `.git/config` hit is expected because the remote URL contains the repo name, but it does **not** replace the manifest. If you see only `.git` hits and no manifest hit in this repo, the search tool is wrong or scoped incorrectly.

## Topics to Explore

- [file] `pyproject.toml` — Canonical project manifest; line 6 declares `name = "ftl-reasons"` and line 7 declares version `0.59.0`.
- [file] `.git/config` — Plain-text VCS metadata; line 7 stores the origin remote URL containing `ftl-reasons`.
- [file] `README.md` — Working-tree install examples contain `ftl-reasons` at lines 20, 26, and 32, contradicting “only `.git/` hits.”
- [general] `search-scope-and-ignore-rules` — Why recursive searches can miss normal files or treat `.git` specially.
- [general] `git-object-storage` — Why `.git/objects` are compressed/hash-addressed and should be explored with Git commands rather than plain text search.

## Beliefs

- `ftl-reasons-is-project-name` — `pyproject.toml` line 6 declares the project name as `ftl-reasons` and line 7 declares version `0.59.0`.
- `ftl-reasons-appears-in-working-tree` — `README.md` lines 20, 26, and 32 contain `ftl-reasons`, so the string is not confined to `.git/`.
- `git-config-stores-remote-url-with-ftl-reasons` — `.git/config` line 7 records the origin URL `git@github.com:benthomasson/ftl-reasons.git`.
- `provided-search-results-do-not-support-146-matches` — The recorded searches for `ftl-reasons` and `ftl` all report zero matches, which is inconsistent with the claimed 146 `.git/` matches.
- `root-lacks-lockfile-but-has-manifest` — The root listing contains `pyproject.toml` but no lockfile, so “no lockfile” is plausible while “no manifest” is false.
