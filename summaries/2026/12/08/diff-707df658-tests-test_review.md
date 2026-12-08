---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_review.py (707df658)

## Step 1: Relevance

The diff adds an autouse `_in_tmp_path` fixture to the `TestCmdReviewBeliefs` class. The current file's observations still list many `api.review_beliefs(...)` calls at lines 584+ that belong to that class, so the class (and its fixture setup) is still present. The change is not stale.

## Step 2: Beliefs

The commit fixes test pollution: they were leaving generated report files in the checkout because several CLI commands default their output paths relative to the working directory. The autouse fixture makes the whole `TestCmdReviewBeliefs` class operate inside `tmp_path`.

## Beliefs

- `review-beliefs-defaults-to-reviews-dir` — When `review-beliefs` runs without `--report-dir` or `--no-report`, it writes its JSON report to `reviews/` resolved against the process working directory.
- `default-report-paths-are-cwd-relative` — Default output paths for `deduplicate`, `derive`, and `review-beliefs` are relative to the working directory (not the db path), so callers/tests must chdir to control where artifacts land.
- `test-cmd-review-beliefs-chdirs-to-tmp-path` — `TestCmdReviewBeliefs` uses an autouse `monkeypatch.chdir(tmp_path)` fixture so its default-path CLI invocations do not write report files into the checkout.
- `deduplicate-produces-proposed-dedup-md` — `deduplicate` writes its plan to `proposed-dedup.md` in the working directory by default.

## Maintenance Signals

No existing beliefs were found via search, so nothing to invalidate directly. Beliefs that would be affected by this change if they existed: any claim that "tests never write files outside `tmp_path`" or "`review-beliefs` requires an explicit `--report-dir`" — both are contradicted by this diff (defaults do write files, and the fixture is the mechanism that keeps them in `tmp_path`).
