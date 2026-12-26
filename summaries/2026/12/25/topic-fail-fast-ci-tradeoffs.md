---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Compare CI cost, feedback latency, and diagnostic coverage when disabling fail-fast.

# Disabling Fail-Fast in ftl-reasons: Cost, Latency, and Coverage

## First, the headline: one of the two "fail-fast" layers is already off

"Fail-fast" means two independent things in this repo's pipeline, and the observations resolve them very differently.

**1. Test-level (pytest `-x` / `--exitfirst` / `--maxfail`) — already disabled.**

- `pyproject.toml`'s `[tool.pytest.ini_options]` (the final lines, ~33–35 of the 35-line file) contains exactly one setting: `testpaths = ["tests"]`. There is no `addopts`, so no `-x` or `--maxfail` is injected into any run.
- The `find_failfast_logic_in_python` probe (`fail_fast|fail-fast|failfast|exitfirst|maxfail`) returned **0 matches** — no conftest, no marker logic, no custom harness toggles it.
- Both documented invocations are bare: `uv run --extra test pytest tests/ -v` (CLAUDE.md, "Running Tests," ~lines 87–93) and plain `pytest` (CONTRIBUTING.md, ~lines 15–22), which notes the project uses "no additional plugins beyond pytest-cov" — so no pytest-xdist or anything else that alters failure semantics.

At the pytest layer, "disabling fail-fast" is therefore a **no-op** — the 211-test suite already runs to completion. The real comparison is *current full-run behavior vs. a hypothetical fail-fast configuration*.

**2. Job-level (GitHub Actions `strategy.fail-fast`) — unknown, and implicitly ON if a matrix exists.**

`list_ci_workflows` shows exactly one workflow, `.github/workflows/tests.yml`, but its **body was never captured**. Two content probes over `.github/workflows` both came back empty:

- Pattern `fail` → 0 matches: the workflow never sets `fail-fast:` explicitly. GitHub Actions **defaults matrix `fail-fast` to true**, so absence of the key means cancellation-on-first-failure is *implicitly on* if `tests.yml` defines a matrix (plausible, given `requires-python = ">=3.10"`). Disabling it would require writing `strategy.fail-fast: false` explicitly.
- Pattern `pytest` → 0 matches: **anomalous** for a workflow named `tests.yml`. Either CI invokes tests through an indirect wrapper (Makefile/tox/hatch), or the file doesn't run pytest at all, or the probe searched filenames rather than contents. Until someone reads the file, every Actions-layer claim below is conditional.

(`find_shell_failfast_set_e` also found no `set -e` — no shell wrappers with fail-fast semantics in scope.)

## The three-axis comparison

### CI cost

**pytest layer.** Fail-fast saves compute proportional to (per-test cost × tests skipped). That product is tiny here: 211 tests of pure-Python dependency-graph and SQLite logic, with a `test` extra (~line 15 of `pyproject.toml`) of just pytest, pytest-cov, and pyyaml — no browser, no service containers, no network for the core suite. Fixed costs (checkout + `uv` environment setup + install) dominate the job, and fail-fast cannot skip them. Disabling fail-fast costs at most a few seconds of extra runner time on a red run — noise. The one caveat: the `test-pg` extra (~line 17, psycopg) hints at Postgres-backed tests that appear nowhere in CLAUDE.md's test-file listing; if a live-DB job exists in CI, *that* is the leg where fail-fast economics become non-trivial.

**Actions layer.** Disabling `strategy.fail-fast` means a red leg no longer cancels its siblings: worst case, (matrix size − 1) extra legs of a seconds-long job. Note the reverse effect too — with fail-fast ON, a flaky first leg cancels legs that would have surfaced real failures, and each subsequent CI cycle re-pays the full fixed cost. Cancellation can *increase* total spend across a debugging session.

### Feedback latency

Split this into two quantities people often conflate:

- **Time to first failure signal** — fail-fast minimizes this, but only when the first failure lands early in run order. pytest collects `tests/` alphabetically (`test_api.py` … `test_summarize.py`), so the stopping point is a property of *filenames*, not causality. A regression in `test_storage.py` — late alphabetically — burns nearly the whole run under `-x` anyway.
- **Time to complete diagnosis** — where disabling fail-fast wins for *this* codebase. The system is a dependency tracker: a root-cause bug in `network.py` propagation fans out into `test_backtracking.py`, `test_dialectical.py`, `test_outlist.py`, and `test_summarize.py`. Fail-fast serializes that into N fix→push→CI cycles, each paying queue + install + run latency; a full run delivers the entire failure manifest in cycle 1. One slightly later signal, many fewer round trips.

At the Actions layer, disabling fail-fast delays the final verdict until the slowest matrix leg finishes — but the verdict arrives complete ("fails on 3.10 only" vs. "fails everywhere"), which is the diagnostic payload a matrix exists to produce. The latency benefit people want from `-x` is better obtained locally (`pytest --lf`, or targeting one file) while CI keeps full coverage.

### Diagnostic coverage

Strictly monotone: disabling fail-fast can only grow the set of observed failures. The value here is **failure clustering by module boundary**:

- `network.py` propagation underlies backtracking, dialectical, outlist, and summarize behavior → those suites failing *together* points at propagation.
- `storage.py` is an independent SQLite serialization path → failing *alone* points at persistence.
- `merkle.py` / `check_stale.py` are hash-based and orthogonal.

With `-x`, that pattern is hidden behind whichever file sorts first; the manifest you get is order-dependent noise. A full run also shows what *passed* (especially under the documented `-v` invocation), bounding the bug's blast radius. At the Actions layer, coverage loss from fail-fast is precisely the cancelled legs — including their in-flight logs, which GitHub discards on cancellation.

### Summary

| Axis | pytest layer (`-x`/`--maxfail`) — currently OFF | Actions layer (`strategy.fail-fast`) — implicit ON if matrix |
|---|---|---|
| CI cost of disabling | ~Seconds; install dominates regardless | ≤ (matrix−1) legs of a seconds-long job; avoids re-run spend from flaky cancellations |
| Feedback latency | First signal later by ~seconds; complete manifest in one cycle instead of N | Verdict delayed to slowest leg, but arrives cross-version-complete |
| Diagnostic coverage | Full failure set enables module-boundary clustering (propagation vs. storage vs. hashing) | Preserves all per-version results and logs |

**Bottom line:** with 211 fast, dependency-light tests, the pytest-layer trade is a wash on cost and a clear win for full runs on latency-to-diagnosis and coverage. The only place fail-fast is plausibly *active* today is the Actions matrix default — and that's exactly the part of the pipeline the observations didn't capture.

## What the observations can't settle

1. **The body of `.github/workflows/tests.yml`** — the decisive missing artifact. Matrix shape, Python versions, runner OS, how tests are invoked, and whether `strategy.fail-fast: false` is needed are all unknown because both content greps returned 0 matches.
2. **Measured suite duration** — "fast" is inferred from the dependency list, not from timing data or CI run history.
3. **Postgres-backed tests** — the `test-pg` extra exists in `pyproject.toml` but no PG test file appears in CLAUDE.md's listing; a live-DB job would change the cost calculus materially.
4. **Wrapper scripts** — a Makefile/tox/hatch config could inject `-x` outside the searched files; the `pytest`-grep anomaly makes this worth ruling out.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole CI workflow whose body was never captured; read it to settle matrix shape, Python versions, and how tests are invoked (both content greps returned 0 matches).
- [general] `actions-matrix-failfast-default` — GitHub Actions defaults `strategy.fail-fast` to true for matrix jobs; the implicit-vs-explicit distinction is the crux of "disabling fail-fast" at the job layer.
- [file] `pyproject.toml` — The `[tool.pytest.ini_options]` table (~lines 33–35) is where `addopts` like `-x`/`--maxfail` would live; the `test-pg` extra (~line 17) hints at Postgres tests that would change the cost calculus.
- [file] `tests/test_network.py` — Propagation and cascade tests sit at the base of the failure fan-out; mapping which suites transitively depend on `network.py` calibrates the clustering value of a full failure manifest.
- [general] `pytest-collection-order` — pytest collects `tests/` alphabetically (test_api.py → test_summarize.py), so a fail-fast stop point is a function of filename order, not causal importance.

## Beliefs

- `pytest-config-lacks-failfast-flags` — `pyproject.toml`'s `[tool.pytest.ini_options]` (~lines 33–35) sets only `testpaths = ["tests"]`, so no `-x`/`--exitfirst`/`--maxfail` is configured anywhere and the suite runs to completion by default.
- `python-sources-contain-no-failfast-logic` — A repo-wide search for `fail_fast|fail-fast|failfast|exitfirst|maxfail` returned zero matches, so fail-fast behavior can only originate from CLI flags or workflow config, never from code.
- `ci-workflows-dir-contains-single-workflow` — `.github/workflows/` holds exactly one file, `tests.yml`, making it the only place CI-level fail-fast (`strategy.fail-fast`) could be configured.
- `ci-config-contains-no-explicit-pytest-call` — Grepping `.github/workflows` for `pytest` returned 0 matches, so any CI test run must be invoked indirectly (via a wrapper script or tool) rather than through a direct `pytest` command.
- `test-extra-excludes-heavy-runtime-deps` — The `test` extra in `pyproject.toml` (~line 15) pulls only pytest, pytest-cov, and pyyaml, so the core 211-test suite needs no database driver or network client and full-run cost is dominated by setup, not test execution.
