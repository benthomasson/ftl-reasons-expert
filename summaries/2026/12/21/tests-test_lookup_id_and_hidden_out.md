---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# File: tests/test_lookup_id_and_hidden_out.py

# `tests/test_lookup_id_and_hidden_out.py`

## 1. Purpose

This file is the **behavioral spec (and regression suite) for two related UX features** of the `reasons` belief-graph tool's query surface. The module docstring states the contract verbatim:

> *"lookup ranks id matches first; search and lookup say when OUT matches were left out."*

Concretely, it pins two features:

1. **ID-first ranking in `lookup`** — when a query looks like a node ID (e.g., `D4`), nodes whose *IDs* match are promoted above nodes that merely mention the term in their body text, with a precise sub-ordering (exact ID > partial ID, exact-case > case-insensitive, token boundaries respected so `reg-d4` isn't confused with `reg-d40`).
2. **Hidden-OUT disclosure** — because retracted (`truth_value == "OUT"`) nodes are filtered out of default results (the feature tested in `tests/test_hide_out.py`), a user could be puzzled by "missing" hits. So the CLI prints a hint to **stderr** — `"N matching nodes are OUT; add --show-out"` — whenever hidden OUT nodes matched, while **stdout stays byte-identical** to the machine-readable output.

It's a leaf in the import graph: nothing imports it; pytest discovers it.

## 2. Key Components

### Fixtures

- **`db(tmp_path)`** — builds a 28-node database: 25 noise nodes (`aaa-note-00`…`aaa-note-24`, zero-padded for deterministic string sorting) whose *text* mentions "d4" but whose IDs don't, plus `reg-d4`, `reg-d40`, and `Reg-D4-Detail`. The noise set is engineered so that any naive text-ranked or alphabetically-ranked implementation buries the register nodes — the tests prove ID ranking wins.
- **`mixed(tmp_path)`** — one IN node (`cache-in`) plus three retracted nodes: `cache-out-1` and `cache-out-2` (text-matching "cache") and `unrelated-out` (matching nothing). `unrelated-out` exists to prove the hint counts only *matching* OUT nodes, not all OUT nodes.

### Constant

- **`HINT = "2 matching nodes are OUT; add --show-out"`** — the literal expected stderr string for the `mixed` fixture. Pinning the exact string also pins pluralization; `test_note_when_every_match_is_out` pins the singular form `"1 matching node is OUT; add --show-out"`.

### Test classes

- **`TestLookupIdFirst`** (6 tests) — the ranking rules:
  - `test_part_of_id_comes_first`: `lookup("D4")` must start with exactly `["Reg-D4-Detail", "reg-d4"]`, and `reg-d40` must not crack the top 2.
  - `test_exact_id_comes_before_part_matches`: `lookup("reg-d4")` puts the exact ID first, `Reg-D4-Detail` second.
  - `test_case_insensitive_id`: `lookup("REG-D4")` finds `reg-d4`; also pins the default output format — each hit renders as a `### <id> [<truth_value>]` markdown heading (`"### reg-d4 [IN]"`).
  - `test_exact_case_wins_over_case_insensitive`: query `alpha` returns `alpha` before `Alpha`.
  - `test_text_matches_follow_in_their_old_order`: after ID hits, remaining lines are alphabetically sorted (`rest == sorted(rest)`), and **total output is capped at 20 lines** (`len(ids) == 20`, despite 27+ candidates) — backward compatibility for the pre-existing text-search ordering and limit.
  - `test_out_id_match_stays_hidden`: after `api.retract_node("reg-d4")`, an exact-ID match on a retracted node does not appear in results.

- **`TestHiddenOutNote`** (7 tests) — the disclosure contract:
  - Parametrized over formats: search (`markdown`, `json`, `minimal`, `names-only`) and lookup (`full`, `names-only`) all carry the hint on stderr and omit OUT ids from stdout. Note the **asymmetric format enums** — lookup has `full`, search has `markdown`/`json`/`minimal`.
  - `test_stdout_unchanged`: CLI stdout equals `api.search(..., format="json")` output plus `"\n"`, and `json.loads(out)` parses — machine consumers see unchanged bytes.
  - `test_no_note_with_show_out`: `--show-out` both reveals the nodes *and* silences the hint.
  - `test_no_note_when_nothing_out_matched`: `lookup("hour")` (matches only the IN node) → `err == ""`.
  - `test_invisible_out_nodes_are_not_counted`: a node that is both OUT and ACL-hidden (`access_tags=["secret"]`, queried with `--visible-to public`) is excluded from the count — the hint must not leak the existence of nodes the caller can't see.
  - `test_api_reports_hidden_ids`: the API-level counterpart of the hint — `out_hidden` (a caller-supplied mutable list) receives exactly `["cache-out-1", "cache-out-2"]` for both `api.search` and `api.lookup`.

- **`TestColonSeparatedParts`** — `ns:reg-d4` must be findable and rank first for *either* query part (`"reg-d4"` or `"ns"`), so `:` is a token separator alongside `-`.

- **`TestHiddenCountMatchesShowOut`** — the class docstring defines the core consistency invariant: *"The count is the number of OUT nodes the query returns with --show-out."* The helper `_out_ids_with_show_out` computes ground truth by running `api.lookup(..., include_out=True, format="names-only")` and cross-referencing returned ids against `api.list_nodes(db_path=db)["nodes"]` to filter `truth_value == "OUT"`. Parametrized queries include relaxed multi-term queries (`"never zzz yyy"`, `"expire restart zzz"`) proving partial-term matching still counts hidden hits, and degenerate queries (`""`, `"-"`, `"*"`, `"x"`) proving no spurious hints.

## 3. Patterns

- **Fresh DB per test via `tmp_path`** — every test is order-independent and side-effect-free; all API calls pass an explicit `db_path=` kwarg (no global handle).
- **Cross-test-module harness import**: `from tests.test_cli import run_cli` — the CLI invocation convention lives in `test_cli.py` and is reused here rather than duplicated.
- **Out-parameter collection**: `out_hidden=hidden` fills a caller-supplied list instead of changing the return type — a backward-compatible API extension; the CLI hint is built on the same data.
- **stdout/stderr separation as a hard contract** — hints go to stderr; `test_stdout_unchanged` enforces byte-level stdout purity.
- **Exact-string assertions as executable spec** — literal hint text, literal `"No results found."`, literal `"### reg-d4 [IN]"`.
- **Parametrize matrices** for formats and query shapes, rather than copy-pasted tests.
- **Fixture-id-coupled shortcuts**: `test_search_count_equals_show_out` filters ids with `"out" in i` — works only because the fixture names nodes `cache-out-*`. Renaming fixture ids silently breaks this test.
- **Docstrings as invariant statements** — module docstring and the `TestHiddenCountMatchesShowOut` class docstring state the rules the assertions freeze.

## 4. Dependencies

**Imports:** `json` (validates stdout parses), `pytest`, `reasons.api` (the public facade — presumably over `reasons_lib`), `tests.test_cli.run_cli` (returns `(stdout, stderr, exit_code)`).

**API surface exercised:** `api.init_db`, `api.add_node` (incl. `access_tags=` kwarg), `api.retract_node`, `api.lookup`, `api.search`, `api.list_nodes`. Query options exercised: `format=` (`full`/`markdown`/`json`/`minimal`/`names-only` + default), `include_out=True` (API twin of CLI `--show-out`), `out_hidden=<list>`, and CLI `--visible-to`.

**Imported by:** nothing — this is a pytest leaf. Sibling specs that share its subject matter: `tests/test_hide_out.py` (OUT-hiding itself), `tests/test_outlist.py`, `tests/test_access_tags.py`, `tests/test_cli.py` (harness).

## 5. Flow

Each test follows: **build DB → issue query → assert on output**.

- *API path*: `api.lookup(query, db_path=..., format="names-only")` returns a newline-joined string of ids; `.splitlines()` yields the ranked list. Default format renders entries as `### <id> [IN|OUT]` headings.
- *CLI path*: `run_cli(cmd, *args, db_path=...)` → `(out, err, code)`; tests assert `code == 0` even when the hint fires — the hint is informational, never an error.
- The count-consistency tests show intended API usage: `include_out=True` is the same switch as CLI `--show-out`, and `out_hidden` receives exactly the ids that switch would reveal — the CLI hint is a rendering of that list with singular/plural grammar.

## 6. Invariants

1. **Ranking**: ID matches precede text matches; exact ID precedes partial ID; exact-case precedes case-insensitive; token boundaries (`-`, `:`) are respected (`reg-d40` never outranks `reg-d4`/`Reg-D4-Detail` for query `D4`).
2. **Legacy behavior preserved**: text matches keep their old alphabetical order; default output is capped at 20 lines.
3. **OUT nodes never appear in default results** — even on exact-ID match.
4. **Hint contract**: ≥1 hidden OUT match ⇒ stderr gets `"{n} matching node{s} {is/are} OUT; add --show-out"`; stdout unchanged; exit code 0.
5. **Count == revealable set**: the hint count equals the OUT ids returned with `--show-out` for the *same* query, including relaxed multi-term queries.
6. **No existence leaks**: ACL-invisible OUT nodes are excluded from the count; degenerate queries (`""`, `"-"`, `"*"`, `"x"`) emit no hint.
7. **Data shape**: `api.list_nodes` returns `{"nodes": [{"id": ..., "truth_value": "IN"|"OUT"}, ...]}`.

## 7. Error Handling

There is no exception handling *in* this file by design — it's a spec. The expectations it encodes:

- **stderr is a hints channel, not an error channel**: `assert err == ""` and `assert "OUT" not in err` pin silence when nothing is hidden; a hint never implies failure (`code == 0`).
- **Graceful empty results**: when every match is hidden, stdout says `"No results found."` while stderr still discloses the hidden hit.
- **Robustness against special characters**: queries `"-"` and `"*"` must not crash or produce spurious counts — implicitly guards against regex/glob injection in the matcher.
- Any traceback from `api` or the CLI surfaces as a test failure via the harness.

---

## Topics to Explore

- [file] `tests/test_cli.py` — Home of the shared `run_cli` harness; shows how the CLI is invoked and how stdout/stderr/exit codes are captured, which every CLI-asserting test depends on.
- [file] `reasons_lib/api.py` — The implementation behind `lookup`/`search` ranking, `include_out`, and the `out_hidden` out-param (possibly delegating query logic to `reasons_lib/ask.py`); needed to understand *why* `REG-D4` puts `reg-d4` at line index 2.
- [file] `tests/test_hide_out.py` — The predecessor feature this suite builds on: default filtering of OUT nodes from search/lookup results.
- [general] `in-out-truth-maintenance` — How `truth_value` transitions work (`retract_node`, justifications, defeaters), which explains why hidden-OUT disclosure matters to users of the belief graph.
- [file] `tests/test_access_tags.py` — The ACL model behind `access_tags` and `--visible-to`, which `test_invisible_out_nodes_are_not_counted` depends on for its no-existence-leak guarantee.

## Beliefs

- `lookup-ranks-id-matches-above-text-matches` — `api.lookup` always places ID matches (exact ID before partial, exact-case before case-insensitive) ahead of text matches, which retain their legacy alphabetical order.
- `out-hint-goes-to-stderr-not-stdout` — The hidden-OUT notice is written only to stderr while stdout stays byte-identical to the API result plus a trailing newline, with exit code 0.
- `out-hidden-count-equals-show-out-set` — The count reported in the OUT hint equals exactly the set of OUT ids the same query returns when run with `include_out=True` (`--show-out`).
- `acl-visibility-prevents-out-hint-counting` — OUT nodes excluded by access-tag visibility (`--visible-to`) are not counted in the hidden-OUT hint, preventing existence leaks.
- `lookup-has-default-result-limit-20` — Default `api.lookup` output is capped at 20 result lines even when more nodes match the query.
