---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Design a CI step that runs `pytest --collect-only -q`, extracts the count, and fails if it exceeds a declared budget or diverges from 211.

# Designing the test-count guard

## What the codebase tells us

The short version: **this step doesn't exist yet, and it has to be net-new.** The observations establish three grounding facts:

1. **The 211 figure lives in exactly one tracked place** — `CLAUDE.md:89`, "211 tests covering all features." Every other `211` match in the repo is a git object hash in `.git/packed-refs` and `.git/FETCH_HEAD` (red herrings). So 211 is currently *prose, not a checked invariant*.
2. **Nothing collects or enforces counts today.** Searches for `collect-only` and for `test.?count|collected|tests? selected` both return zero matches. There is no existing step to modify — we're adding one to the sole workflow, `.github/workflows/tests.yml`.
3. **Don't be misled by "budget."** All 179 `budget` matches in this repo are *token/selection* budgets — `reasons/compact.py:20` (`budget: int = 500`, the token-budgeted summary) and `reasons/cluster.py:90` (`cluster_beliefs(beliefs, budget, ...)`). None relate to test counts. Our test-count budget is a new concept.

## The primitive: `pytest --collect-only -q`

Collection is deterministic here because `pyproject.toml`'s `[tool.pytest.ini_options]` sets `testpaths = ["tests"]` — a bare `pytest --collect-only -q` collects exactly the 13 test files listed in `CLAUDE.md`'s project structure, no path arguments needed. With `-q`, output is flat and parseable:

```
tests/test_network.py::TestPropagation::test_diamond_dependency
tests/test_network.py::TestPropagation::test_cascade_retraction
...
211 tests collected in 0.42s
```

Two behaviors matter for the guard:

- **Exit status is the first gate.** Collection errors (import failure, conftest error) make pytest exit non-zero (2), and it can still print a *partial* count like `203 tests collected, 1 error` — so you must check the exit status **before** trusting any parsed number, or a broken suite looks like a legitimate 203.
- **Zero tests** (`no tests collected`, exit 5) produces no parseable summary at all.

## Proposed step

Since we haven't read `.github/workflows/tests.yml` (see Gaps), I'd add this as a standalone job so it can be a required check and fail fast without blocking real test results — the main test job can `needs:` it if you want strict ordering.

```yaml
  test-count-guard:
    runs-on: ubuntu-latest
    env:
      EXPECTED_TEST_COUNT: "211"   # baseline, mirrors CLAUDE.md:89
      TEST_COUNT_BUDGET: "211"     # ceiling; move only in lockstep or downward
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"   # must match the main test job
      - name: Install test dependencies
        run: pip install -e ".[test]"   # same extras as the main test job
      - name: Enforce test count budget and baseline
        id: count
        shell: bash
        run: |
          set -euo pipefail

          if ! OUTPUT=$(pytest --collect-only -q 2>&1); then
            echo "$OUTPUT"
            echo "::error::pytest --collect-only exited non-zero — collection itself failed (import/conftest error)"
            exit 1
          fi
          echo "$OUTPUT"

          COUNT=$(printf '%s\n' "$OUTPUT" \
                  | grep -oE '^[0-9]+ tests? collected' \
                  | head -n1 \
                  | grep -oE '[0-9]+')

          if [ -z "${COUNT:-}" ]; then
            echo "::error::Could not parse 'N tests collected' from pytest output"
            exit 1
          fi
          echo "count=$COUNT" >> "$GITHUB_OUTPUT"

          echo "Collected $COUNT (baseline $EXPECTED_TEST_COUNT, budget $TEST_COUNT_BUDGET)"
          if [ "$COUNT" -gt "$TEST_COUNT_BUDGET" ]; then
            echo "::error::Test count $COUNT exceeds declared budget $TEST_COUNT_BUDGET"
            exit 1
          fi
          if [ "$COUNT" -ne "$EXPECTED_TEST_COUNT" ]; then
            echo "::error::Test count $COUNT diverges from declared baseline $EXPECTED_TEST_COUNT. If intentional, update EXPECTED_TEST_COUNT here and CLAUDE.md in the same PR."
            exit 1
          fi
```

Notes on the parsing: the regex `^[0-9]+ tests? collected` is anchored to the line start and tolerant of pytest's trailing `in 0.42s`, and handles the singular `1 test collected`. A useful cross-check is `echo "$OUTPUT" | grep -c '::'` (every node ID contains `::`), which doesn't depend on summary-line wording at all.

## Semantics: budget vs. baseline

There's a logical tension in "fails if it exceeds a budget **or** diverges from 211" worth naming: **with a hard equality gate at 211, any budget ≥ 211 is unreachable** — a count of 212 fails the equality check before the budget check can matter. The budget branch is only *live* if `TEST_COUNT_BUDGET < 211`. So pick a protocol deliberately:

- **Ratchet protocol (what I'd recommend):** `EXPECTED_TEST_COUNT` tracks the true count and is bumped deliberately in the same PR that adds/removes tests — along with `CLAUDE.md:89`, since that file steers AI-assisted work and a stale "211" misleads future agent sessions. `TEST_COUNT_BUDGET` starts equal and moves only in lockstep (or downward, to force deletions).
- **Headroom protocol:** if you later want growth without touching the baseline each PR, invert the tiers — budget becomes the hard gate (say 250, catching parametrization explosions) and divergence becomes a `::warning::` annotation. But per the stated requirement, both are hard failures today, so the ratchet protocol applies.

## What this guards against in *this* repo

- **Silent suite shrinkage.** `pyproject.toml` declares many optional extras (`pg`, `mcp`, `cluster`, `api`, `llm`, ...) while the `test` extra installs only pytest, pytest-cov, and pyyaml. If a test module ever imports an optional dependency at module level — or uses `pytest.importorskip` — tests quietly vanish from collection (or only exist under certain extras). The count moving off 211 is the tripwire. Corollary: **the guard must install exactly the same extras and Python version as the main test job**, or the two jobs will legitimately disagree about the count.
- **Parametrization explosions.** Each parametrized case is its own collected item; a fixture change can add dozens of tests. The budget makes that a reviewed decision.
- **Documentation drift.** 211 becomes machine-checked instead of prose-only.

## Gaps in the observations

- **`.github/workflows/tests.yml` was never read** — we know it's the only workflow, but not its jobs, triggers, matrix, Python versions, or install method. Notably, the docs disagree with themselves: `CONTRIBUTING.md` says `pip install -e ".[test]"` + `pytest`, while `CLAUDE.md`'s Running Tests section says `uv run --extra test pytest tests/ -v`. Mirror whichever the workflow actually uses (if uv: `uv run --extra test pytest --collect-only -q`).
- **The actual current count is unverified.** 211 is a claim in `CLAUDE.md:89`. Run `pytest --collect-only -q` locally before wiring this in, or the guard is born red.
- **pytest is unpinned** in the `test` extra, so the summary-line format is whatever the latest pytest emits (stable across 6.x–8.x, but pinning would make parsing fully deterministic).

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole workflow and the integration point; read it to learn the install method (pip vs uv), extras, matrix, and whether a Postgres job (the `test-pg` extra hints at one) would collect a different count.
- [diff] `feature/mcp-proposal-tools` — This fetched branch likely adds MCP tool tests (`reasons-mcp = "reasons.mcp_server:main"` exists in pyproject but no `test_mcp.py` is listed in CLAUDE.md); it would be the first PR forced through the count-update protocol.
- [general] `collection-time-skip-behavior` — Whether any of the 13 test modules use `pytest.importorskip` for optional extras (psycopg, mcp, langchain), which would make the collected count environment-dependent.
- [general] `budget-ratchet-policy` — Decide how `EXPECTED_TEST_COUNT` and `TEST_COUNT_BUDGET` move when tests are deliberately added/removed, and whether divergence should ever downgrade to a warning.
- [file] `pyproject.toml` — `[tool.pytest.ini_options] testpaths = ["tests"]` defines the collection universe, and the unpinned `test` extra determines which pytest summary format you're parsing.

## Beliefs

- `declared-test-count-is-prose-only` — The 211 figure appears in exactly one tracked location (`CLAUDE.md:89`); no workflow, config, or script currently enforces it.
- `repo-budget-term-means-token-budget` — All "budget" references in `reasons/` (e.g., `reasons/compact.py:20`, `reasons/cluster.py:90`) are token or belief-selection limits, none are test-count limits.
- `testpaths-pins-collection-to-tests-dir` — `pyproject.toml`'s `[tool.pytest.ini_options] testpaths = ["tests"]` makes a bare `pytest --collect-only -q` deterministically collect only the tests/ package, with no path arguments.
- `budget-branch-unreachable-when-budget-gte-baseline` — With a hard equality gate at 211, the "exceeds budget" failure branch can only fire if `TEST_COUNT_BUDGET` is set below 211.
- `collection-error-exits-nonzero-with-partial-count` — On a collection error, pytest exits non-zero while still printing a partial "N tests collected, M errors" line, so the guard must check exit status before parsing any count.
