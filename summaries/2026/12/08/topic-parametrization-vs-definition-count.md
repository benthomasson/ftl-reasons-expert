---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Understand why `grep "def test_" | wc -l` undercounts as soon as `@pytest.mark.parametrize` is introduced.

# Why `grep "def test_" | wc -l` undercounts once `@pytest.mark.parametrize` appears

## Short answer

`grep "def test_" | wc -l` counts **test function definitions**. Pytest counts **collected test items**. Without parametrization those are roughly 1:1, so the grep trick looks correct. `@pytest.mark.parametrize` decorates an existing `def test_…` and multiplies the number of items pytest will run **without adding any new `def test_` line**. From that moment on, grep is a lower bound on the real test count, and the gap grows with each parametrized definition:

```
grep_count  = number of "def test_" lines
pytest_count = Σ over test functions of (product of parametrize value counts)
undercount   = Σ over parametrized functions of (item_count − 1)
```

## Concrete evidence in this repo

The `grep_parametrize_other` probe already shows 13 decorator sites across 5 files — every one of those is a test function whose item count is larger than 1:

| File | Line | Parametrization | Items from that def |
|---|---|---|---|
| `tests/test_check_quotes.py` | 166 | `"quote", [...]` | list length |
| `tests/test_build_wiki.py` | 1020 | `"how", ["no manifest","deleted","truncated"]` | 3 |
| `tests/test_check_stale_pinned_lines.py` | 109 | `"git_aware", [False, True], ids=["hash","git"]` | 2 |
| `tests/test_check_stale_pinned_lines.py` | 379 | `"edit", sorted(EDITS)` | `len(EDITS)` |
| `tests/test_check_stale_pinned_lines.py` | 453 | `"git_aware", [False, True], ids=["hash","git"]` | 2 |
| `tests/test_check_stale_pinned_lines.py` | 495 | `"git_aware", [False, True], ids=["hash","git"]` | 2 |
| `tests/test_check_stale_pinned_lines.py` | 528 | `"hunk, expected", [...]` | list length |
| `tests/test_embeddings.py` | 226 | `"indices", [[0,0],[1,1],[5,9],[0,2],[-1,0],[0,None],[0,"1"],[0,True]]` | 8 |
| `tests/test_lookup_id_and_hidden_out.py` | 81 | `"fmt", ["markdown","json","minimal","names-only"]` | 4 |
| `tests/test_lookup_id_and_hidden_out.py` | 88 | `"fmt", ["full","names-only"]` | 2 |
| `tests/test_lookup_id_and_hidden_out.py` | 158 | `"query", [...]` | list length |
| `tests/test_lookup_id_and_hidden_out.py` | 169 | `"query", ["", "-", "*", "x"]` | 4 |
| `tests/test_lookup_id_and_hidden_out.py` | 174 | `"query", ["", "-", "*"]` | 3 |

Each `def test_...` behind one of those decorators contributes **exactly one line** to `wc -l` regardless of the number of values. For example `tests/test_embeddings.py:226` alone makes the grep undercount by at least 7 (8 items − 1 def line), and `tests/test_lookup_id_and_hidden_out.py:158`’s multi-line list is likely larger still.

Stacked decorators make this worse: if two `@pytest.mark.parametrize` decorators sit on the same function, pytest produces the **cartesian product** of values, while `grep "def test_"` still counts one line.

## Other contributors unique to this repo

- `tests/conftest.py:29` defines `skip_no_pg = pytest.mark.skipif(not pg_available, ...)` from `DATABASE_URL`. Skipped items are still **collected**, so a `pytest --collect-only` count is the true upper bound, but they do not run — a second divergence from `grep`.
- `tests/conftest.py` only defines `pytest_configure`, `pytest_sessionstart`, `pytest_sessionfinish`, and the `pg_api` fixture (lines 6–70). There is **no `pytest_generate_tests` hook**, so all parametrization in this project is static decorator-based — meaning `grep parametrize` is a safe way to find it.
- `pyproject.toml:35` sets `testpaths = ["tests"]`, so pytest only collects from `tests/`. If the grep was run from the repo root, it would also match any `def test_` in `reasons/` or `reasons_lib/` — another reason the two numbers may not line up.

## A suspicious detail in the observations

`find_parametrize_usage` and `find_test_defs` both return `total_count: 0`, yet `grep_parametrize_other` returns 13 matches at the exact lines a `@pytest.mark.parametrize` probe should have found. That means at least one of those two "find" probes was scoped to the wrong path (e.g., `reasons/` only) or used a shell-escaping mistake (`\.` vs `.`). The 0 for `find_test_defs` is therefore **not trustworthy**, and the real undercount story is: the true `grep "def test_"` count is already nonzero, and every one of the 13 parametrize sites above inflates the pytest count beyond it.

## What is missing to compute the exact behaviour

- The full `grep "def test_" | wc -l` output run from the repo root over `tests/`.
- The literal list bodies for `tests/test_check_quotes.py:166`, `tests/test_check_stale_pinned_lines.py:158` / `:528`, so the item count per function can be computed.
- The grep scope used for the first two `find_*` probes (why they returned 0).
- A `pytest --collect-only -q` baseline to compare against `wc -l`.

## Topics to Explore

- [general] `pytest-collect-only-baseline` — Run `pytest --collect-only -q | tail -1` and compare with `grep "def test_" | wc -l` to measure the true item‑level gap caused by the 13 parametrize sites.
- [file] `tests/test_check_stale_pinned_lines.py` — Contains 5 of the 13 parametrize decorators; inspect whether any are stacked on the same function, which would produce a cartesian product.
- [file] `tests/conftest.py` — Session hooks and the `pg_api`/`skip_no_pg` fixtures determine which collected items actually run.
- [function] `tests/conftest.py:pytest_configure` — Registers the `pg` marker; confirms no dynamic test generation path exists in this repo.
- [diff] `parametrize-introduction-commit` — Diff of the commit that first added `@pytest.mark.parametrize` would show the grep/pytest counts diverging at the commit boundary.

## Beliefs

- `grep-def-test-counts-definitions-not-items` — Each `def test_` line contributes 1 to the grep count regardless of how many parametrize values decorate it.
- `parametrize-multiplies-collected-items` — A `@pytest.mark.parametrize` decorator adds one pytest item per parametrize value (per element of the cartesian product when stacked) while leaving the underlying `def test_` line unrepeated.
- `repo-has-thirteen-parametrize-decorators` — `grep_parametrize_other` reports 13 `@pytest.mark.parametrize` occurrences across `tests/test_check_quotes.py`, `tests/test_build_wiki.py`, `tests/test_check_stale_pinned_lines.py`, `tests/test_embeddings.py`, and `tests/test_lookup_id_and_hidden_out.py`.
- `find-probes-are-inconsistent-with-grep` — The `find_parametrize_usage` and `find_test_defs` probes returned `total_count: 0` while `grep_parametrize_other` matched 13 occurrences at the same lines, so those two probes were mis-scoped or mis-escaped and their zero counts are unreliable.
- `testpaths-restricts-collection-to-tests` — `pyproject.toml` sets `[tool.pytest.ini_options].testpaths = ["tests"]`, so pytest collects only from `tests/`; greps run from the repo root can therefore include extra `def test_` matches that pytest ignores.
- `no-dynamic-test-generation-hook` — `tests/conftest.py` defines only `pytest_configure`, `pytest_sessionstart`, `pytest_sessionfinish`, and fixtures; there is no `pytest_generate_tests`, so all parametrization is static.
