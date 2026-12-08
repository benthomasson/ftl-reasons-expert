---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_cli.py (a4afe753)

The diff is still relevant: `tests/test_cli.py` remains the active CLI test file, and the change is a localized test-isolation fix. The commit explains that `derive` creates its `reviews/` report directory before discovering there is nothing to derive from, so the empty dry-run test must run in a temporary working directory. The new test changes into `tmp_path` with `monkeypatch.chdir`, matching the neighboring dry-run test’s filesystem isolation pattern.

## Beliefs

- `derive-creates-reviews-before-empty-check` — `derive` creates the `reviews/` report directory before it determines there are no nodes to derive from, including for an empty `--dry-run` invocation.
- `derive-reports-are-cwd-relative` — The `reviews/` report directory is resolved relative to the current working directory, so CLI tests that invoke `derive` must isolate the working directory.
- `derive-empty-test-isolates-cwd` — `test_derive_dry_run_empty` uses `monkeypatch.chdir(tmp_path)` to keep the generated empty `reviews/` directory out of the repository checkout.
- `empty-database-derive-dry-run-exits-1` — Running `derive --dry-run` against an initialized database with no nodes exits with code 1.

## Belief Maintenance Signals

No maintenance signals detected.
