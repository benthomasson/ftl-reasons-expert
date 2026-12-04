---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Practice `git check-ignore -v` against candidate paths (e.g. `tests/reviews/`, `tests/beliefs.md`) to see how unanchored rules behave before adding fixtures.

## What the practice is

Before you add test fixtures under a path like `tests/reviews/` or `tests/beliefs.md`, run `git check-ignore -v <path>` to see whether git would silently exclude those files from the commit. `git status` doesn't tell you *why* a file is missing, and grepping `.gitignore` for the literal path won't help — you have to ask git to evaluate the rules against the candidate path.

The `-v` flag prints the matching source, line number, and pattern:

```bash
$ git check-ignore -v tests/reviews/
.gitignore:11:reviews	tests/reviews/

$ git check-ignore -v tests/beliefs.md
.gitignore:15:beliefs.md	tests/beliefs.md
```

Exit codes matter:
- `0` → path **is** ignored (bad for a fixture you want in the repo)
- `1` → path is **not** ignored (good)
- `128` → fatal (e.g. path outside the repo)

You can batch-check candidate fixtures with `--stdin`:

```bash
printf '%s\n' tests/reviews/ tests/beliefs.md tests/fixtures/sample.db \
  | git check-ignore -v --stdin
```

## Why it matters in this repo

The `.gitignore` (21 lines) contains several **unanchored** patterns — rules with no leading `/` — that match at *any* depth, not just at the repo root:

| Line | Pattern | Effect on `tests/…` |
|------|---------|---------------------|
| 11 | `reviews` | Matches any file or directory named `reviews`, including `tests/reviews/` |
| 15 | `beliefs.md` | Matches any file named `beliefs.md`, including `tests/beliefs.md` |
| 5 | `*.db` | Matches any `*.db` at any depth, e.g. `tests/fixtures/sample.db` |
| 16 | `entries/` | Any directory named `entries/` |
| 17 | `logs/` | Any directory named `logs/` |
| 18 | `*.log` | Any `.log` at any depth |
| 14 | `network.json` | Any file named `network.json` |

So if a test author creates `tests/reviews/golden.json` or `tests/beliefs.md`, `git add tests` will quietly not stage it. Locally the files exist, tests pass; in CI the fixtures are absent. That's exactly the failure mode this pre-check prevents.

Note that `grep` cannot find this for you. The `grep_review_beliefs_paths` observation searched `tests/reviews|beliefs\.md|reviews/` and only surfaced `.gitignore` line 15 for `beliefs.md` — the bare `reviews` pattern on line 11 never appears in the grep hits because it doesn't contain the trailing slash. That gap is precisely the reason to use `git check-ignore -v` rather than text search.

## Why the candidate paths are realistic here

- `reasons/review.py` (line 1 docstring: *"Review derived beliefs for validity, sufficiency, and necessity."*) provides the natural motive for a `tests/reviews/` directory — but the `reviews` rule on line 11 blocks it.
- `reasons/import_beliefs.py` (line 1: *"Import beliefs.md and nogoods.md into an RMS network."*, and `parse_repos` starting around line 49) parses a `## Repos` section from a `beliefs.md` file. Tests for that parser would naturally want `tests/beliefs.md` — which is swallowed by line 15.
- `tests/conftest.py` only defines `pytest_configure` (line 9) and the `pg_api` fixture (line 21). There are no generic file-path fixtures, so any file a test reads from disk must actually be committed — and therefore is exposed to `.gitignore`.
- Grep for `check-ignore` returned **0 matches** across the codebase (`grep_check_ignore_usage`), so this pre-check is not yet automated. It's a discipline to introduce, not something a hook already covers.

## What to do when `check-ignore` says "ignored"

1. **Rename the fixture path** so it doesn't collide, e.g. `tests/review-cases/` or `tests/review_data/` instead of `tests/reviews/`, and `tests/sample_beliefs.md` instead of `tests/beliefs.md`.
2. **Negate in `.gitignore`** — but remember git will not re-include a file whose *parent directory* is excluded. Since line 11 excludes the `reviews` directory itself, you need:
   ```gitignore
   !tests/reviews/
   ```
   added after line 11. For a file, `!tests/beliefs.md` after line 15 works because the parent (`tests/`) is not excluded.
3. **Anchor the original rule** — if `reviews` and `beliefs.md` were only meant to catch generated artifacts at the repo root, change them to `/reviews` and `/beliefs.md`. Leading-slash anchoring means "match only at the .gitignore's directory" and lets `tests/reviews/` through untouched. This is often the cleanest fix and matches how the repo likely intends those entries (they sit next to `.sdlc-loop/`, `.code-expert/`, `.coverage` — all top-level artifacts).

## Suggested workflow

1. Decide on the fixture path.
2. `git check-ignore -v <path>` before writing the file.
3. If exit code is `0`, fix `.gitignore` (anchor/negate) or choose a different path.
4. Re-run `git check-ignore -v` to confirm exit code `1`.
5. Only then add the fixture and the test that reads it.

## Topics to Explore

- [file] `.gitignore` — Which rules are anchored (`/foo`) vs unanchored (`foo`), and which unanchored rules would silently swallow fixtures at any depth
- [function] `reasons/import_beliefs.py:parse_repos` — The parser that consumes the `## Repos` section of a `beliefs.md` file and is the main reason a `tests/beliefs.md` fixture would exist
- [file] `tests/conftest.py` — Confirms there are no generic file-path fixtures, so any on-disk fixture must be committed and is therefore subject to `.gitignore`
- [general] `gitignore-anchoring-semantics` — How `/reviews`, `reviews`, and `reviews/` differ, and why negation cannot re-include a file whose parent directory is excluded
- [file] `reasons/review.py` — The review module that motivates a `tests/reviews/` directory, explaining why the collision is likely to recur

## Beliefs

- `gitignore-reviews-rule-is-unanchored` — `.gitignore` line 11 contains the bare pattern `reviews`, which matches a file or directory named `reviews` at any depth, so `tests/reviews/` would be ignored.
- `gitignore-beliefs-rule-is-unanchored` — `.gitignore` line 15 contains the bare pattern `beliefs.md`, which matches any file named `beliefs.md` at any depth, so `tests/beliefs.md` would be ignored.
- `gitignore-glob-db-rule-catches-test-fixtures` — `.gitignore` line 5 (`*.db`) matches any `.db` file at any depth, so SQLite fixtures under `tests/fixtures/` would also need a `check-ignore` check.
- `check-ignore-not-used-in-repo` — A repository-wide grep for `check-ignore` returns zero matches, so no existing tooling or test enforces this pre-commit check.
- `import-beliefs-parser-requires-beliefs-md-fixture` — `reasons/import_beliefs.py:parse_repos` reads a `## Repos` section from a provided `beliefs.md` file, so any test of that parser needs a committed fixture that bypasses the line-15 ignore rule.
