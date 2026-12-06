---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Look for migration reports, import failures, or support requests mentioning `reasons_lib` or `rms`.

## What I found

The observed searches did **not** find any explicit migration reports, import-failure messages, or support requests:

- `reasons_lib` search: 0 matches
- `\brms\b` search: 0 matches
- `migrat|migration` search: 0 matches
- `ImportError|ModuleNotFoundError|import fail|failed to import` search: 0 matches

However, the file contents returned by the observation show migration-related history and backward-compatibility intent:

- `CHANGELOG.md:106-110` records the rename from `rms` to `reasons` in `0.3.0`:
  - “Renamed from `rms` to `reasons` (CLI, library, package)...”
  - “Published to PyPI as `ftl-reasons`”
- `CHANGELOG.md:136` mentions the historical Python API path `reasons_lib.api`.
- `CLAUDE.md:5` explains the rename rationale: “Previously called `"rms"` — renamed because tool name ablation showed `"rms"` confused LLMs by 5pp.”
- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and is “also aliased as `reasons_lib` for backwards compat.”
- `CLAUDE.md:35` lists `reasons_lib/` as a “backwards-compat shim — re-exports from `reasons/`.”
- `pyproject.toml:31` confirms `reasons_lib` is still packaged:

```toml
packages = ["reasons", "reasons_lib"]
```

- `pyproject.toml:27-28` exposes CLI scripts as `reasons` and `reasons-mcp`; there is no `rms` CLI entry point.

The only observed “import” fixes in `CHANGELOG.md` are for the `import-agent` command, not Python module import failures:

- `CHANGELOG.md:33` — “Import-agent: moved active premise...”
- `CHANGELOG.md:51-54` — import-agent/outlist/propagation fixes

## Important data-quality caveat

There is a contradiction in the observations:

- The search says `reasons_lib` has 0 matches across all files.
- But `reasons_lib` literally appears in `CLAUDE.md:24`, `CLAUDE.md:35`, `pyproject.toml:31`, and `CHANGELOG.md:136`.
- The search says `\brms\b` has 0 matches.
- But `rms` literally appears in `CHANGELOG.md:109`, `CLAUDE.md:5`, and `CLAUDE.md:98`.

So the “all files” search results should be treated as unreliable or misconfigured for this question. The zero-match results do not prove the absence of `reasons_lib`/`rms` references.

Also, actual support requests and migration reports usually live in GitHub Issues, PRs, Discussions, or external support systems. The observations only include `.github/workflows/tests.yml`, not issue-tracker data, docs, README, or issue templates. So we cannot conclude from this observation set whether external users filed migration/import-failure support requests.

## Bottom line

Inside the observed repository content, there are no direct support-request or import-failure records mentioning `reasons_lib` or `rms`. There is clear evidence that the project intentionally migrated from `rms` to `reasons`, kept `reasons_lib` as a backward-compatibility shim, packaged it via `pyproject.toml:31`, and does not expose an `rms` CLI entry point. To answer the support/migration-report question fully, we need access to GitHub Issues/PRs and any external support system.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirm exactly what the backward-compatibility shim re-exports and whether `import reasons_lib` / `reasons_lib.api` still works.
- [file] `pyproject.toml` — Verify package inclusion, CLI entry points, and absence of any `rms` script or package alias.
- [general] `github-issues-and-prs` — Search actual issue tracker and PR comments for migration reports, `ModuleNotFoundError`, `ImportError`, or `rms` confusion.
- [file] `CHANGELOG.md` — Review the `0.1.0` through `0.3.0` entries for the rename and compatibility history.
- [general] `migration-guide` — Look for a README/docs migration section explaining how users should move from `rms` to `reasons` and `reasons_lib`.

## Beliefs

- `reasons-was-renamed-from-rms-in-0-3-0` — `CHANGELOG.md:109` documents the rename from `rms` to `reasons` for the CLI, library, and package.
- `reasons-lib-is-a-backward-compatibility-shim` — `CLAUDE.md:35` states `reasons_lib/` re-exports from `reasons/` for backwards compatibility.
- `reasons-lib-is-packaged-with-ftl-reasons` — `pyproject.toml:31` includes both `reasons` and `reasons_lib` in the setuptools package list.
- `pyproject-exposes-reasons-cli-not-rms-cli` — `pyproject.toml:27-28` defines `reasons` and `reasons-mcp` scripts, with no `rms` entry point.
- `observed-reasons-lib-and-rms-searches-contradict-file-contents` — The search result reports zero matches for `reasons_lib` and `rms`, while returned files contain both tokens.
