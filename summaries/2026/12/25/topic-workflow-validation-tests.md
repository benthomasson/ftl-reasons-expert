---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Since none were found, consider adding linting or tests that assert expected triggers and filters.

## What the statement is claiming

This sentence closes out an audit that asked a specific question: **does anything in this repo — a lint rule, a CI check, or a test — pin down the pubsub event contract, i.e. (a) which operations *trigger* event publication, and (b) how published events are *filtered* to subscribers?** The observations are the search for an answer, and every avenue came back empty. So the recommendation is really saying: *this contract currently exists only as prose in the `reasons/pubsub.py` docstrings, and nothing executable will fail if it silently drifts.*

## The unguarded contract

Both halves are documented in `reasons/pubsub.py`:

**Triggers.** The module docstring promises that subscribers "receive batched events after each `_with_network` write transaction completes (after save)" and that "events are never emitted for intermediate cascade states." The `ChangeEvent` docstring (line 24) adds a deliberate limitation: the hook "sees before/after snapshots, not which operation triggered the change," so `cause` and `cascade_root` are never attached. The expected trigger contract is therefore: *every truth-value-changing write produces exactly one batch, containing what changed but never why, and never mid-cascade.*

**Filters.** The only routing dimension is `db_path` on `subscribe()`: "If provided, only receive events for this database. If None, receive events from all databases." `publish()` then dispatches each batch to the union of global subscribers (`_subscribers[None]`) and subscribers registered for that specific path, swallowing per-subscriber exceptions via `logger.exception`.

These are load-bearing guarantees — pubsub is the integration surface that the MCP server and CLI sit above, and external consumers destructure `ChangeEvent` and rely on batch timing. Today they're enforced purely by convention.

## Evidence that none exist

**The greps: the words are everywhere, the assertions are nowhere.** The "trigger" search (11 matches) found only prose: backtracking docstrings in `reasons/api.py:6279` and `reasons/mcp_server.py:224/:426`, plus seven test names/comments describing cascades (`tests/test_dangling_dependents.py:78/188/198`, `tests/test_network.py:452`, etc.). The single pubsub hit — `reasons/pubsub.py:24` — documents the *absence* of trigger information rather than asserting anything. The "filter" search (182 matches) is dominated by unrelated, overloaded uses: `reasons/derive.py:157` (`_filter_by_topic`) and `:439` (`max_depth_filter`), `reasons/cli.py:459` (`status_filter`) and `:1372` (`_parse_tag_filters`), "optional filters" docstrings in `reasons/mcp_server.py:104/:451`, `reasons/repair.py:162`, `reasons/contradictions.py:75`. This overloading is itself an argument for the recommendation: grep is an unreliable guard for the pubsub contract, so the contract needs executable assertions.

**The tests: behavior covered, contract not pinned.** `tests/test_pubsub.py` (347 lines, first 200 read) covers diff logic (`TestComputeChanges`), registry mechanics including db-scoped delivery (`test_db_scoped_subscriber`) and exception isolation (`test_subscriber_exception_logged`), and three API emission paths (`test_add_node_emits_event`, `test_retract_cascade_emits_events`, `test_assert_emits_events`). Nothing asserts:

- the **negative** half of the schema — that `cause`/`cascade_root`/trigger fields are absent, which is the docstring's central claim;
- the **batching** guarantee — `test_retract_cascade_emits_events` collapses events into a set of node IDs, so it would still pass if delivery fragmented into multiple batches or duplicated;
- the **union** dispatch in `publish()` (a global and a db-scoped subscriber receiving the same batch simultaneously);
- that **read operations emit nothing**;
- trigger behavior of the other write paths the greps surfaced (`add_nogood` at `reasons/api.py:6279`, `challenge` and `add_justification` per `tests/test_dangling_dependents.py:188/:198`, the MCP accept flow at `reasons/mcp_server.py:426`).

**The tooling: nothing to enforce with.** `pyproject.toml` contains no lint configuration of any kind — no `[tool.ruff]`, `[tool.flake8]`, `[tool.mypy]`, no pre-commit section; the `test` extra is just `pytest`, `pytest-cov`, `pyyaml`, and the only tool block is `[tool.pytest.ini_options]` with `testpaths = ["tests"]`. `.github/workflows/` holds exactly one file, `tests.yml`, whose contents weren't read — so at best CI runs pytest; there is no configured linter to carry a custom contract rule.

## What "adding linting or tests" would concretely mean

Because the docstrings already define the *expected* behavior, these tests are transcription, not design work. The highest-value additions to `tests/test_pubsub.py` (the autouse `cleanup_subscribers` fixture already handles teardown):

```python
def test_change_event_schema_is_pinned():
    assert set(ChangeEvent.__dataclass_fields__) == {
        "type", "node_id", "old_truth_value", "new_truth_value", "db_path"}
    assert ChangeEvent.__dataclass_params__.frozen  # no cause/trigger field, ever

def test_cascade_emits_exactly_one_batch(self, tmp_path):
    ...
    batches = []
    subscribe(batches.append)
    api.retract_node("a", db_path=db)
    assert len(batches) == 1  # pins "never emitted for intermediate cascade states"
```

Plus: a union-dispatch test (one global + one db-scoped subscriber both receive the same batch), a negative test (read-only calls produce zero events), and a trigger matrix over the write APIs (`add_node`, `retract_node`, `assert_node`, `add_justification`, `challenge`, `add_nogood`). On the linting side: add `[tool.ruff]` and `[tool.mypy]` to `pyproject.toml` and wire them into `tests.yml`; optionally an import-linter rule enforcing that `reasons/pubsub.py` stays a leaf module — it currently imports only `logging`, `dataclasses`, and `typing`, and keeping it dependency-free is an architectural invariant worth locking down.

## What the observations can't rule out

- The contents of `.github/workflows/tests.yml` were never read; a workflow could invoke a linter with defaults even without pyproject config.
- Only lines 1–200 of 347 in `tests/test_pubsub.py` were read — contract tests could exist below `test_assert_emits_events`.
- `reasons/api.py`'s `_with_network` (the actual `publish()` call site) wasn't read, so the full trigger surface can't be enumerated from source.
- Standalone lint configs (`.flake8`, `.ruff.toml`, `.pre-commit-config.yaml`) weren't checked; only `pyproject.toml` was.
- The antecedent of "since none were found" isn't in the observations; the pubsub-centric reading is inferred from the fact that every other check centers on pubsub.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow; its unread contents determine whether any lint step already runs and where new gates would be added.
- [function] `reasons/api.py:_with_network` — The write-transaction hook that captures before/after snapshots and calls `publish()`; reading it enumerates every operation that can trigger events.
- [file] `tests/test_pubsub.py` — Lines 200–347 were not read; the remaining tests may already cover contract details the grep-based search would miss.
- [general] `lint-tooling-setup` — The repo has zero lint configuration in pyproject.toml; evaluating ruff/mypy/import-linter additions defines what "adding linting" would concretely mean.
- [function] `reasons/api.py:add_nogood` — A known trigger of dependency-directed backtracking (referenced at line 6279) whose pubsub emission behavior is entirely untested.

## Beliefs

- `changeevent-has-no-cause-field` — `ChangeEvent` exposes exactly {type, node_id, old_truth_value, new_truth_value, db_path}; cause and cascade_root are deliberately absent because the `_with_network` hook only sees before/after snapshots.
- `db-path-filters-subscriber-delivery` — A subscriber registered with `db_path="x.db"` only receives events published for that database, while `db_path=None` receives events from all databases.
- `publish-merges-global-and-db-subscribers` — `publish()` delivers each event batch to the union of global subscribers and db-scoped subscribers, and one subscriber raising an exception never blocks delivery to the others.
- `write-transaction-batches-events` — Truth-value change events are emitted exactly once, after the enclosing `_with_network` write transaction saves; intermediate cascade states never produce events.
- `pyproject-contains-no-lint-config` — `pyproject.toml` configures only `[tool.pytest.ini_options]`, and no optional dependency group includes a linter, so no lint tooling currently guards the pubsub contract.
