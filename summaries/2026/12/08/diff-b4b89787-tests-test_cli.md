---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_cli.py (b4b89787)

## Step 1: Relevance Check

The diff touches `tests/test_cli.py` in the `TestDeduplicateSemantic` class (around lines 995–1027). The current file content is truncated before that region, but the visible helper `run_cli` and fixture structure match the diff. The commit's changes are additive fixtures (`tmp_path`, `monkeypatch` plus `monkeypatch.chdir(tmp_path)`) that are unlikely to have been reverted or superseded, and the observations confirm that `proposed-dedup.md` remains the default output (`reasons/cli.py` lines 4040–4041) and is referenced in `tests/test_cli.py` line 965. This diff is still relevant.

## Step 2: Extract Beliefs

The change reveals that the semantic `deduplicate` path produces a side-effect file (`proposed-dedup.md`) in the process's working directory, and that the CLI test helper `run_cli` does not control the cwd. Therefore, tests that exercise the non-`--auto` deduplicate path must `monkeypatch.chdir` themselves. The commit also references a conftest guard that detects files written into the repo root — establishing a codebase-wide invariant that tests must not leave artifacts in the repo root.

## Beliefs

- `deduplicate-writes-plan-to-cwd` — The `deduplicate` CLI command writes its review plan to `args.output` (default `proposed-dedup.md`) resolved relative to the current working directory, not the `--db` location.
- `run-cli-does-not-set-working-directory` — The `run_cli` test helper only patches `sys.argv`, `sys.stdout`, and `sys.stderr`; it does not control the process cwd, so tests must use `monkeypatch.chdir` to isolate any files written by CLI handlers.
- `semantic-dedup-tests-require-tmp-path-chdir` — `TestDeduplicateSemantic` tests that call `deduplicate` without `--auto` must `monkeypatch.chdir(tmp_path)`; otherwise `proposed-dedup.md` is created in the repo root.
- `conftest-rejects-repo-root-artifacts` — A `conftest.py` guard exists that detects files written to the repository root during the test run, causing such tests to fail.
- `semantic-dedup-tests-require-cluster-deps` — `TestDeduplicateSemantic` is gated behind `HAS_CLUSTER_DEPS` (i.e., `sentence-transformers` and `scikit-learn` must be installed) and skips otherwise.

## Maintenance signals

No maintenance signals detected. The `reasons_search` queries for `proposed-dedup.md`, conftest guard, and semantic dedup working-directory behavior all returned no existing beliefs.
