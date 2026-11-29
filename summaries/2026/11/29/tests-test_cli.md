---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# File: tests/test_cli.py

# `tests/test_cli.py`

## Purpose

This file is the **end-to-end integration test suite for the `reasons` command-line interface**, defined in `reasons/cli.py`. Rather than unit-testing command handler functions directly, every test invokes the real `main()` entry point against a real on-disk SQLite database in a pytest `tmp_path`. This means the suite validates not just individual handler logic but also:

- argument parsing / dispatcher wiring,
- global option handling (`--db`),
- stdout/stderr contracts,
- exit-code conventions (0 = success, 1 = error),
- cross-command workflows (e.g., `init` → `add` → `retract` → `show`, `export` → `import-json`, `propose-*` → `accept-proposal`).

It is the **broadest functional safety net** in the project: if a CLI dispatch table entry is missing, a flag is renamed, or a subsystem regresses, one of these ~70 test classes will fail.

## Key Components

### The two building blocks

**`db_path` fixture**
```python
@pytest.fixture
def db_path(tmp_path):
    return str(tmp_path / "test.db")
```
Gives each test a fresh, isolated SQLite path under pytest's `tmp_path`. Every test exercises the CLI against a real file — no in-memory or mock storage.

**`run_cli(*args, db_path=None)` helper**
```python
def run_cli(*args, db_path=None):
    argv = ["reasons"]
    if db_path:
        argv += ["--db", db_path]
    argv += list(args)
    stdout, stderr = StringIO(), StringIO()
    with patch.object(sys, "argv", argv), \
         patch.object(sys, "stdout", stdout), \
         patch.object(sys, "stderr", stderr):
        try:
            main()
        except SystemExit as e:
            return stdout.getvalue(), stderr.getvalue(), e.code
    return stdout.getvalue(), stderr.getvalue(), 0
```
Contract: returns a 3-tuple `(stdout_text, stderr_text, exit_code)`. It **catches `SystemExit`** so handlers that call `sys.exit(1)` are converted to a plain return value rather than terminating the test runner. **Global option placement is significant**: `--db` must come *before* the subcommand in `argv` (`reasons --db <path> <cmd>`), so this helper doubles as a test that `--db` is registered as a top-level option.

### Test classes (grouped by command family)

| Class | Command surface exercised |
|---|---|
| `TestInit` | `init`, `init --force` (refuses existing DB without `--force`) |
| `TestAdd` | `add`, `--sl`, `--access-tags`, multi-antecedent "Tip" hint |
| `TestAddJustification` / `TestAddJustificationCascade` | `add-justification`, cascade message on reactivation |
| `TestRetractAssert` | `retract` / `assert`, cascades, `--reason`, missing-node errors |
| `TestStatus` | `status`, `--all`, `--visible-to` (access-tag filtering) |
| `TestStats` | `stats`, `--json` (asserts keys `total`, `in_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count`) |
| `TestShow` | `show`, `SL(...)`, `Dependents:`, `Retract reason:`, `Source:`/`Hash:` |
| `TestExplain` / `TestExplainBranches` | `explain`, `antecedents:`, `failed:`, `unless:`, `violated unless:`, `--label` |
| `TestTrace` / `TestTraceAccessTags` | `trace`, `trace-access-tags`, `--format names-only` |
| `TestList` / `TestListNogoods` | `list`, `--premises`, `--status OUT`, `list-nogoods` |
| `TestSearchLookup` | `search`, `lookup` |
| `TestExport` | `export --output=-`, `export-markdown -o file` |
| `TestCompact` | `compact` |
| `TestChallenge` | `challenge` / `defend` (creates `challenge-<id>` node) |
| `TestNogood` / `TestListNogoods` | `nogood a b`, missing-node error |
| `TestMerge` / `TestSyncStatus` | `merge` strategies (`--dry-run`, `--strategy theirs`), `sync-status --json/--short` |
| `TestWhatIf` / `TestWhatIfEdgeCases` | `what-if retract|assert` (must NOT mutate DB: `"NOT modified"`) |
| `TestSupersede` | `supersede` with `new_id`, `--text`, `--id`, both/neither error cases |
| `TestCheckIntegrity` / `TestBackfillHashes` | Hash-tamper detection and backfill |
| `TestConvertToPremise` | Strips justifications and reports count |
| `TestPropagate` / `TestLog` | `propagate`, `log` |
| `TestRepos` | `add-repo`, `repos` |
| `TestImportExportJson` / `TestImportJsonWithNogoods` | Round-trip through `export --output=-` |
| `TestSummarize` | `summarize s "..." --over a,b` |
| `TestImportBeliefs` / `TestImportAgent` / `TestNamespaces` | Markdown belief-registry ingestion |
| `TestDeduplicate` / `TestDeduplicateSemantic` | `deduplicate`, `--auto`, `--accept`, `--semantic` (skipped without deps) |
| `TestCheckStale` / `TestHashSources` | Source hashing and stale detection |
| `TestDerive` / `TestAccept` | LLM-free derivation prompt + proposal acceptance |
| `TestProposalLifecycle` | Full propose → show → accept/reject/withdraw workflow |
| `TestNamesOnlyFormat` | `--format names-only` across `status`, `search`, `list`, `compact`, `trace`, `explain` |
| `TestNoCommand` | `--version`, exit code 1 with no command |

### Notable constants

```python
try:
    from reasons.cluster import HAS_CLUSTER_DEPS
except ImportError:
    HAS_CLUSTER_DEPS = False
```
Used with `@pytest.mark.skipif(not HAS_CLUSTER_DEPS, ...)` to skip `TestDeduplicateSemantic` when `sentence-transformers`/`scikit-learn` are absent.

## Patterns & Idioms

1. **Integration-over-unit**: no mocking of storage, CLI internals, or the network parser — only `sys.argv`/stdout/stderr are patched. This catches wiring regressions that unit tests miss.
2. **Output-string assertions**: most tests assert substrings in `stdout`/`stderr` (`"Added a [IN]"`, `"Went OUT"`, `"Access denied"`) rather than parsing. Human-readable formatting is effectively part of the contract.
3. **JSON-mode escape hatch**: when structured output matters (`stats --json`, `sync-status --json`), tests do `json.loads(out)` and assert on dict keys.
4. **Exit-code as the primary signal**: success paths assert `code == 0`, error paths `code == 1`. Several tests use this *as the only* assertion (e.g., `test_explain_missing`).
5. **Direct storage manipulation** to simulate corruption or pre-existing data:
   ```python
   from reasons.storage import Storage
   store = Storage(db_path); net = store.load()
   net.nodes["p1"].text = "Tampered"; store.save(net); store.close()
   ```
   Used by `TestCheckIntegrity::test_detects_mutation`, `TestBackfillHashes::test_backfill`, and `TestPropagateWithChanges::test_propagate_with_changes`.
6. **`monkeypatch.chdir(tmp_path)`** in source-file tests (`TestCheckStale`, `TestHashSources`, `TestShowSource`) so relative `--source` paths resolve.
7. **Mocked LLM**: `TestProposalLifecycle::test_propose_update_store`/`test_propose_update_no_store` patch `reasons.propose_update.invoke_model` — the only place an external call is mocked at the module level.
8. **Per-class fixture override**: `TestProposalLifecycle` redefines `db_path` to pre-populate a fixed graph (`a`, `b`, `derived-ab`) so proposal IDs are deterministic (`prop-a-retract-1`).
9. **Deterministic ID assumption**: proposal IDs follow `prop-<node>-<action>-<n>` — tests like `test_proposal_show` and `test_accept_proposal_retract` hardcode `prop-a-retract-1`. This is a fragile-but-intentional contract.

## Dependencies

**Imports**
- `json`, `sys`, `io.StringIO`, `unittest.mock.patch`, `pathlib.Path`, `re`
- `pytest` (fixtures, `mark.skipif`)
- `reasons.cli.main` — the only production symbol imported unconditionally
- Lazy imports of `reasons.storage.Storage` and `reasons.cluster.HAS_CLUSTER_DEPS` inside individual tests
- `reasons.propose_update.invoke_model` (patched only)

**Reverse dependency**: nothing imports this test file; it is a pytest leaf. It **depends on** the full `reasons.cli` command surface staying stable — command names, flag names, exit codes, and output substrings are all hardcoded here.

## Flow

`run_cli` is the control-flow hub for every test:

```
build argv ["reasons", "--db", <path>, *args]
   ↓
patch sys.argv / sys.stdout / sys.stderr
   ↓
main()  ── dispatches on argv[1] (after --db) → handler
   ↓
handler writes to stdout/stderr, may call sys.exit(N)
   ↓
try/except SystemExit → (code)
   ↓
return (stdout_text, stderr_text, code)
```

A representative lifecycle (e.g., `test_add_derived`):
1. `run_cli("init", db_path=db_path)` — creates the SQLite file, returns `(out, err, 0)`.
2. `run_cli("add", "a", "Premise A", db_path=db_path)` — inserts `a` as a premise (IN).
3. `run_cli("add", "b", "Derived B", "--sl", "a", db_path=db_path)` — inserts `b` with support link.
4. Test asserts `"Added b [IN]" in out`.

A multi-command workflow (e.g., `TestProposalLifecycle::test_end_to_end_supersede`):
```
propose-supersede a --text "Better A" --new-id a-v2 --proposer bee
   → proposals           (checks prop-a-supersede-1 present)
   → accept-proposal prop-a-supersede-1
   → show a              (asserts OUT)
   → show a-v2           (asserts "Better A")
```

## Invariants & Contracts Enforced

- **Global option ordering**: `--db <path>` must precede the subcommand (the helper hardcodes this).
- **One database per test**: tests never touch `~/.reasons` or any real store, thanks to `tmp_path`.
- **Exit code semantics**: 0 = success, 1 = recoverable domain error. No test expects 2+.
- **stdout vs stderr split**: success messages → stdout; `"Error"`, `"Access denied"`, `"not found"` → stderr (e.g., `test_show_access_denied` asserts on `err`).
- **`init` idempotency guard**: a second `init` on an existing DB **must fail with code 1** and mention `--force`.
- **`what-if` is non-destructive**: `test_what_if_retract` asserts `"NOT modified"` is printed — the simulation must not call `store.save`.
- **`merge --dry-run` does not persist**: `assert "Dry run" in out`.
- **`--json` output is parseable**: `json.loads(out)` is called with no try/except in those tests.
- **`--format names-only`** emits one bare identifier per line and suppresses headings (`"Beliefs:"`, `"Status"`, `"["`) in `status`, `search`, `list`, `compact`, `trace`, `explain`.
- **Access-tag filtering is strict**: `--visible-to hr` hides `finance`-tagged nodes from `show`, `explain`, `trace`, `trace-access-tags`, `status --all`.
- **`supersede` argument exclusivity**: passing both `new_id` and `--text` → error `"cannot specify both"`; passing neither → `"either new_id or --text is required"`.

## Error Handling

- **`SystemExit` is translated to exit code**: `run_cli` catches it. If `main()` returns normally, exit code 0 is assumed.
- **Handlers are expected to catch domain errors and call `sys.exit(1)`** rather than raise. Tests confirm this by asserting `code == 1` *and* that a human message appears in stderr (`"Error"`, `"Access denied"`, `"not found"`, `"cannot specify both"`, `"at least 2"`, `"either new_id or ..."`). A raw traceback would cause `main()` to raise and `run_cli` to re-raise (no `except Exception`), failing the test.
- **Some messages may land on either stream**: `test_merge_file_not_found` uses the lenient check `"not found" in err.lower() or "not found" in out.lower()`, and `test_accept_edgeCases::test_accept_with_skipped` checks `"SKIP" in err or "No valid" in out` — showing the suite tolerates a few output-channel choices while pinning the message content.
- **Skipped-dependency path**: `reasons.cluster.HAS_CLUSTER_DEPS` is guarded with `try/except ImportError` so the whole file collects even without the `deduplicate` lightweight stack installed.

## Topics to Explore

- [file] `reasons/cli.py` — The parser and dispatcher under test; the argument layout (`reason --db <path> <cmd>`) originates here.
- [function] `reasons/storage.py:Storage` — Used directly by `TestCheckIntegrity`, `TestBackfillHashes`, and `TestPropagateWithChanges` to simulate tampering.
- [file] `reasons/propose_update.py` — Its `invoke_model` symbol is the only LLM call mocked; understanding its return schema clarifies the `propose-update --store` tests.
- [function] `reasons/cluster.py:HAS_CLUSTER_DEPS` — Gates the semantic-dedup test class; explains why `TestDeduplicateSemantic` may be skipped.
- [general] `cli-exit-code-convention` — Every handler must catch domain errors and `sys.exit(1)` rather than raise; the test helper relies on this.

## Beliefs

- `run-cli-requires-db-before-subcommand` — The test helper prepends `--db <path>` before the subcommand, so `--db` must be a top-level option in `reasons.cli`.
- `run-cli-catches-systemexit` — `run_cli` catches `SystemExit` and returns `e.code`, so CLI handlers can signal errors via `sys.exit(1)`.
- `test-isolation-requires-tmp-path-db` — Every test uses a per-test SQLite file under `tmp_path`; no test touches a shared or user-home database.
- `cmd-exit-1-implies-error-message-on-stderr` — Error-path tests assert both `code == 1` and a diagnostic substring in stderr (`"Error"`, `"Access denied"`, `"not found"`, etc.).
- `proposal-ids-follow-prop-node-action-n` — Proposal IDs are deterministic (`prop-a-retract-1`, `prop-a-supersede-1`), which the proposal-lifecycle tests hardcode.
- `names-only-format-suppresses-headings` — `--format names-only` prints bare identifiers only; tests assert absence of `"Beliefs:"`, `"Status"`, or `[` markers.
