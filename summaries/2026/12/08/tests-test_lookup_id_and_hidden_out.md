---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_lookup_id_and_hidden_out.py

# `tests/test_lookup_id_and_hidden_out.py`

## Purpose

This is a **behavioral/integration test file** that pins down two related features of the `reasons` package:

1. **Lookup ranking** — when a query looks like an identifier, `api.lookup` must surface ID matches (especially exact and case-insensitive-exact matches, and whole-token ID matches) **before** pure text matches, and it must respect case sensitivity as a tiebreaker.
2. **Hidden "OUT" nodes** — retracted nodes (`truth_value == "OUT"`) are excluded from stdout by default by `search`/`lookup`, but the CLI must emit a human-readable hint on **stderr** telling the user *how many* matching nodes were suppressed and how to reveal them (`--show-out`). The count in that hint must exactly equal the number of OUT nodes that `--show-out` would return.

It is a *regression-contract* test: it locks in ordering, stdout/stderr separation, ACL interaction, pluralization, and empty-query edge cases.

## Key Components

### Fixtures

- **`db(tmp_path)`** — builds a scratch SQLite database containing 27 nodes:
  - 25 filler nodes `aaa-note-00` … `aaa-note-24`, each with text `"Note {i} refers to d4 in passing"` (guaranteed to sort *before* the target IDs alphabetically).
  - `reg-d4` (`"The fourth register entry"`), `reg-d40` (`"The fortieth register entry"`), `Reg-D4-Detail` (`"Detail of the fourth entry"`).
  
  Purpose: verify ID-token matches out-rank all those earlier-alphabetical text matches.

- **`mixed(tmp_path)`** — builds `cache-in` (IN), `cache-out-1`, `cache-out-2`, `unrelated-out`, then retracts the three OUT ones. Purpose: mix of visible/invisible matches.

- **`HINT`** — constant `"2 matching nodes are OUT; add --show-out"` used as the expected stderr message for the `mixed` fixture when searching `"cache"`.

### Test classes

- **`TestLookupIdFirst`** — ranking contract:
  - `test_part_of_id_comes_first`: `lookup("D4", format="names-only")` returns `["Reg-D4-Detail", "reg-d4", ...]` and `reg-d40` is *not* in the top 2. (Both winners have `D4` as a full token; `reg-d40` only has it as a substring prefix.)
  - `test_exact_id_comes_before_part_matches`: `lookup("reg-d4")` → `reg-d4` then `Reg-D4-Detail`.
  - `test_case_insensitive_id`: in default (markdown) output for `lookup("REG-D4")`, the *third line* (index 2, i.e. the first item — after a two-line markdown header) is `### reg-d4 [IN]`; confirms case-insensitive exact match out-ranks the partial match `Reg-D4-Detail`.
  - `test_exact_case_wins_over_case_insensitive`: with sibling IDs `Alpha` and `alpha` and a lowercase query `"alpha"`, the exact-case `alpha` comes before `Alpha`.
  - `test_text_matches_follow_in_their_old_order`: after the top two, remaining results remain alphabetically sorted (`rest == sorted(rest)`) and total count is **20** — consistent with a default result limit.
  - `test_out_id_match_stays_hidden`: after retracting `reg-d4`, querying `"reg-d4"` must not include it in stdout (interaction of hidden-OUT with ID ranking).

- **`TestHiddenOutNote`** — CLI hidden-OUT hint contract:
  - `test_search_notes_hidden_out_in_every_format` (parametrized `markdown`, `json`, `minimal`, `names-only`) and `test_lookup_notes_hidden_out_in_every_format` (parametrized `full`, `names-only`): exit 0, `HINT` on stderr, `cache-out-1` absent from stdout.
  - `test_note_when_every_match_is_out`: searching `"never"` (matches only `cache-out-1`) → stdout is exactly `"No results found."` and stderr carries the **singular** form `"1 matching node is OUT; add --show-out"`.
  - `test_stdout_unchanged`: the CLI's stdout for `search ... --format json` must equal `api.search(...) + "\n"` and be valid JSON — i.e., the hint must not leak into stdout.
  - `test_no_note_with_show_out`: `--show-out` suppresses the hint *and* surfaces `cache-out-1`.
  - `test_no_note_when_nothing_out_matched`: lookup `"hour"` matches only `cache-in` → `err == ""`.
  - `test_invisible_out_nodes_are_not_counted`: a retracted node tagged `access_tags=["secret"]` viewed with `--visible-to public` must not be counted in the hint (ACL filtering happens *before* the count).
  - `test_api_reports_hidden_ids`: `api.search(..., out_hidden=hidden)` and `api.lookup(..., out_hidden=hidden)` populate the passed-in list (an out-parameter) with hidden IDs; expected `["cache-out-1", "cache-out-2"]`.

- **`TestColonSeparatedParts`** — namespaced IDs:
  - `test_namespaced_id_is_named_by_its_parts`: `ns:reg-d4` ranks first for *both* query `"reg-d4"` (matching the part after the colon) and query `"ns"` (matching the part before it). Confirms the tokenizer treats `:` as a token separator for ranking.

- **`TestHiddenCountMatchesShowOut`** — consistency invariant between the hint count and `--show-out` output:
  - `_out_ids_with_show_out(db, query)`: helper — runs `api.lookup(..., include_out=True, format="names-only")`, then uses `api.list_nodes` to keep only IDs with `truth_value == "OUT"` and returns them sorted.
  - `test_lookup_count_equals_show_out` (parametrized over `"cache"`, `"never zzz yyy"`, `"expire restart zzz"`, `"cache-out-1"`): asserts `out_hidden` from a normal lookup equals the OUT IDs from `--show-out`.
  - `test_relaxed_terms_count_the_out_match`: a multi-term relaxed query `"never zzz yyy"` still reports `1 matching node is OUT`.
  - `test_lookup_empty_query_prints_no_count` (parametrized `""`, `"-"`, `"*"`, `"x"`) and `test_search_empty_query_prints_no_count` (parametrized `""`, `"-"`, `"*"`): empty/wildcard queries must *not* emit the hint (so untargeted listings don't get spammed).
  - `test_search_count_equals_show_out`: same consistency test for `api.search`.

## Patterns

- **Fixture-scoped SQLite DBs via `tmp_path`** — every test gets an isolated database file created with `api.init_db`; no shared state.
- **CLI-behavior testing through `run_cli`** — from `tests.test_cli`, returns `(stdout, stderr, exit_code)`. This is the canonical way this repo tests the CLI in-process (no subprocess overhead).
- **API/CLI dual testing** — each feature has a CLI-level test and, where useful, an `api.*`-level test (`out_hidden=[]` out-parameter pattern, `include_out=True`).
- **Format parametrization** — the `@pytest.mark.parametrize("fmt", ...)` idiom ensures the hint behavior is not format-dependent (it lives *outside* the formatter).
- **Out-parameter mutation** — `out_hidden` is a mutable list passed into `api.search`/`api.lookup`; this is a deliberate "caller-supplied accumulator" pattern (like the old C-style `out` args), keeping the return value as the formatted `str`.
- **Behavioral assertions on the *boundary* between stdout and stderr** — several tests exist specifically to prevent future refactors from accidentally writing the hint to stdout or contaminating JSON output.

## Dependencies

**Imports used by this file**
- `pytest` — fixtures and `parametrize`.
- `reasons.api` — the module under test: `init_db`, `add_node`, `retract_node`, `lookup`, `search`, `list_nodes`.
- `tests.test_cli.run_cli` — in-process CLI runner (`run_cli(name, *args, db_path=...)`).
- `json` — one test parses the JSON output to assert it's still valid JSON.

**What imports this file**
- Nothing. It's a leaf test module; only `pytest` collects it (`tests/__init__.py` exists, so `tests.test_cli.run_cli` is importable as a package).

**Indirectly depends on** (behavior-wise)
- `reasons/cli.py` — the hint-text formatting and `--show-out` / `--visible-to` flags.
- `reasons/api.py` — ranking, hidden-OUT filtering, `out_hidden` / `include_out` plumbing.
- `reasons/storage.py` — persistence and `truth_value == "OUT"`.

## Flow

**CLI path (most tests)**
1. Fixture seeds DB and retracts OUT nodes.
2. `run_cli("search"|"lookup", query, [--format …] [--show-out] [--visible-to …], db_path=…)` invokes the CLI in-process.
3. CLI calls `api.search`/`api.lookup` with an `out_hidden=[]` accumulator, filters OUT from output unless `--show-out`, prints the formatted result to stdout, then prints `f"{n} matching node{'s' if n>1 else ''} {'are' if n>1 else 'is'} OUT; add --show-out"` to stderr when `n > 0`.
4. Assertions: exit code 0, presence/absence of `HINT` in `err`, presence/absence of `cache-out-*` in `out`.

**API path (`test_api_reports_hidden_ids`, `TestHiddenCountMatchesShowOut`)**
1. Call `api.search`/`api.lookup` with `out_hidden=hidden`.
2. The routine returns the formatted string and appends hidden IDs to `hidden` (preserving ranking order, hence the `sorted(...)` comparison in one test).
3. Cross-check: for the count-equality tests, `_out_ids_with_show_out` re-runs with `include_out=True, format="names-only"` and re-derives `truth_value` from `list_nodes`, filtering to `OUT`.

## Invariants

- **ID ranking order** (highest to lowest precedence):
  1. Exact case-sensitive ID match.
  2. Exact case-insensitive ID match (e.g. `REG-D4` → `reg-d4`).
  3. Whole-token ID match (token boundaries are `-`, `:`, and string edges; e.g. `D4` in `Reg-D4-Detail` and `reg-d4`, *but not* in `reg-d40` where `D4` is only a prefix of `d40`).
  4. Text matches — retain the prior alphabetical/`sorted` order.
- **Result cap**: full lookup returns at most **20** items (`len(ids) == 20` in `test_text_matches_follow_in_their_old_order`).
- **OUT hiding**: OUT nodes are omitted from stdout unless `--show-out`/`include_out=True` is set; when omitted, the hint appears *only* on stderr.
- **Count consistency**: `len(out_hidden)` from a plain call == number of `OUT`-truth-value nodes in the `include_out=True` result.
- **Hint pluralization**: singular `"1 matching node is OUT"` vs plural `"N matching nodes are OUT"`.
- **Empty/wildcard queries** (`""`, `"-"`, `"*"`, and single-char `"x"` for lookup) never emit the hint.
- **ACL filters before counting**: retracted nodes not visible to the requester (`--visible-to public` vs `access_tags=["secret"]`) are excluded from the count entirely.
- **stdout purity**: CLI stdout for `--format json` equals `api.search(...) + "\n"` and parses as JSON — the hint cannot leak into stdout.
- **Namespaced parts**: `ns:reg-d4` matches on either the `ns` prefix or the `reg-d4` suffix as tokens.

## Error Handling

- All tests assert `code == 0`; this file is testing **happy-path contracts**, not error paths. No `pytest.raises` calls.
- The only negative-space checks are "must not appear" assertions: `"cache-out-1" not in out`, `"OUT; add --show-out" not in err`, `"OUT" not in err`, `err == ""`.
- The file relies on `_out_ids_with_show_out`'s defensive `if i in nodes` guard — it tolerates the possibility that a formatted name does not correspond to a real node ID (e.g. a header line) without raising.
- Failures surface as ordinary `pytest` assertion errors on the returned strings/exit codes; there is no custom exception handling in this test module.

## Topics to Explore

- [function] `reasons/api.py:lookup` — The ranking implementation that produces "exact → case-insensitive exact → token → text"; critical for understanding why `Reg-D4-Detail` precedes `reg-d4` and how the 20-item cap is applied.
- [function] `reasons/api.py:search` — How `out_hidden` and `include_out` are plumbed through; the sibling of `lookup` used by several tests here.
- [file] `reasons/cli.py` — Where the stderr hint is formatted and emitted, and where `--show-out` / `--visible-to` flags are parsed.
- [function] `tests/test_cli.py:run_cli` — The in-process CLI harness whose `(stdout, stderr, code)` contract underpins every CLI assertion here.
- [file] `tests/test_hide_out.py` — Complementary test surface for OUT-hiding behavior; useful to see overlap vs. unique coverage.

## Beliefs

- `lookup-ranks-id-matches-before-text-matches` — `api.lookup` emits ID matches (exact, case-insensitive exact, then whole-token) before pure text matches.
- `exact-case-id-wins-over-case-insensitive` — Given sibling IDs differing only in case, the exact-case match sorts first (`alpha` before `Alpha`).
- `hidden-out-count-matches-show-out` — The integer in the stderr hint equals `len(out_hidden)` and equals the number of `OUT`-truth-value nodes returned by `--show-out` for the same query.
- `ccli-hint-is-printed-on-stderr-not-stdout` — The `"N matching node(s) ... OUT; add --show-out"` message goes to stderr; stdout for `--format json` remains byte-identical to `api.search(...) + "\n"`.
- `invisible-out-nodes-are-excluded-from-hint-count` — ACL-restricted OUT nodes (e.g. `access_tags=["secret"]` viewed by `public`) do not increment the hint count.
- `lookup-result-cap-is-20` — A broad `lookup` returns at most 20 entries, with ID matches occupying the front slots.
