---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: The current sweep searched only `pytest.param`; a follow-up should search `@pytest.mark.parametrize` and count tuples-vs-`pytest.param` usage to size parameterized coverage

# The follow-up already ran — and it settles the question at zero

## What the original note was saying

The earlier sweep grepped `tests/` for `pytest\.param` only and flagged a gap: to "size parameterized coverage" you also need to count `@pytest.mark.parametrize` decorators, and split their argument lists into **plain tuples** (`[("a,b,c", True, 3), ...]`) versus **`pytest.param(...)` entries** (which carry per-case `id=` / `marks=` metadata). That ratio tells you how much per-case identity the suite invests in.

## What the new observations show

The follow-up searches are in the observations, and every one comes back empty:

| Pattern | Count in `tests/` |
|---|---|
| `pytest\.param` | **0** |
| `pytest\.mark\.parametrize` | **0** |
| `parametrize` (any spelling) | **0** |
| `ids\s*=` | **0** |

**Tuples vs `pytest.param` is 0 : 0.** Parameterized coverage is **0 of the 211 tests** CLAUDE.md reports under "Running Tests" — the suite is entirely unrolled, discrete test functions and methods.

## Why these four greps together are conclusive (one subtlety)

- The broad `parametrize` grep **subsumes** the decorator grep: `pytest.mark.parametrize` contains the substring `parametrize`, so it also catches alternate spellings (`from pytest import mark` + `@mark.parametrize`, `from pytest.mark import parametrize`) and dynamic `metafunc.parametrize(...)` inside a `pytest_generate_tests` hook.
- The subtlety: the broad grep does **not** subsume `pytest.param` — that string contains `param`, not `parametrize`. So the dedicated `pytest\.param` grep was genuinely necessary, and it independently confirms zero.
- Zero `pytest.param` is also a *logical corollary* of zero `parametrize`: `pytest.param` only means something inside a parametrize argument list. With no decorators, there's nowhere to use it.
- Zero `ids\s*=` confirms there's no per-case ID metadata anywhere — that pattern would even match an ordinary local variable named `ids`, and there isn't one.

## The sampled files corroborate the greps

- **`tests/test_any_mode.py`** (221 lines): every test is hand-unrolled. The `db` fixture (~lines 8–12) builds a tmp-path SQLite; `TestAnyModeAdd` (~lines 15–79) repeats the `a`/`b`/`c`/`x` scaffolding across all six tests; `TestPremiseCountWarning` (~lines 111–142) is four tests that differ *only* in the call made and the expected `premise_count` — a textbook parametrize candidate sitting unparametrized.
- **`tests/test_dialectical.py`** (269 lines): no fixture at all — each test constructs `Network()` inline. Three error-path tests (`test_challenge_nonexistent_raises`, `test_defend_nonexistent_target_raises`, `test_defend_nonexistent_challenge_raises`) all assert `pytest.raises(KeyError)` and would collapse into one parametrized test.
- **`tests/conftest.py`** (71 lines): the entire pytest surface is the `pg` marker registration (~line 10), the `skip_no_pg` marker (~line 45), the `pg_api` fixture (~lines 48–70), and session-start/finish hygiene hooks. No `pytest_generate_tests`, no parametrization helpers.
- Note the irony in the observation keys: `sample_parameterized_test_any_mode` and `sample_parameterized_test_dialectical` — the retrieval asked for parameterized samples, and the best candidates it could return contain **zero** parametrization. That's evidence in itself.

## What "sizing" actually resolves to

- **0/211 ≈ 0% parameterized coverage**; the collected-item count equals the test-function count exactly.
- The question inverts: it's not "migrate tuples to `pytest.param`" — there's nothing to migrate. It's "how much unrolled repetition could parametrize absorb, and can readability survive?" The current style gives every case a descriptive name in `pytest -v` output; adopting parametrize would require introducing an `ids=` / `pytest.param(id=...)` convention that today has **zero** usage in the repo.
- If parametrize is ever introduced, CLAUDE.md's "211 tests covering all features" line must be updated, since collected items would decouple from function count.

## What the observations still don't prove

1. **No per-file provenance.** All four search results show `matches: []` with no file list, so we're trusting that "in_tests" covered all ~13 test modules CLAUDE.md lists — only three files' contents are actually shown.
2. **Truncated samples.** `test_any_mode.py` shows 200 of 221 lines and `test_dialectical.py` 200 of 269; the tails are unseen (though the greps presumably ran on full files).
3. **Out-of-scope dynamic paths.** A root-level `conftest.py` or pytest plugin using `pytest_generate_tests` would fall outside a `tests/`-scoped grep. The shown `tests/conftest.py` is clean, but nothing in the observations rules out plugin-level parametrization.

---

## Topics to Explore

- [file] `tests/test_network.py` — CLAUDE.md's propagation/cascade/diamond-dependency module; verifying it follows the same unrolled pattern would confirm the zero-parametrization finding beyond the two sampled files.
- [file] `tests/test_backtracking.py` — Trace/find_culprits/entrenchment logic is table-driven by nature (varying premise sets and expected culprits); the most likely home of latent parametrize candidates if the suite ever adopts them.
- [function] `tests/conftest.py:pytest_sessionfinish` — The repo-root hygiene gate that fails the run if tests leave stray artefacts; parametrized file-writing tests would multiply exposure to this failure mode.
- [general] `parametrize-refactor-payoff` — Estimate how many of the 211 tests (TestPremiseCountWarning's four, TestAnyModeAdd's six, the three KeyError tests) would collapse into parametrized cases, and whether `ids=` or `pytest.param(id=...)` is needed to preserve readable `pytest -v` names.
- [general] `dynamic-parametrization-paths` — Confirm no `pytest_generate_tests` / `metafunc.parametrize` hook exists outside `tests/` (root conftest, plugins, `pyproject.toml` pytest config), which the tests-scoped greps wouldn't cover.

## Beliefs

- `tests-contain-zero-parametrization` — Greps for `pytest.param`, `pytest.mark.parametrize`, bare `parametrize`, and `ids\s*=` across `tests/` all return zero matches, so none of the suite's 211 tests are parameterized.
- `pytest-param-requires-parametrize` — `pytest.param` only attaches per-case ids/marks inside `@pytest.mark.parametrize` argument lists, so its zero count follows necessarily from the zero decorator count.
- `collected-tests-map-one-to-one-to-test-functions` — Because nothing is parametrized, CLAUDE.md's "211 tests" corresponds exactly to the number of test functions/methods; introducing parametrize would decouple collected-item count from function count.
- `conftest-lacks-parametrization-machinery` — `tests/conftest.py`'s entire pytest surface is the `pg` marker, the `pg_api` fixture, `skip_no_pg`, and session-start/finish hygiene hooks — no `pytest_generate_tests` or parametrize helpers.
- `dialectical-missing-entity-errors-raise-keyerror` — `tests/test_dialectical.py` asserts `pytest.raises(KeyError)` in three error-path tests (challenge missing node, defend missing target, defend missing challenge), making them the suite's most compact parametrize candidates.
