---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Function: TestRoundTrip in tests/test_storage.py

# `TestRoundTrip`

`TestRoundTrip` is a pytest test class (no `__init__`, no `setup_method`) whose methods all follow the same pattern: build a `Network`, `save()` it via `Storage`, reload via `load()`, and assert that observable state survived. Its class docstring — *"Save and load preserves network state"* — is essentially the spec it enforces: it is a **round-trip test suite for the SQLite persistence layer**, not production logic.

## 1. Purpose

The class exists to prove that `Storage.save(net) → Storage.load()` yields a `Network` that:

1. has the same user-visible state (nodes, truth values, justifications, metadata, nogoods, log), and
2. is a **functioning** network — not just a data snapshot (see `test_propagation_works_after_load`).

Each test method isolates one fidelity concern. `Storage` is exercised as a black box through `Network`; the class implicitly documents the contract that any consumer of `Storage` (or any refactor of the schema) must keep compatible.

## 2. Contract

**Preconditions (per method)**

- The `db_path` fixture (module-level, backed by pytest's `tmp_path`) yields a `pathlib.Path` whose parent directory already exists. Every test starts with an empty DB file that may not yet exist; the first `Storage.save()` is responsible for creating/initializing it.
- The `Network` API (`add_node`, `add_nogood`, `retract`, `assert_node`, `.nodes`, `.nogoods`, `.log`) exists and behaves as a truth-maintenance (TMS-style) network. `Justification` is importable from `reasons`.

**Postconditions (asserted by the suite)**

- Empty network → loaded network has `nodes == {}` and `nogoods == []` (no staleness).
- Premise nodes round-trip `text` and `truth_value == "IN"`.
- Derived nodes round-trip `justifications` as live objects (`type`, `antecedents`, `label`).
- `Node.dependents` is **rebuilt on load**, not persisted:
  `"b" in loaded.nodes["a"].dependents`.
- Retracted (`OUT`) truth values survive the round trip even when the premise is retracted — i.e. `load()` does not re-run propagation from scratch to reset them to `IN`.
- `nogoods` round-trip and preserve list order (`["a", "d"]`, not a set).
- `log` entries persist; at least one has `e["action"] == "add"`.
- `source`, `source_hash`, and `metadata` (dict) round-trip.
- A loaded network is fully operational: `loaded.retract("a")` cascades `b → OUT`; `loaded.assert_node("a")` restores `b → IN`.
- `save()` is **replace** semantics: saving an updated network twice yields one loaded network containing the union of nodes (`{"a", "b"}`), not duplicates.

**Invariants assumed but not enforced by the type system**

- `truth_value` is the string `"IN"` or `"OUT"` (not an enum).
- `Justification.type` is a string such as `"SL"`.
- `metadata` is JSON-serializable (the test only uses `{"confidence": 0.9}`).
- The log is a list of dicts with at least an `"action"` key.
- `Storage.save()` reads the **current** state of `net` each call (confirmed by `test_save_overwrites`, which mutates `net` between saves).
- `Storage.load()` returns a **fresh** `Network` — the tests never compare identity between `net` and `loaded`, but the fact that `loaded.retract("a")` changes `loaded` without touching `net` implies independence (though no test asserts that mutating `net` after save does *not* affect `loaded`).

## 3. Parameters

Each test method takes a single argument `db_path`:

- **`db_path: pathlib.Path`** — a per-test SQLite file under `tmp_path`. The type system does nothing to enforce this; pytest's fixture machinery supplies it by name. Because `tmp_path` is unique per test, the suite never collides across tests and requires no manual cleanup.
- The fixture is defined at module scope in `tests/test_storage.py`, so it is shared with any other test classes in the file (currently only this one).

There are no other parameters; the `Network`, `Storage`, `Justification` are constructed inside the methods.

## 4. Return Value

None of the `test_*` methods return values — pytest ignores return values and evaluates assertions/exceptions. The class therefore has **no return contract**. The test writer's only "handback" to the caller (pytest) is "no exception raised." Assertion failure raises `AssertionError`; any propagated exception from `Storage` (e.g. `sqlite3.Error`) fails the test.

## 5. Algorithm (repeated pattern + per-test variations)

Every method follows this skeleton:

1. **Arrange** — construct a `Network()` and mutate it (add premises, derived nodes with `Justification`s, nogoods; possibly `retract` a premise).
2. `store = Storage(db_path)` — open the SQLite-backed persistence adapter.
3. `store.save(net)` — serialize `net` to disk (test does not inspect the DB schema).
4. `loaded = store.load()` — deserialize into a new `Network`.
5. **Assert** one fidelity dimension:
   - `test_empty_network`: `loaded.nodes == {}` and `loaded.nogoods == []`.
   - `test_premises`: keys → `{"a", "b"}`; `loaded.nodes["a"].truth_value == "IN"`; `.text == "Premise A"`.
   - `test_derived_nodes`: `b.justifications[0]` has `.type == "SL"`, `.antecedents == ["a"]`, `.label == "test"`; and `"b" in loaded.nodes["a"].dependents` — proving the reverse (dependents) index is regenerated from justifications on load.
   - `test_retracted_state`: after `net.retract("a")`, both `a` and `b` are `OUT`; the loaded network preserves that (it does not re-derive `IN`).
   - `test_nogoods_persisted`: exactly one nogood, `.nodes == ["a", "d"]` (order preserved).
   - `test_log_persisted`: `loaded.log` is non-empty and contains any entry whose `"action" == "add"`.
   - `test_metadata_persisted`: `source`, `source_hash`, `metadata` all equal the originals.
   - `test_propagation_works_after_load`: **post-load mutation** — `loaded.retract("a")` yields `b == "OUT"`; `loaded.assert_node("a")` yields `b == "IN"`. This is the strongest claim: the loaded network is a live object, not a frozen snapshot.
   - `test_save_overwrites`: save `{a}`, then add `b` and save again; loaded keys are `{"a", "b"}` — proving second save doesn't append rows or leave duplicates.
6. `store.close()` — release the SQLite connection.

## 6. Side Effects

- **Disk I/O**: each test writes a real SQLite database file at `db_path`; `save` creates and overwrites state, `load` reads it. Tests are not `with store:` — `store.close()` is at the tail of each method, so **a failed assertion leaks an open SQLite connection** (relying on pytest process teardown / GC to clean it up). `tmp_path` is auto-cleaned by pytest.
- **Mutation of `net`**: only `test_save_overwrites` mutates `net` between two `save()` calls. Other tests construct and then only read from `net`.
- **Mutation of `loaded`**: `test_propagation_works_after_load` calls `loaded.retract` and `loaded.assert_node`, exercising the loaded network as a live object.
- **No shared global state** — each test gets a distinct `db_path`.

## 7. Error Handling

There is none inside the test class. Any of the following fail the test loudly:

- `Storage(db_path)` failing to create/open the file → `sqlite3` exception propagates.
- `store.save(net)` / `store.load()` raising → propagates.
- Assertions raising `AssertionError` on any mismatch.
- A `KeyError` if `loaded.nodes["a"]` is missing (e.g. save dropped a node) surfaces as a test failure.

Not covered by the suite (a subtle gap):

- `store.close()` is **not** in a `try/finally` or `with` block — no test verifies resource cleanup on failure paths.
- No test for `load()` on an unopened/absent DB, a corrupt DB, or a schema from an older version.
- No test for duplicate `save` with **removed** nodes (does save overwrite/delete or only upsert? `test_save_overwrites` only covers additions).
- No test for round-tripping empty `log` / `nogoods == []` after previously non-empty saves.

## 8. Usage Patterns

- Invoked by `pytest tests/test_storage.py` (or via collection). This is a standard pytest test class: methods prefixed `test_` are discovered; `db_path` is injected by the fixture.
- Callers (CI, contributors) should treat a green `TestRoundTrip` as the floor for any `Storage` schema change — losing `dependents` rebuild, order on nogoods, or post-load propagation will turn one of these red.
- Recommended extension: wrap each `store` in `with Storage(db_path) as store:` (if supported) to guarantee close-on-failure; or add a fixture that yields the store and closes it in `finally`.

## 9. Dependencies

- **External**: `pytest` (`tmp_path` fixture, discovery), `pathlib.Path`, standard library `tempfile` (imported but not exercised by these methods).
- **Internal**:
  - `reasons.network.Network` — the in-memory TMS network (`add_node`, `add_nogood`, `retract`, `assert_node`, `.nodes`, `.nogoods`, `.log`).
  - `reasons.storage.Storage` — the SQLite persistence adapter (`save`, `load`, `close`).
  - `reasons.Justification` — the justification object type persisted inside derived nodes.
- **Implicit**: a SQLite-capable Python install (`sqlite3` stdlib) and a filesystem that permits writes under `tmp_path`.

## Topics to Explore

- [file] `reasons/storage.py` — The actual `Storage` implementation: SQLite schema, serialization of nodes/justifications/nogoods/log, and how `dependents` is left out and rebuilt on load.
- [function] `reasons/storage.py:Storage.load` — The reconstruction step that turns rows back into a live `Network` (including rebuilding `Node.dependents` from `Justification.antecedents`).
- [function] `reasons/network.py:Network.retract` — The truth-maintenance cascade (retracting `a` → `b` becomes `OUT`) exercised in `test_retracted_state` and `test_propagation_works_after_load`.
- [function] `reasons/network.py:Network.add_node` — How `Justification` is accepted and wired into `dependents`, and what `truth_value` defaults to for premises vs. derived nodes.
- [general] `dependency-index-rebuild` — Why persisting derived indexes (`dependents`) is fragile and load-time reconstruction is the design choice (proven by `test_derived_nodes`).

## Beliefs

- `storage-roundtrip-rebuilds-dependent-index` — `Storage.load` regenerates each `Node.dependents` set from persisted `Justification.antecedents`, rather than round-tripping the index directly.
- `storage-save-replaces-state` — Calling `Storage.save` twice on the same `db_path` yields a loaded network reflecting the second save only, with no duplicate nodes.
- `storage-persists-log-as-dict-list` — `Network.log` is persisted and reloaded as a list of dicts whose entries carry an `"action"` key (e.g. `"add"`).
- `storage-preserves-nogood-order` — A nogood added as `["a", "d"]` round-trips as the ordered list `["a", "d"]`, not as a set.
- `loaded-network-is-live` — A `Network` returned by `Storage.load` supports `retract` / `assert_node` with the same propagation semantics as a freshly constructed `Network`.
