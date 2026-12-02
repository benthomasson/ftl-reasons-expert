---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Explore relative vs. absolute source semantics and database-relative path handling.

## Relative vs. absolute source semantics

The code’s source-path handling is centered on `resolve_source_path` in `reasons/check_stale.py:22`. Its docstring at `reasons/check_stale.py:28-30` says it should:

> “Resolve a source string like `'repo-name/path/to/file.md'` to an absolute path. Tries agent repo first (for agent-imported beliefs where source is relative …”

So the contract is: `Node.source` may be stored as a relative string, and `check_stale`/pinning code normalizes it to an absolute filesystem path before hashing, checking Git history, or pinning URLs. The exact body of `resolve_source_path` is not in the observation, so the precise order beyond “agent repo first” is inferred.

There are three relevant context sources for relative paths:

1. **Agent repo mapping**
   - `reasons/import_agent.py:271` and `reasons/import_agent.py:344` do:
     ```python
     network.repos[agent_name] = str(Path(source_path).resolve().parent)
     ```
   - That registers the agent’s source directory as an absolute path under the agent name.
   - The docstring at `reasons/check_stale.py:28-30` says the resolver tries this agent repo first for relative sources from agent imports.

2. **Persisted repo map**
   - `reasons/storage.py` defines a `repos` table:
     ```sql
     CREATE TABLE IF NOT EXISTS repos (
         name TEXT PRIMARY KEY,
         path TEXT NOT NULL
     );
     ```
   - `Storage.save()` writes `network.repos` into that table, and `Storage.load()` restores it.
   - This means relative source resolution remains stable across DB reloads as long as the registered repo paths still exist.

3. **Database/project-relative fallback**
   - Tests pass `db_dir` into path-sensitive functions, e.g. `pin_sources(net, db_dir=git_repo)` and `check_stale(net, db_dir=git_repo, ...)` in `tests/test_pin_sources.py`.
   - Those tests add nodes with `source="source.md"` and expect resolution against the supplied `db_dir`.
   - `tests/test_check_stale.py:48` explicitly names a test `test_resolve_relative_to_db_dir`, confirming that relative sources can be resolved against the database/project directory.
   - So the practical model is: relative source strings are not resolved against the process CWD alone; they are resolved using known repo roots and/or `db_dir`.

Absolute source semantics are simpler in intent: the resolver returns an absolute path, so an already-absolute source should not need a base directory. However, the actual implementation details—symlink handling, `..` normalization, containment checks, Windows paths, and whether absolute paths are validated—are not visible in the observation.

There is also a separate URL layer. `pin_source_url` in `reasons/check_stale.py:292` rewrites GitHub branch URLs to a pinned SHA, and preserves non-GitHub URLs. `pin_sources` in `reasons/check_stale.py:311` uses that when pinning nodes. That is related to source identity but distinct from filesystem-relative path resolution.

Finally, be careful with keyword-search noise: `reasons/repair.py:120` and `tests/test_research.py:121-124` use “absolute” to mean absolute natural-language claims, not absolute filesystem paths. Those are unrelated to this path-resolution behavior.

What is missing from the observations: the body of `resolve_source_path`, any documentation under `docs/` (the docs search returned zero matches), and tests for traversal safety, symlinks, missing files, or whether `db_dir` means “directory containing `reasons.db`” or a broader project root.

## Topics to Explore

- [function] `reasons/check_stale.py:resolve_source_path` — Inspect the full implementation to confirm absolute-path passthrough, repo precedence, db-dir fallback, normalization, and error behavior.
- [file] `reasons/import_agent.py` — Shows how agent repo roots are registered in `network.repos` from imported belief source paths.
- [file] `reasons/storage.py` — Persists the `repos(name, path)` mapping and restores it into `Network.repos`; check migration and portability behavior.
- [file] `tests/test_pin_sources.py` — Demonstrates relative source resolution through `db_dir` and how pinning/staleness checks behave with Git-backed sources.
- [general] `db-dir-convention` — Determine whether `db_dir` is always the directory containing `reasons.db` or a project/repo root, because that affects how portable relative source paths are.

## Beliefs

- `resolve-source-path-tries-agent-repo-first` — `reasons/check_stale.py:28-30` states that relative sources from agent imports are tried against the agent repo first.
- `import-agent-registers-agent-repo-root` — `reasons/import_agent.py:271` and `reasons/import_agent.py:344` store `Path(source_path).resolve().parent` in `network.repos[agent_name]`.
- `storage-persists-repo-map` — `reasons/storage.py` defines a `repos(name, path)` table and its `save()`/`load()` methods round-trip `Network.repos`.
- `relative-source-resolution-supports-db-dir-base` — `tests/test_check_stale.py:48` and the `TestPinSources`/`TestCheckStaleGitAware` tests pass `db_dir` to resolve relative sources such as `source.md`.
- `pin-source-url-rewrites-github-branch-urls` — `reasons/check_stale.py:292`’s `pin_source_url` rewrites GitHub branch URLs to a pinned SHA and preserves non-GitHub URLs.
