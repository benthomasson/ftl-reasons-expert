---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_cli.py

# `tests/test_cli.py` — CLI Integration Test Suite

## Purpose

This is the **end-to-end test suite for the `reasons` command-line interface**. It exercises every subcommand exposed by `reasons/cli.py` through the real `main()` entry point, capturing stdout/stderr and exit codes just as a shell would. Unlike unit tests (e.g. `test_storage.py`, `test_api.py`) that call library functions directly, these tests assert on the *observable CLI contract*: what text is printed, what exit code is returned, and how the persistent database on disk is affected.

It also owns the reusable `run_cli()` test helper — the same helper is imported by `tests/test_check_stale_pinned_lines.py` and `tests/test_lookup_id_and_hidden_out.py`.

---

## Key Components

### Fixture: `db_path(tmp_path)`
```python
@pytest.fixture
def db_path(tmp_path):
    return str(tmp_path / "test.db")
```
Returns a fresh SQLite path per test. Isolation is guaranteed because `tmp_path` is pytest's per-test temporary directory.

### Helper: `run_cli(*args, db_path=None)`
The central harness. Contract:

| Aspect | Behavior |
|---|---|
| Input | CLI args (positional strings), optional `db_path` |
| Argument construction | `["reasons"] + (["--db", db_path] if db_path else []) + list(args)` |
| Side effects | Patches `sys.argv`, `sys.stdout`, `sys.stderr` in context |
| Returns | `(stdout_text, stderr_text, exit_code:int)` |
| Exit handling | Catches `SystemExit`; uses `e.code` (or 0 if `main()` returns normally) |

This is why every test can be written as:
```python
out, err, code = run_cli("add", "a", "A", db_path=db_path)
```

### Helper: `HAS_CLUSTER_DEPS` (dynamic import guard)
```python
try:
    from reasons.cluster import HAS_CLUSTER_DEPS
except ImportError:
    HAS_CLUSTER_DEPS = False
```
Gate used by `@pytest.mark.skipif(not HAS_CLUSTER_DEPS, ...)` on `TestDeduplicateSemantic`, so transformer-based dedup tests skip cleanly when `sentence-transformers` / `scikit-learn` aren't installed. This import is placed mid-file (just before the semantic test class), not at the top — it's intentionally deferred so the rest of the suite runs without optional deps.

### Test classes (one per subcommand area)

Roughly 45 `Test*` classes. They can be grouped by role:

| Group | Classes |
|---|---|
| **Initialization / identity** | `TestInit`, `TestNoCommand` |
| **Belief CRUD** | `TestAdd`, `TestAddJustification`, `TestRetractAssert`, `TestSupersede`, `TestConvertToPremise`, `TestSummarize`, `TestAssertMissing`, `TestAddJustificationCascade` |
| **Introspection** | `TestShow`, `TestExplain`, `TestTrace`, `TestTraceAccessTags`, `TestStatus`, `TestStats`, `TestList`, `TestSearchLookup`, `TestListNogoods`, `TestLog`, `TestLogWithEntries`, `TestRepos`, `TestNamespaces` |
| **Truth / inference** | `TestNogood`, `TestChallenge`, `TestPropagate`, `TestPropagateWithChanges`, `TestWhatIf`, `TestWhatIfEdgeCases` |
| **Sync / import / export** | `TestExport`, `TestMerge`, `TestSyncStatus`, `TestImportExportJson`, `TestImportBeliefs`, `TestImportBeliefsEdgeCases`, `TestImportAgent`, `TestImportAgentEdgeCases`, `TestImportJsonWithNogoods`, `TestBackfillHashes` |
| **Consistency / hashing** | `TestCheckIntegrity`, `TestCheckStale`, `TestHashSources`, `TestShowSource` |
| **Dedup / derive / accept** | `TestCompact`, `TestDeduplicate`, `TestDeduplicateSemantic`, `TestDeduplicateAcceptPlan`, `TestDerive`, `TestAccept`, `TestAcceptEdgeCases` |
| **Governance / proposals** | `TestProposalLifecycle` |
| **Access control** | `test_show_access_denied`, `test_explain_access_denied`, `test_trace_access_denied`, `test_trace_access_tags_denied`, `TestStatus.test_status_visible_to` |
| **Output formatting** | `TestNamesOnlyFormat` |

The `TestNamesOnlyFormat` class is especially useful as a contract specification: it pins that `status`, `search`, `list`, `compact`, `trace`, and `explain` all support `--format names-only`, emitting one bare node ID per line and *no* headers/brackets.

---

## Patterns

1. **Arrange-Act-Assert per method**, but Arrange is itself often a sequence of `run_cli(...)` calls (e.g. `TestRetractAssert.test_retract_cascade` adds two nodes, then retracts the root, then asserts cascade output). This makes each test slightly stateful but readable as a user session.
2. **Test-class-per-subcommand** — the class name maps 1:1 to a CLI verb. Adding a new subcommand means adding a new class.
3. **Fake-runner helper** (`run_cli`) instead of `click.testing.CliRunner` — because CLI is invoked via `main()`, not Click.
4. **Filesystem sandboxing via `tmp_path` and `monkeypatch.chdir`** — needed by commands that create plan/report files in CWD (`deduplicate`, `derive`, `hash-sources`, `check-stale`).
5. **Direct `Storage` manipulation to simulate tampering/out-of-band state** — see `TestCheckIntegrity.test_detects_mutation`, `TestPropagateWithChanges.test_propagate_with_changes`, `TestBackfillHashes.test_backfill`. These bypass the CLI to force states that a well-behaved CLI would never produce (e.g. setting `truth_value = "OUT"` without propagation).
6. **`mock.patch` on specific call sites** for LLM-backed commands — e.g. `patch("reasons.propose_update.invoke_model", return_value=mock_response)` in `TestProposalLifecycle.test_propose_update_store`.
7. **Roundtrip tests** for import/export — `TestImportExportJson`, `TestImportJsonWithNogoods` export → write file → init fresh DB → import → assert content.
8. **Skipif for optional deps** — `TestDeduplicateSemantic` skipped unless `HAS_CLUSTER_DEPS`.
9. **`pytest.fixture` inside a test class** — `TestProposalLifecycle.db_path` shadows the module-level fixture to seed three nodes (`a`, `b`, `derived-ab`) before every test in that class. Good use of class-scoped setup.

---

## Dependencies

### Imports (in-file)
- `json`, `sys`, `io.StringIO`, `unittest.mock.patch`, `pytest` — stdlib + test framework
- `reasons.cli.main` — the **subject under test**
- `reasons.storage.Storage` — imported piecemeal inside tests to bypass the CLI
- `reasons.cluster.HAS_CLUSTER_DEPS` — deferred, guarded import
- `pathlib.Path` — imported inside tests (not top-level; stylistic inconsistency worth noting)
- `re` — inside `TestProposalLifecycle.test_accept_nogood` to extract a proposal ID from prose
- `json` re-imported several times inside individual tests (redundant but harmless)

### Imported by
- `tests/test_check_stale_pinned_lines.py`
- `tests/test_lookup_id_and_hidden_out.py`

Those files import `run_cli` (and likely `db_path`) from this module, meaning **changing `run_cli`'s signature is a cross-file breaking change**. Treat it as public surface.

### Runtime deps of the CLI under test
Every command exercised here depends on: `reasons.storage` (SQLite), `reasons.network` (inference), `reasons.merkle` (hashing / integrity), `reasons.propose_update` (LLM-backed proposal drafts), and `reasons.cluster` (dedup). This file does not import those directly — it relies on the CLI wiring them together.

---

## Flow

`run_cli(*args, db_path=…)`:

```
build argv = ["reasons"] [+ "--db", path] + args
    │
    ▼
patch sys.argv / sys.stdout / sys.stderr   ← capture output
    │
    ▼
try:   main()           → argparse → dispatch → handler → DB mutation → print
except SystemExit as e: return (out, err, e.code)
else:                   return (out, err, 0)
```

A representative test — `TestRetractAssert.test_retract_cascade` — reads as a stateful script:

1. `init` → creates SQLite schema
2. `add a A` → inserts premise, prints `"Added a [IN]"` to stdout
3. `add b B --sl a` → inserts derived node, prints `"Added b [IN]"`
4. `retract a` → flips truth values *and propagates*; prints `"Went OUT"` with the cascaded list
5. Assert on the tuple's exit code and text.

Because every step goes through `main()` (argparse dispatch, real network propagation, real SQLite persistence), **these tests exercise the whole vertical stack, not mocks of it**.

---

## Invariants Enforced by These Tests

- **Exit codes**: `0` = success, `1` = user-facing error, `--version` and `NoCommand` follow the same rule (`test_no_command_prints_help` expects `code == 1`). Every `test_*_missing`, `test_*_not_found`, `test_*_denied`, and `test_*_error` asserts `code == 1`.
- **Stream separation**: success messages (`"Added a [IN]"`, `"Initialized"`, `"Went OUT"`, `"Superseded …"`) go to **stdout**; errors (`"Error"`, `"not found"`, `"Access denied"`, `"--force"`, `"cannot specify both"`, `"either new_id or --text is required"`, `"at least 2"`) go to **stderr**. Any handler that prints errors to stdout would break these.
- **Initialization order**: every test calls `init` before `add`/`retract`/etc. Implicitly, the CLI is expected to *fail* on an un-initialized DB (not tested here, but a natural neighboring check).
- **`init` idempotency guard**: second `init` requires `--force`, verified by `test_init_refuses_existing` + `test_init_force`.
- **JSON output shape**: `--json` on `stats` must contain exactly `total`, `in_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count`; `sync-status --json` must contain `in_sync`, `counts.new`, `new_in_db`. These key names are effectively part of the public API.
- **`--format names-only` contract**: bare node IDs, one per line, no headers, no `[+]` / `[-]` markers (`assert "Beliefs:" not in out`, `assert "[" not in out`). Applies uniformly to six different commands.
- **Mutual exclusivity**: `supersede` rejects passing both `--text` and a new ID (`cannot specify both`), and rejects passing neither (`either new_id or --text is required`).
- **Cascade notes**: `add-justification` on an OUT node with a valid SL must emit `"Cascade"` when it revives downstream; `retract` on a node with multi-antecedent dependents may emit a `Note:` with `reasons add-justification` restoration hint (`TestRetractRestorationHints` guards this defensively with `if "Note:" in out` — so the note is **optional** in the contract).
- **Merge strategies**: `--strategy theirs` must print `"Kept theirs: N"`, and `--dry-run` must include `"Dry run"` *and* `"Added N"` (i.e. dry run reports what would be added without persisting).
- **Proposal lifecycle**: a proposal ID has the stable pattern `prop-<node>-<action>-<n>` (e.g. `prop-a-retract-1`, `prop-a-supersede-1`, `prop-new-c-add-1`); retraction proposals are found via `proposals`, applied via `accept-proposal`, and blocked from re-application when the underlying node drifts (`test_accept_stale_drift` asserts `"STALE"`).

---

## Error Handling

Three distinct modes coexist in this file, and a maintainer should not confuse them:

1. **CLI error path (most tests)** — the handler raises or returns an error, the top-level wrapper converts it to `sys.exit(1)` with a message on stderr. `run_cli` catches `SystemExit` and hands the code back. Assertions are on `err` content and `code == 1`.
2. **Library-level exceptions not raised by the CLI** — for example, `test_import_beliefs_file_not_found` expects the CLI to itself print `"Error"` (not to leak a `FileNotFoundError` traceback as the unpatched `sys.stderr`). Because `sys.stderr` is a `StringIO`, any uncaught exception would still surface as a traceback in the captured text — asserting on `"Error" in err` is how that is prevented.
3. **Deliberate corruption for integrity tests** — `TestCheckIntegrity.test_detects_mutation` mutates `net.nodes["p1"].text` behind the storage API's back, then expects `check-integrity` to exit `1` and name the affected node. Similarly `TestPropagateWithChanges` directly sets `truth_value = "OUT"` and expects `propagate` to print `"Updated:"`.

`run_cli` itself **swallows nothing** — it only intercepts `SystemExit` so that the test process doesn't abort. Any other exception from `main()` propagates and fails the test with a traceback, which is the desired behavior for surfacing handler bugs.

---

## Notes for Maintainers

- **`db_path` fixture shadowing in `TestProposalLifecycle`** — the class defines its own `db_path` that *also runs setup commands*. Adding a new test to that class gets three pre-seeded nodes for free; do not assume an empty DB.
- **Redundant `import json` / `from pathlib import Path` inside individual tests** — tidy-up opportunities, not bugs.
- **`TestDeduplicate.test_deduplicate_auto`** only asserts `code == 0`; the two similar premises may or may not cluster depending on the embedding backend. Don't tighten it without first checking `HAS_CLUSTER_DEPS` behavior.
- **`run_cli` has no `input` parameter** — any command that would read `stdin` cannot be tested through this helper as-is.

---

## Topics to Explore

- [file] `reasons/cli.py` — The module under test; defines `main()` and the argparse dispatch that `run_cli` invokes.
- [function] `reasons/cli.py:main` — The single entry point; its argparse wiring determines every CLI contract asserted here.
- [file] `reasons/storage.py` — Used directly in integrity/propagate tests to bypass the CLI and simulate tampering.
- [general] `names-only-format-contract` — The `--format names-only` convention pinned by `TestNamesOnlyFormat`; worth checking every subcommand honors it uniformly.
- [file] `reasons/propose_update.py` — Backs the `propose-update` subcommand; its `invoke_model` call is the patch point in `TestProposalLifecycle`.

---

## Beliefs

- `run-cli-returns-tuple` — `run_cli()` returns `(stdout, stderr, exit_code:int)` and defaults `exit_code` to `0` when `main()` does not raise `SystemExit`.
- `run-cli-catches-systemexit` — Only `SystemExit` is intercepted; any other exception propagates and fails the test.
- `success-python-goes-to-stdout-errors-to-stderr` — Handlers are expected to route success text to stdout and error text (including `"Error"`, `"not found"`, `"Access denied"`) to stderr.
- `exit-code-is-success-error-via-main` — Exit code `0` means success and `1` means user-facing failure across every subcommand.
- `init-requires-force-for-reinit` — Re-running `init` on an existing DB exits `1` and mentions `--force`, which overrides.
- `validation-guards-supersede-supersede-arguments` — `supersede` rejects both `--text` and a positional new ID together, and requires exactly one of them.
- `json-output-shapes-are-stable-api` — `stats --json` and `sync-status --json` key sets are asserted literally and thus frozen as part of the CLI's public contract.
- `has-cluster-deps-gates-semantic-tests` — `TestDeduplicateSemantic` is skipped unless `reasons.cluster.HAS_CLUSTER_DEPS` is true.
- `run-cli-is-imported-by-other-tests` — Modifying `run_cli`'s signature affects `tests/test_check_stale_pinned_lines.py` and `tests/test_lookup_id_and_hidden_out.py`.
