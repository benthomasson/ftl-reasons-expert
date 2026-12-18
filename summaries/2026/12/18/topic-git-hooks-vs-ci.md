---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Understanding that `.git/hooks/*.sample` files are inert and local-only clarifies why the phrase search there is a false positive and why CI is the right enforcement layer.

## Understanding the false positive and the right enforcement layer

### What `.git/hooks/*.sample` files actually are

The observation listing for `.git/hooks` shows **14 files**, and every one of them ends in `.sample`: `applypatch-msg.sample`, `commit-msg.sample`, `fsmonitor-watchman.sample`, `post-update.sample`, `pre-applypatch.sample`, `pre-commit.sample`, `pre-merge-commit.sample`, `pre-push.sample`, `pre-rebase.sample`, `pre-receive.sample`, `prepare-commit-msg.sample`, `push-to-checkout.sample`, `sendemail-validate.sample`, and `update.sample`.

These are the stock templates that `git init`/`git clone` populates on every machine. Two properties matter here:

1. **They are inert.** Git only executes a hook if the file is named exactly like the hook event (e.g. `pre-commit`) and is executable. The `.sample` suffix means Git ignores them. Nothing in this repo renames or chmods them, and no observed workflow does either.
2. **They are local-only.** `.git/` is never tracked, so a fresh checkout gets a *fresh* set of samples on each developer's machine (or CI runner). They cannot carry project-specific policy.

The repo-wide search for `\.git/hooks|hooks/.*\.sample|\.sample` returns **0 matches** (`search_repo_for_git_hooks_and_sample_mentions.total_count: 0`). So no tracked file — not `CONTRIBUTING.md`, not `CLAUDE.md`, not any source file — references sample hooks. Combined with `CONTRIBUTING.md` documenting only `pip install -e ".[test]"` and `pytest` (no hook-install step), the `.git/hooks/*.sample` files are provably disconnected from the project's documented workflow.

### Why the phrase search there is a false positive

The observation `search_code_for_phrase_or_enforcement_logic` returns 6 matches, and none of them are enforcement logic:

- `reasons/api.py:3628` — `# phrase of its parts, so it matches the word as a whole.`
- `reasons/storage.py:19` — `# api._fts_search queries such a word as a phrase of its parts, so the word`
- `tests/test_access_tags.py:166` — `def test_show_node_raises_on_forbidden(self, db_path):`
- `tests/test_access_tags.py:217` — `def test_explain_raises_on_forbidden(self, db_path):`
- `tests/test_access_tags.py:242` — `def test_trace_raises_on_forbidden(self, db_path):`
- `tests/test_access_tags.py:345` — `def test_api_trace_access_tags_raises_on_forbidden(self, tmp_path):`

The two `phrase` hits are comments about SQLite FTS tokenization — a search term is treated as a *phrase* of its parts. The four `forbidden` hits are pytest method names for access-control denial behavior (`test_show_node_raises_on_forbidden`, etc.). Neither is a rule forbidding a literal phrase in the repository, so a grep that flags them is matching text that describes unrelated features.

If a recursive grep that *does* descend into `.git/` picks up `.sample` files, the hit is even more clearly a false positive: those files are shipped by Git itself, are not maintained by this project, and are not part of any pull request. Treating their contents as evidence of a project rule is exactly the category error that the "inert, local-only" fact rules out.

### Why CI is the right enforcement layer

The observations are consistent with a policy enforced through tests, not through local hooks:

- The only workflow is `.github/workflows/tests.yml` (`ci_workflows_directory.entries`).
- `CONTRIBUTING.md` (lines 17–20) says to run `pytest` and that "The project uses pytest with no additional plugins beyond pytest-cov."
- `CLAUDE.md` documents `uv run --extra test pytest tests/ -v` and says there are "211 tests covering all features."
- Searching the workflow for `pattern: "grep|rg |git grep|phrase|forbidden|disallowed|enforce|sample|hooks"` returns **0 matches** (`search_workflows_for_enforcement_commands.total_count: 0`).

So the existing CI is a test runner, not a grep-based linter. That is the appropriate home for enforcement for three reasons:

1. **It is version-controlled.** `tests.yml` and `tests/test_access_tags.py` are tracked and reviewed like any other code. A local `.git/hooks/pre-commit` is not.
2. **It applies to every contributor uniformly.** Local hooks are opt-in per clone; CI runs on every PR regardless of what hooks a developer has installed.
3. **It tests behavior, not strings.** The `forbidden` tests in `tests/test_access_tags.py` exercise access-control denials — behavior CI can actually verify. A grep for the word "forbidden" does not, which is why the current grep-style search produces only false positives.

### What the observations do not show

- **The contents of `.github/workflows/tests.yml`.** We only know it exists and contains no matches for the enforcement-grep pattern. We cannot say *what* it runs — presumably `pytest`, but the file body is not shown.
- **The actual grep output that originally hit `.sample` files.** The observations contain the hook directory listing but not a grep dump, so the specific "phrase search there" hit is inferred from the presence of those files rather than demonstrated.
- **Whether any contributor has ever activated a hook locally.** That state lives outside the repository and cannot be verified from tracked files.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow; confirm what commands it runs and whether it invokes `pytest` or adds any additional checks.
- [file] `tests/test_access_tags.py` — Contains all four `forbidden` matches; verify they assert access-control denial behavior rather than a phrase rule.
- [file] `reasons/storage.py` — Defines `_fts_search` / FTS query construction referenced by the `phrase` comment on line 19.
- [file] `reasons/api.py` — The `phrase` comment on line 3628 sits in the API wrapper around the FTS query; read the surrounding function to see the query shape.
- [general] `local-hooks-vs-ci-enforcement` — Compare installable `.git/hooks/pre-commit` workflows with CI-based enforcement to see why per-clone hooks cannot carry team policy.

## Beliefs

- `sample-hook-files-are-inert` — All 14 files observed under `.git/hooks` end in `.sample`, so Git does not execute them until they are renamed and made executable.
- `repo-has-no-sample-hook-references` — The repo-wide search for `\.git/hooks|hooks/.*\.sample|\.sample` returns 0 matches, confirming no tracked file depends on sample hooks.
- `phrase-hits-are-fts-comments` — The only `phrase` matches in source are comments at `reasons/api.py:3628` and `reasons/storage.py:19` describing SQLite FTS tokenization.
- `forbidden-hits-are-access-control-tests` — The four `forbidden` matches are test-method names at `tests/test_access_tags.py:166`, `:217`, `:242`, and `:345` asserting access-control denial behavior.
- `ci-workflow-has-no-grep-enforcement` — `.github/workflows/tests.yml` contains 0 matches for `grep|rg |git grep|phrase|forbidden|disallowed|enforce|sample|hooks`; enforcement therefore flows through the documented `pytest` suite rather than a grep step.
