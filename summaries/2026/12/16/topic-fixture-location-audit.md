---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Where, if anywhere, binary fixtures actually live outside `tests/` (git-lfs, `assets/`, downstream consumers) — the observations cannot answer this.

## Where binary fixtures actually live outside `tests/`

**Short answer: the observations give strong negative signals for this repository, but they cannot fully answer the question — especially the "downstream consumers" part, which is entirely outside the observed scope.**

### What the observations *do* establish

**No git-lfs configuration exists at the repo root.**
The `.gitattributes` probe returned `"error": "File not found: .gitattributes"` (`gitattributes_lfs_config`). No `.gitattributes` means no root-level LFS tracking rules. This is corroborated by two zero-match searches: `search_lfs_assets_fixtures_all_files` (pattern `git-lfs|git lfs|\blfs\b|...`) returned `total_count: 0`, and `search_workflows_asset_lfs_downloads` returned `0`.

**No `assets/` or `fixtures/` directory is referenced anywhere.**
The broad search `git-lfs|git lfs|\blfs\b|assets/|fixtures?/|binary fixture|...` returned no matches. The `.gitignore` (`gitignore_binary_and_fixture_patterns`) contains no `assets`/`fixtures` patterns — it lists `*.db`, `network.json`, `beliefs.md`, `entries/`, `logs/`, `*.log` as ignored, but nothing that looks like a fixture tree.

**The one binary artifact mentioned — `reasons.db` — is a regenerated runtime file, not a committed fixture.**
- `.gitignore` ignores `*.db` (`gitignore_binary_and_fixture_patterns`).
- `reasons/export_card.py:145` documents it explicitly: `` `reasons.db` | SQLite database (gitignored, regenerate with `reasons import-json network.json`) ``.
- Its default path constants confirm it is a working database, not test data: `reasons/api.py:31` `DEFAULT_DB = "reasons.db"`, `reasons/ask.py:383`, `reasons/derive.py:647`, `reasons/cli.py:3396` (`--db` default), and `reasons/mcp_server.py:31-36` walks up from cwd looking for `reasons.db`.

**The word "binary" in the code is about file *classification*, not fixtures.**
In `reasons/check_stale.py:37` "binary" means a source file that "holds a NUL" or is not UTF-8 (`:68`, `:98`, `:217`, `:281`, `:541`, `:720`; mirrored in `reasons/cli.py:1347`). In `reasons/llm.py:281,296-298` "binary" means an executable found via `shutil.which`. Neither is a stored binary fixture.

**No assets are packaged for distribution.**
`pyproject_package_data_and_assets` shows `[tool.setuptools] packages = ["reasons", "reasons_lib"]` with no `package-data` / `data-files` keys.

### What the observations *cannot* answer

1. **Downstream consumers.** Every observation is scoped to this repo. Nothing examines external repositories/packages that depend on `ftl-reasons`. The search for the literal string `downstream` (`search_docs_downstream_assets_fixtures`) returned `0` matches, so there isn't even a pointer to where those consumers live. **This part of the question is unanswerable from the given data.**
2. **The `tests/` tree itself.** The question asks about things *outside* `tests/`, but the root listing is truncated: `root_hidden_and_asset_directories` reports `total_entries: 151` while showing only ~66, and the `tests/` listing stops at `test_embeddings.py`. We see no `tests/fixtures/` or `tests/data/` subdirectory, but we cannot prove one doesn't exist.
3. **Hidden directories were not fully enumerated.** The truncated root listing does not show `.github/` or `.claude/` — yet `.claude/skills/reasons/SKILL.md` and workflow files are clearly present (referenced in `search_docs_downstream_assets_fixtures` and searched in `search_workflows_asset_lfs_downloads`). So "not listed" ≠ "not present."
4. **Subdirectory `.gitattributes` files.** Only the root was probed.
5. **Non-matching committed binaries.** All searches are keyword/path-based. A committed image, `.sqlite`, `.parquet`, etc. that doesn't contain the words "asset", "fixture", "lfs", or "binary" would not surface.
6. **Built artifacts.** There's no `MANIFEST.in` observation, so whether a built sdist/wheel carries data files is unknown.

### Verdict

For **this repo**, the evidence points to *no* binary fixtures outside `tests/` — `reasons.db` is gitignored and regenerated (`reasons/export_card.py:145`), there is no LFS config, no `assets/` reference, and no packaged data. But because the directory listings are truncated and the searches are keyword-based, this is a strong indication rather than a proof, and **the downstream-consumers angle simply isn't covered by the observations at all.**

## Topics to Explore

- [file] `.gitignore` — Confirms the full set of regenerated/local artifacts vs. committed files; the `*.db` and `network.json` entries explain why no binary fixture is checked in.
- [general] `downstream-consumers-of-ftl-reasons` — The observations are repo-local; to answer the "downstream consumers" half you must inspect the dependent repositories directly.
- [general] `distribution-artifacts` — Build a wheel/sdist (or inspect `MANIFEST.in`) to confirm whether any data files ship despite the empty `package-data` section.
- [function] `reasons/check_stale.py:hash_lines` — Clarifies why "binary" appears throughout the code: it labels source files with NUL bytes / non-UTF-8 content, not stored fixtures.
- [general] `tests-fixtures-directory` — Re-enumerate `tests/` in full (the provided listing is truncated at `test_embeddings.py`) to rule out a `tests/fixtures/` subdirectory.

## Beliefs

- `no-git-lfs-config` — There is no `.gitattributes` at the repo root, so no git-lfs tracking rules are defined there.
- `reasons-db-is-gitignored` — `reasons.db` is excluded by the `*.db` pattern in `.gitignore` and regenerated from `network.json` via `reasons import-json network.json` (`reasons/export_card.py:145`).
- `setuptools-packages-omit-data` — `[tool.setuptools]` declares only the `reasons` and `reasons_lib` packages with no `package-data`, so no binary assets are packaged.
- `binary-in-check-stale-means-non-utf8` — In `reasons/check_stale.py`, "binary" refers to source files containing a NUL byte or non-UTF-8 content (line 37), not to fixture files.
- `default-db-path-is-cwd-relative` — The default database path resolves to `reasons.db` in the current directory (`reasons/api.py:31`, `reasons/ask.py:383`, `reasons/cli.py:3396`), with `reasons/mcp_server.py:31-36` walking upward to discover it.
