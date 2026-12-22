---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: If the suite is ever parallelized, `pytest_sessionstart`/`finish` fire per worker, and the root-hygiene diff becomes racy (one worker's artefact may be another's baseline). Worth verifying before enabling `-n auto`.

# Why `-n auto` breaks the root-hygiene check

## TL;DR

`tests/conftest.py` enforces "tests must not leak files into the repo root" by diffing two `os.listdir` snapshots: a baseline taken in `pytest_sessionstart` (lines 26–27, 1-indexed) and a checkpoint in `pytest_sessionfinish` (lines 30–41). Both the baseline and the enforcement are **per-process state** (`session.config._root_entries_before`, `session.exitstatus`), but the thing being measured — the repo root — is **one shared filesystem directory**. Under pytest-xdist, every worker is a separate pytest process running its own session, so these hooks fire once per process instead of once per run. You get N unrelated baseline/checkpoint intervals racing over a single directory, and the exit-status enforcement may never reach the final exit code. Today the risk is exactly zero — xdist appears nowhere in this repo — but it's a landmine for whoever adds `-n auto`.

## How the check works serially

- Lines 13–15 state the invariant as a comment: tests write only to their temp directories; the run fails if the repository root gains entries; tool artefacts are exempt.
- `_REPO_ROOT` (line 16) is derived from the conftest's own `__file__` — so the monitored directory is **cwd-independent** (confirmed: no `chdir`/`getcwd` anywhere in the suite).
- `_TOOL_ARTEFACTS` (lines 17–18) plus the `.coverage.` prefix filter (line 23) exempt tool-generated files.
- `_root_entries()` (lines 21–23) is a plain `os.listdir` snapshot.
- `pytest_sessionstart` (line 26) stores the snapshot on `session.config._root_entries_before` (line 27).
- `pytest_sessionfinish` (line 30) computes `sorted(_root_entries() - before)` (line 34), prints a red line via the `terminalreporter` (lines 36–40), and sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` (line 41).

This is sound in a single process because three invariants hold:

1. **One interval** — `sessionstart` strictly precedes every test; `sessionfinish` strictly follows all teardown. The diff spans the entire activity window.
2. **One baseline owner** — the snapshot lives on the one `Config`, in the one process doing the diff.
3. **One exit-status authority** — the process mutating `session.exitstatus` is the process that determines the exit code.

Note the semantics: it's a two-point sample, not a monitor. A test that creates `./oops.txt` and deletes it mid-test is invisible *even serially*.

## What `-n auto` changes

pytest-xdist doesn't parallelize within a session; it spawns N **worker processes**, each a complete independent pytest run (own collection, own `Config`, own `Session`), plus a **controller** that distributes tests and aggregates results. Every worker imports `tests/conftest.py`, so every worker executes both hooks itself; the controller also runs its own session and these hooks (via pytest's standard `wrap_session` flow). The "once per run" assumption collapses to "once per process."

Re-examining the invariants:

1. **N+1 intervals, one shared directory.** The baseline is process-local (line 27), but `_root_entries()` reads the same shared `_REPO_ROOT`. There is no ordering between worker A's baseline instant and worker B's checkpoint instants — no happens-before edge exists.
2. **Baselines get poisoned.** Anything already in the root when a worker snapshots is invisible to that worker forever. A slowly-starting worker (still importing/collecting while others run tests) absorbs another worker's artefact into its baseline.
3. **Exit status is controller-owned.** A worker's `session.exitstatus` mutation (line 41) is local to that worker; xdist derives the final exit code from the test reports workers relay, not from their session exit statuses.

## The concrete failure modes

- **False negative (the headline race).** gw0's test leaks `debug/`. gw2 snapshots afterwards → `debug/` ∈ gw2's baseline → gw2's diff at line 34 never flags it. The culprit worker still catches it (its baseline predates its own test), but *coverage becomes scheduling-dependent* instead of total.
- **False positive (cross-worker visibility).** gw1 finishes its allocation while gw2's test is mid-flight. gw1's finish diff runs against the root *right now*, so a file gw2 created — even one gw2 deletes a millisecond later in teardown — appears as "tests left new entries" for gw1. Serially this is impossible: the single checkpoint follows *all* teardown. The check's meaning shifts from "what leaked by the end" to "what exists at any of N+1 sampling instants" — transient root writes become intermittent, order-dependent failures. Textbook flaky CI.
- **Enforcement may be lost.** Line 41 is the *only* programmatic failure signal — no test report, no raised error, nothing that flows through xdist's result channel. The red message can print from a worker while the overall run exits 0. Whether the *controller's* invocation of this hook provides a reliable last line of defense (its baseline pre-dating worker spawn, its `sessionfinish` following all teardown) — and whether its `session.exitstatus` mutation survives xdist's own sessionfinish handling — is precisely what needs verifying against the actual xdist version. The observations cannot answer this: xdist isn't in the repo at all.
- **Noise and misattribution.** Multiple processes may print the message via their own `terminalreporter` (lines 36–40); the reporting process may not be the culprit.
- **Silent no-op.** Lines 31–33: if `sessionstart` never ran in some process, `before is None` and the check quietly returns — indistinguishable from a clean run.

## Current exposure is zero — this is latent

The observations confirm:

- No `xdist`/`numprocesses`/`worker`/`gw\d` references anywhere (`check_for_xdist_references`: 0 matches).
- pytest-xdist is absent from every extra in `pyproject.toml` (lines 14–24; `test` at line 15 is just `pytest`, `pytest-cov`, `pyyaml`).
- `[tool.pytest.ini_options]` (lines 33–34) contains only `testpaths = ["tests"]` — there's no `addopts` where a hidden `-n` could even live.
- No other code references these hooks or duplicates the check (`locate_session_hooks`, `locate_root_hygiene_logic`: 0 matches) — single enforcement point.

So the tripwire fires the day someone adds pytest-xdist and `-n auto`, most plausibly in the CI command or via `addopts` at `pyproject.toml` line 33. One detail suggesting partial anticipation of parallel tooling: line 23's `.coverage.` prefix exemption is exactly the shape of coverage.py's *parallel* data files (`.coverage.<host>.<pid>.<rand>`), which only appear in numbers when `--cov` runs across multiple processes. The session hooks got no such treatment.

## What verifying and fixing looks like

1. **Confirm the topology empirically**: run with `-n 2` and log `hasattr(config, "workerinput")` (set only in workers) in both hooks.
2. **Confirm exit-status propagation**: add a deliberately leaking test, run `-n 2`, check the *exit code*, not the terminal output.
3. **Minimal fix — controller-only check**: early-return in both hooks unless the config is the controller (`not hasattr(session.config, "workerinput")`). The controller's `sessionstart` precedes worker spawn and its `sessionfinish` follows all worker teardown, restoring single-interval semantics (subject to point 2, and to hook-ordering nuances with xdist's own `pytest_sessionstart` implementation).
4. **Alternative — explicit reconciliation**: workers write their diffs into xdist's `workeroutput`; a controller-side `pytest_terminal_summary` aggregates and fails.
5. **Or move it out of pytest**: a post-suite `git status --porcelain` CI step is atomic by construction and immune to pytest's session model.

## What the observations don't cover

- **The actual test invocation.** `check_ci_test_invocation` matched nothing, so whatever runs the suite (Makefile, workflow, tox) is outside the searched scope — yet that command line is exactly where `-n auto` would appear.
- **Whether any test touches the repo root today.** Only conftest was read; the suite presumably passes serially (no persistent leaks), but transient writes can't be ruled out.
- **xdist version behavior.** My claims about controller/worker hook execution and exit-status aggregation come from pytest/xdist architecture, not from anything in this repo — they're hypotheses to verify, which is precisely the topic's point.

## Topics to Explore

- [function] `tests/conftest.py:pytest_sessionstart` — Where the per-process baseline is written (line 27); the natural insertion point for a controller-only guard (`not hasattr(session.config, "workerinput")`) before enabling `-n auto`.
- [function] `tests/conftest.py:pytest_sessionfinish` — The diff and enforcement path (lines 30–41); verify whether the `session.exitstatus` mutation at line 41 reaches the controller's final exit code under pytest-xdist.
- [file] `pyproject.toml` — `[tool.pytest.ini_options]` (lines 33–34) is the most likely landing spot for `addopts = "-n auto"`, and the extras (lines 14–24) would need pytest-xdist added; review both in any parallelization change.
- [repo] CI/test invocation — `check_ci_test_invocation` found no `pytest` matches in scope, so the command that actually runs the suite is unknown; that's where `-n auto` would be introduced and where the hazard first materializes.
- [general] `xdist-controller-vs-worker-hooks` — How pytest-xdist executes session hooks in the controller versus workers, the `config.workerinput` idiom, and how the final exit status is aggregated from relayed test reports.

## Beliefs

- `root-hygiene-baseline-is-process-local` — The baseline lives on `session.config._root_entries_before` (tests/conftest.py:27), one per pytest process, with no sharing, locking, or coordination between processes.
- `root-hygiene-enforcement-is-exitstatus-only` — Detection's only programmatic failure signal is `session.exitstatus = pytest.ExitCode.TESTS_FAILED` (tests/conftest.py:41); no test report is produced, so under pytest-xdist a worker-side detection cannot by itself fail the overall run.
- `root-hygiene-requires-serial-session-semantics` — The check is correct only when `pytest_sessionstart` precedes and `pytest_sessionfinish` follows all test activity in a single process; pytest-xdist breaks both orderings by giving every worker its own session.
- `suite-has-no-parallelism-today` — pytest-xdist is neither a declared dependency (no extra in pyproject.toml lines 14–24) nor a configured option (`[tool.pytest.ini_options]` at line 33 contains only `testpaths`), so the check's serial assumptions currently hold.
- `root-hygiene-monitors-cwd-independent-path` — `_REPO_ROOT` derives from the conftest's `__file__` (tests/conftest.py:16) and nothing in the suite calls `chdir`/`getcwd`, so controller and workers all monitor the identical directory; the parallelism hazard is purely temporal, not spatial.
