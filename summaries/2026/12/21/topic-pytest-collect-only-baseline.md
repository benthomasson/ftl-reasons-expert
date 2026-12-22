---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Run `pytest --collect-only -q | tail -1` and compare with `grep "def test_" | wc -l` to measure the true item‑level gap caused by the 13 parametrize sites.

# Measuring the Item-Level Gap: `--collect-only` vs. `grep`

## What each side of the comparison measures

**`grep -r "def test_" tests | wc -l` → 2332.** This is a *static text count* of test-function definitions. The key property: each parametrized function is counted **exactly once**, because `@pytest.mark.parametrize` lives on a decorator line, not on the `def` line. (Note: the naive `grep "def test_" | wc -l` with no path reads stdin and hangs — you need `-r` and the `tests/` scope to match pytest's `testpaths = ["tests"]` from `pyproject.toml`.)

**`pytest --collect-only -q | tail -1`** runs real collection without executing anything. In quiet mode, pytest emits one node ID per line, then a final summary like:

```
2391 tests collected in 1.13s
```

`tail -1` grabs exactly that summary. This is the *ground truth* count — after parametrize expansion, after testpaths filtering, after import-time collection of every module.

**The gap = collected − 2332**, and it should be attributable entirely to the 13 parametrize sites.

## The arithmetic: what we can predict before running

Each site with N parameter sets contributes **N − 1** extra items. Nine of the 13 sites have countable inline literals:

| Site | Param list | N | Δ |
|---|---|---|---|
| `tests/test_build_wiki.py:1020` | `["no manifest", "deleted", "truncated"]` | 3 | +2 |
| `tests/test_check_stale_pinned_lines.py:109` | `[False, True]` | 2 | +1 |
| `tests/test_check_stale_pinned_lines.py:453` | `[False, True]` | 2 | +1 |
| `tests/test_check_stale_pinned_lines.py:495` | `[False, True]` | 2 | +1 |
| `tests/test_embeddings.py:226` | 8 index pairs | 8 | +7 |
| `tests/test_lookup_id_and_hidden_out.py:81` | 4 formats | 4 | +3 |
| `tests/test_lookup_id_and_hidden_out.py:88` | 2 formats | 2 | +1 |
| `tests/test_lookup_id_and_hidden_out.py:169` | 4 queries | 4 | +3 |
| `tests/test_lookup_id_and_hidden_out.py:174` | 3 queries | 3 | +2 |

**Known subtotal: +21 → expect at least 2353 collected items.** The remaining four sites can't be counted statically — that's precisely why you run the command:

- `tests/test_check_quotes.py:166` — the `quote` list opens on the decorator line and continues below
- `tests/test_check_stale_pinned_lines.py:379` — `sorted(EDITS)` is *dynamic*; N = `len(EDITS)`
- `tests/test_check_stale_pinned_lines.py:528` — the `hunk, expected` tuple list is multiline
- `tests/test_lookup_id_and_hidden_out.py:158` — the `query` list is multiline

## Why the comparison is clean in this specific repo

Three findings make the gap attributable *only* to parametrize:

1. **No dynamic collection.** The sweep found zero `pytest_generate_tests`, `pytest_collection_modifyitems`, or `params=[...]` fixtures. Nothing else expands or filters items.
2. **conftest hooks don't touch counts.** `tests/conftest.py` defines only `pytest_configure` (registers the `pg` marker), `pytest_sessionstart`/`pytest_sessionfinish` (the repo-root litter guard). `skip_no_pg` and `pg_api` are *runtime* skips — `--collect-only` counts those items identically with or without `DATABASE_URL` set.
3. **Minimal config.** `[tool.pytest.ini_options]` contains only `testpaths = ["tests"]` — no `addopts`, no deselection.

## Ways the naive comparison can still lie

- **Stacked decorators multiply.** If two `parametrize`s sat on one function, items would be N₁×N₂, not N₁+N₂−1. The line spacing (e.g., lines 169 and 174 in `test_lookup_id_and_hidden_out.py` are 5 apart) suggests 13 distinct functions, but verify.
- **grep overcounts** if any `def test_` lines live in classes with `__init__`, `__test__ = False` classes, or non-`test_*.py` files under `tests/`.
- **Collection errors.** Modules importing optional extras (`pg`, `cluster`, `llm` in `pyproject.toml`) that aren't installed produce `N tests collected, M errors` or an "Interrupted" summary — `tail -1` still shows a number, but it isn't the full story. Check stderr.

## Cross-checks once you've run it

```bash
pytest --collect-only -q | tail -1                              # total items
pytest --collect-only -q | grep -c '\['                         # Σ N_i across parametrized fns
pytest --collect-only -q tests/test_embeddings.py | tail -1     # per-file attribution
```

The bracket count works because every parametrized node ID ends in `[param-id]` (e.g., `test_lookup[markdown]` from line 81). If `bracket_count − 13 ≠ collected − 2332`, one of the failure modes above is real.

## What's missing from the observations

To predict the exact number statically, we'd still need: the bodies of the three multiline lists (lines 166, 528, 158), the definition of `EDITS`, confirmation that the 13 decorators map to 13 distinct functions, and — obviously — the actual collect output. Static analysis has hit its ceiling; the run is the point.

---

## Topics to Explore

- [file] `tests/test_check_stale_pinned_lines.py` — Holds 5 of the 13 sites, including the only dynamic one (`sorted(EDITS)` at line 379) and the multiline `hunk, expected` table at line 528; reading these closes most of the uncountable gap.
- [file] `tests/test_lookup_id_and_hidden_out.py` — Contains five parametrize sites (81, 88, 158, 169, 174); the multiline `query` list at 158 is one of the four unknowns.
- [file] `tests/test_check_quotes.py` — Its `quote` parametrize at line 166 opens a multiline list; counting the entries bounds its contribution.
- [general] `parametrize-id-bracket-syntax` — How pytest names expanded items (`test_foo[param-id]`) and how to use those IDs to attribute the gap per site from `--collect-only -q` output.
- [file] `tests/conftest.py` — The session hooks (root-litter guard, `pg` marker/fixture) that shape test runs while provably leaving collection counts untouched.

## Beliefs

- `parametrize-causes-item-expansion` — Each of the 13 `@pytest.mark.parametrize` sites expands one grep-counted function into N collected items, so the gap between the collect-only total and the 2332 `def test_` matches equals Σ(N−1) across the sites.
- `known-sites-add-21-items` — The nine sites with inline literal lists contribute exactly 21 extra items, so `pytest --collect-only -q` must report at least 2353 items.
- `repo-lacks-dynamic-collection-hooks` — The codebase defines no `pytest_generate_tests`, `pytest_collection_modifyitems`, or `params=[...]` fixtures, making parametrize decorators the only mechanism that can push collected items above the `def test_` count.
- `pg-skip-gates-runtime-not-collection` — `skip_no_pg` and the `pg` marker in `tests/conftest.py` skip execution when `DATABASE_URL` is unset but never remove items from `--collect-only` output.
- `testpaths-constrains-collection-to-tests` — `pyproject.toml` sets `testpaths = ["tests"]` with no `addopts`, so the grep baseline must be scoped to `tests/` to be comparable to the collect-only count.
