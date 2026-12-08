---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_pg.py

# Explanation: `tests/test_pg.py`

## Purpose

This is the integration test suite for the **PostgreSQL-backed reasoner** (`reasons.pg.PgApi`). It exercises the full truth-maintenance engine end-to-end against a real database: adding premises and derived beliefs, cascading IN/OUT propagation, `unless` defeaters (outlists), multiple justifications, nogoods/backtracking, challenges/defenses, namespacing, access-tag filtering, and export/compaction. It is the contract test for the storage backend, not a unit test — every test hits Postgres via the `pg_api` fixture.

The module-level marker:

```python
pytestmark = [pytest.mark.pg, skip_no_pg]
```

means **every test in this file is gated behind the `pg` marker and skipped if the Postgres fixture is unavailable** (see `tests.conftest.skip_no_pg`). It never runs in the default fast path; CI must opt in (typically via a `DATABASE_URL` env var, which `test_projects_isolated` reads directly).

---

## Key Components

All classes are `Test*` groupings of pytest functions (a convention, not a base class). The one shared dependency is the `pg_api` fixture supplied by `tests/conftest.py`. `PgApi` is imported lazily inside `TestMultiTenancy` for the multi-tenant override.

### Core belief operations
| Class | Focus |
|---|---|
| `TestAddNode` | `add_node(id, text, sl=, unless=, access_tags=)` — assigns type `premise` vs `derived`, computes initial truth value, merges/inherits access tags |
| `TestRetractNode` | `retract_node(id, reason=None)` — flips to `OUT`, cascades, records `retract_reason` |
| `TestAssertNode` | `assert_node(id)` — restores `IN` and cascades restoration |
| `TestPropagation` | SL chains, diamond dependencies, outlist blocking/unblocking/reblocking, alternate justifications |
| `TestAddJustification` / `TestRemoveJustification` | Multi-justification management; removal must not leave a node with zero justifications |
| `TestPropagate` | `propagate()` — repair pass that walks the graph and fixes stale `truth_value`s written directly to the DB |

### Query / introspection
| Class | Focus |
|---|---|
| `TestGetStatus`, `TestGetBeliefSet`, `TestListNodes` | Aggregates: totals, IN count, filtering by status/premise/dependents/namespace |
| `TestShowNode`, `TestExplainNode`, `TestTraceAssumptions` | Per-node views plus derivation justification/explanation and upstream-premise traces |
| `TestListGated` | The `unless` defeaters grouped by active blocker |
| `TestSearch` | Four output formats (`text`, `compact`, `json`, `dict`); `dict` includes a `neighbors` map |
| `TestGetLog` | Propagation log with `action` field and `last=N` windowing |
| `TestTraceAccessTags` | Chained collection of `access_tags` across SL ancestors, with `visible_to` gating |

### Non-monotonic / meta operations
| Class | Focus |
|---|---|
| `TestNogood`, `TestFindCulprits` | Recording a nogood triggers backtracking; `find_culprits` ranks antecedents by entrenchment (source presence) |
| `TestWhatIf` | Dry-run `what_if_retract` / `what_if_assert` — computes cascade with `depth` and `dependents` counts, persists nothing |
| `TestChallenge` / `TestDefend` | Dialogue primitives: create a node that defeats its target; defending retracts the challenge |
| `TestSupersede` | Marks an old belief OUT and links metadata in both directions; reversible by retracting the replacement |
| `TestSummarize` | Creates a conjunction-shaped node over `over=[...]` for compaction |

### Presentation / persistence
| Class | Focus |
|---|---|
| `TestCompact` | Token-budgeted summary; hides OUT nodes by default, orders by dependent count, respects `visible_to`, honors summary metadata |
| `TestExportNetwork` | Structured JSON: nodes, justifications (`type`, `antecedents`, `outlist`, `source`, `source_url`), nogoods; strips private metadata |
| `TestConvertToPremise` | Drops all justifications and forces `IN` |
| `TestMultiTenancy` | Two `PgApi` instances on different `domain_id`s see disjoint data |
| `TestEnsureNamespace` / `TestListNamespaces` / `TestNamespace*` | `ns:active` sentinel nodes, ID prefixing, auto-creation, cascade on retract |

---

## Patterns

- **Fixture-per-test isolation.** `pg_api` (in `conftest.py`) yields a fresh or truncated database; every test starts from an empty graph. `TestMultiTenancy` is the only test that constructs its own `PgApi` and cleans up via raw SQL because it needs a second domain.
- **Truth-maintenance semantics over CRUD.** Tests assert behavior in terms of `truth_value ∈ {"IN","OUT"}` and cascade sets (`changed`, `went_in`, `went_out`, `restored`, `retracted`). Every mutation returns a summary dict so the cascade is observable.
- **Graph model:** justifications carry `antecedents` (SL) and optional `outlist` (`unless`). A node is IN iff at least one justification's antecedents are all IN and none of its outlist blockers are IN.
- **Deterministic ID derivation.** Challenges get `challenge-<target>` / `challenge-<target>-N` on collision; defenses get `defense-<challenge>`. Namespaced nodes get `ns:id` (idempotent prefix — no double prefix).
- **Metadata as a typed channel.** Behavior switches on metadata keys: `access_tags`, `summarizes`/`summarized_by`, `superseded_by`/`supersedes`, `challenge_target`/`challenges`, `defense_target`/`defends`, `retract_reason`, `agent`/`role`. Private keys prefixed with `_` (e.g. `_retracted`) are stripped by `export_network`.
- **Direct SQL only for adversarial setup.** Two tests bypass the API to inject inconsistent state (`TestPropagate.fixes_stale_truth`, `TestCompact.summary_nodes`) so they can prove the repair/compaction logic reacts to invalid databases.
- **Error-type-as-contract.** Tests distinguish `KeyError` (not found / phantom ref), `PermissionError` (access denied), `ValueError` (invariant violation like "only one justification"), `IndexError` (bad justification index), and generic `Exception` (duplicate ID) — and match on substrings of the message.

---

## Dependencies

**Imports:**
- `pytest` — test runner and `pytest.raises` assertions.
- `tests.conftest.skip_no_pg` — module-level skip marker for DB-unavailable environments.
- `reasons.pg.PgApi` — the class under test (imported lazily in `TestMultiTenancy`; injected normally via `pg_api`).
- `json`, `os`, `uuid` — for `export_network` round-trip parsing and for the ad-hoc second-instance construction.
- The `pg_api` fixture itself (defined in `tests/conftest.py`) is the real dependency for ~99% of tests.

**Imported by:** nothing (test module — leaf in the import graph). It is collected directly by pytest when `-m pg` is selected.

**Runtime dependency worth noting:** `TestMultiTenancy` reads `os.environ["DATABASE_URL"]` directly, so tests will fail (not skip) if the marker is enabled but the env var is unset.

---

## Flow

Typical test control flow:

1. Arrange via `pg_api.add_node(...)` — builds premises, derived nodes with `sl=`, and defeated nodes with `unless=`.
2. Mutate (`retract_node`, `assert_node`, `add_justification`, `remove_justification`, `challenge`, `defend`, `supersede`).
3. Assert on the returned summary dict (`changed`, `went_in`/`went_out`, `new_truth_value`, `total_affected`, `depth`).
4. Optionally re-read with `show_node` / `explain_node` / `get_status` to assert persisted state.

Two representative flows:

**Cascade:** `add_node(a)` → `add_node(b, sl="a")` → `add_node(c, sl="b")` → `retract_node(a)` → assert `went_out ⊇ {a,b,c}` (`test_retract_cascade`). `assert_node(a)` restores the same chain (`test_assert_restores_cascade`).

**What-if (dry run):** `what_if_retract("a")` returns `retracted` entries ordered by ascending `depth` (b depth 1, c depth 2) and `dependents` counts, and **must leave the DB untouched** — verified by `test_what_if_retract_no_mutation` which asserts `in_count` is still 2.

**Multi-tenancy flow:** default `pg_api` writes `Project 1 data` under one `project_id`; a second `PgApi(url, project2)` writes the same `id` under a different domain; both `show_node` calls return different text, proving `domain_id` scoping in the DB schema.

**Namespace flow:** `add_node("derived", sl="premise", namespace="agent1")` prefixes both ends to `agent1:derived`, `agent1:premise`, auto-creates `agent1:active`, and additionally injects `agent1:active` as an antecedent (asserted in `test_resolves_antecedent_ids`) so retracting the namespace's active node invalidates all its beliefs.

---

## Invariants

- **Referential integrity.** `add_node`/`add_justification` with unknown IDs must raise `KeyError` whose message contains each missing ID (`match="ghost"`, `match="x.*y|y.*x"`). Premises are exempt — `test_add_node_premise_no_validation` proves a premise with no `sl` is accepted.
- **ID uniqueness.** A duplicate `add_node` raises (test uses bare `Exception`); a duplicate `defense_id` raises `ValueError` matching `"Defense node"`; duplicate `summarize` raises `ValueError`.
- **Truth invariant.** A node is IN iff at least one justification is fully satisfied (all antecedents IN, no outlist bracket IN). Asserted across diamond, multi-justification, and outlist triples (`blocks`/`unblocks`/`reblocks`).
- **Explicit retraction pins a node OUT** — even after its antecedents go IN again. `test_retracted_pin_skipped`: retract `b` (derived from `a`), then retract `a`, then `assert_node(a)` → `b` stays `OUT` because `b` was explicitly retracted, not merely cascaded.
- **Justification floor.** `remove_justification` on the last justification raises `ValueError` matching `"only one justification"`; on a premise it raises `ValueError` matching `"premise"`.
- **Idempotent retract/assert.** Retracting an already-OUT node returns `changed == []` (`test_retract_already_out`); asserting an already-IN node likewise (`test_assert_already_in`).
- **Dry-run purity.** `what_if_*` returns results but never mutates persisted truth (`test_what_if_retract_no_mutation`, `test_what_if_assert_no_mutation`).
- **Defense semantics.** A target stays OUT until **all** challenges against it are defended — `test_defend_multiple_challenges` asserts OUT after defending one of two, then IN after defending both.
- **Prefix idempotence.** `add_node("agent1:belief1", namespace="agent1")` does **not** double-prefix (`test_no_double_prefix`).
- **Summary hides constituents, not itself.** `compact()` surfaces `[summary]` and prints "hidden by summaries" for covered nodes.
- **Private metadata is stripped on export.** `_retracted` must not appear in `export_network()` output.
- **Empty-result shape is fixed.** `search(..., format="dict")` returns exactly `{"results": [], "count": 0}` when nothing matches — **no `neighbors` key** in the empty case (contrast with the populated case which includes `neighbors`).
- **Access-tag propagation.** Derived nodes inherit the **union** of ancestor tags (`test_access_tag_inheritance` expects `{"aws", "billing"}`); `visible_to` filters nodes and, transitively, nogoods (`test_compact_nogoods_filtered_by_visible_to`).

---

## Error Handling

Errors are part of the asserted contract, not incidental:

| Error | Where |
|---|---|
| `KeyError` | Phantom antecedents/outlists (`test_add_node_phantom_antecedent`, `_outlist`, `add_justification` variants); missing nodes on `show_node`, `retract_node`, `convert_to_premise`, `challenge`, `defend`, `what_if_*`, `supersede`, `trace_access_tags`, `summarize` (missing ID in `over`) |
| `PermissionError` | `show_node(id, visible_to=[...])` when access tags don't intersect (`test_show_access_denied`, `test_trace_access_tags:test_visible_to_denied`) |
| `ValueError` | `remove_justification` on last justification / premise; `defend` duplicate `defense_id`; `summarize` duplicate ID |
| `IndexError` | `remove_justification` with out-of-range index |
| generic `Exception` | Duplicate `add_node` ID |
| **No exception** | `what_if_*` on already-OUT/already-IN returns `{"already_out": True, ...}` / `{"already_in": True, ...}` rather than raising; `challenge` on already-OUT returns a summary with empty `changed`; `add_nogood` on inactive nogood returns `backtracked_to: None` |

Error messages are matched via substrings (`match="ghost"`, `match="only one justification"`, `match="Defense node"`, `match="x.*y|y.*x"`), so message wording (especially the inclusion of missing IDs) is effectively a public contract.

Multi-tenancy test cleanup uses `try/finally` with raw `DELETE ... WHERE domain_id = %s` across five tables (`rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, `rms_nodes`) — this list reveals the actual storage schema.

---

## Topics to Explore

- [file] `tests/conftest.py` — Defines `pg_api` (per-test DB lifecycle) and `skip_no_pg`; needed to understand how DB isolation and skip gating actually work.
- [file] `reasons/pg.py` — The implementation under test: `PgApi` methods, the SQL schema (`rms_*` tables), and how `domain_id` scopes rows.
- [function] `reasons/pg.py:propagate` — The repair pass that `TestPropagate` verifies; understanding its fixpoint algorithm explains most cascade behavior.
- [function] `reasons/pg.py:what_if_retract` — The dry-run cascade computation that must produce `depth`/`dependents` without mutating state.
- [general] `truth-maintenance-graph` — The IN/OUT + SL + outlist semantics shared with the SQLite backend; useful for checking behavioral parity across backends.

---

## Beliefs

- `test-pg-requires-fixture-and-db` — Every test in this module requires the `pg_api` fixture (defined in `tests/conftest.py`) and the `pg` marker, otherwise the module is skipped.
- `explicit-retraction-pins-node-out` — Once a node is explicitly retracted, cascading assertions of its antecedents do not restore it (verified by `test_retracted_pin_skipped`).
- `add-node-requires-antecedents-to-exist` — `add_node` with `sl=` or `unless=` referencing unknown IDs raises `KeyError` naming the missing IDs; premises with no `sl` are exempt.
- `what-if-apis-are-non-mutating` — `what_if_retract` and `what_if_assert` return affected-node summaries without changing persisted `truth_value`, asserted by `test_what_if_retract_no_mutation` and `test_what_if_assert_no_mutation`.
- `multi-tenancy-is-domain-scoped` — Two `PgApi` instances constructed with distinct `domain_id`s share no node state (verified by `test_projects_isolated` reading the same `id` under each project and via raw SQL cleanup on `domain_id`).
- `namespace-add-node-auto-injects-active-antecedent` — Adding a derived node in a namespace attaches the namespace's `ns:active` sentinel as an additional antecedent (`test_resolves_antecedent_ids` asserts both `agent1:premise` and `agent1:active` appear).
