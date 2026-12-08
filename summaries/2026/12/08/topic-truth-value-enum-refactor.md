---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Evaluate whether `"IN"`/`"OUT"` should be extracted into a shared constant/enum to prevent network.py ↔ pg.py divergence (no such module exists today).

## Recommendation

**Yes — extract the literals, but do it as a `Literal` type alias plus module-level string constants, not a heavyweight `Enum`, and put it next to `SCHEMA_VERSION` in `reasons/metadata.py`. Treat this as necessary-but-not-sufficient: it eliminates *string* divergence between `network.py` and `pg.py`, but not *algorithmic* divergence between the two TMS implementations.**

---

## What the code actually shows

### The literals are duplicated across two independent TMS implementations

`reasons/network.py` (in-memory Doyle algorithm) hardcodes `"IN"` / `"OUT"` at:
- `network.py:143` — `node.truth_value = "IN"` (premise default in `add_node`)
- `network.py:162` — `if node.truth_value == "OUT"` (in `retract`)
- `network.py:168` — `node.truth_value = "OUT"` (in `retract`)
- plus `assert_node`, `_compute_truth`, `_propagate`, `add_nogood`, `find_culprits` (some below the 600-line excerpt).

`reasons/pg.py` (SQL-native, no in-memory network) independently hardcodes them at:
- `SCHEMA` — `truth_value TEXT NOT NULL DEFAULT 'IN' CHECK (truth_value IN ('IN', 'OUT'))`
- `_add_node_raw` — `truth = "IN"` for premises
- `retract_node` — `UPDATE rms_nodes SET truth_value = 'OUT' ...`
- `assert_node` — `UPDATE rms_nodes SET truth_value = 'IN' ...`
- `what_if_retract` — `if row[0] == "OUT":`
- `what_if_assert` — `if row[0] == "IN":`

Neither file imports the other. The two strings are the only thing keeping them semantically aligned. That is precisely the condition that produces divergence: a change in one is invisible to the other.

### There is no single source of truth today

- `reasons/__init__.py:35` — `truth_value: str = "IN"  # IN or OUT`. The annotation is `str`, so a typo (`"INN"`, `"in"`, `" O U T "`) is not caught anywhere.
- Grep for `class .*Enum | Literal[...] | \b(IN|OUT)\s*=` returned only **docstrings** (`ask.py:23,58,82`, `build_wiki.py:290`). No enum, no constant, no type alias exists.
- The docstring in `reasons/mcp_server.py:107` (`Filter by truth value — "IN", "OUT", or empty for all`) and `ask.py:23` (`IN = held true, OUT = retracted`) treat the literals as part of the **public API contract**, but the code doesn't enforce it.

### The two backends already disagree on the constraint

| Layer | Definition |
|---|---|
| `pg.py` SCHEMA | `truth_value TEXT NOT NULL DEFAULT 'IN' CHECK (truth_value IN ('IN', 'OUT'))` — **enforced** |
| `storage.py` SCHEMA | `truth_value TEXT NOT NULL DEFAULT 'IN'` — **unconstrained** (no CHECK) |
| `__init__.py:35` | `truth_value: str = "IN"` — **unconstrained** |

So the same Python logic that writes `node.truth_value = "PENDING"` would silently persist to SQLite and raise `IntegrityError` on PostgreSQL. The asymmetry is already latent.

### The `"STALE"` collision makes the domain confusing

`export_markdown.py:54` (`status == "OUT" and ...`), `:104` (`status in ("STALE", "OUT")`), `import_agent.py:99` (`c["status"] == "IN"`), `:105` (`c["status"] in ("STALE", "OUT")`), and `import_beliefs.py:271` compare **claim statuses** (`STALE`, `OUT`) alongside **truth values** (`IN`, `OUT`). They are different domains sharing two string values. Extracting truth-value constants doesn't collapse the domains, but it makes the distinction explicit and stops typos like `status == "In"` from passing.

### Python version supports both options

`pyproject.toml` has `requires-python = ">=3.10"`. That rules out `enum.StrEnum` (3.11+). Both `typing.Literal["IN", "OUT"]` and `class TruthValue(str, Enum)` work. `Literal` is preferable here because the values must survive JSON (`network.log`, `metadata`, `rms_propagation_log.value TEXT`) and SQL — plain strings keep serialization trivial and comparisons (`== "IN"`) byte-identical, which the SQL layer relies on.

---

## Proposed shape

```python
# reasons/metadata.py  (already imports SCHEMA_VERSION into pg.py and storage.py)
from typing import Literal

IN:  Literal["IN"]  = "IN"
OUT: Literal["OUT"] = "OUT"
TruthValue = Literal["IN", "OUT"]

# reasons/__init__.py:35
truth_value: TruthValue = "IN"
```

- `reasons/metadata.py` is already the shared module (`pg.py` imports `SCHEMA_VERSION` from it; `storage.py` imports `SCHEMA_VERSION, build_meta`). Adding constants there avoids inventing a new module and matches the existing pattern.
- Keep the string values byte-identical — do not lowercase, do not change casing for readability. The PG `CHECK` constraint and existing DB rows depend on them.
- For `pg.py`, either interpolate the constants into the DDL via f-string (`CHECK (truth_value IN ('{IN}', '{OUT}'))`), or accept the DDL as a documented second source of truth. The former is cleaner but requires care with `executescript`. Either way, **also add the CHECK constraint to `storage.py`'s SCHEMA** so the two backends stop disagreeing.
- Mechanical refactor over the ~20 call sites listed: `network.py`, `pg.py`, `derive.py:208,498,613`, `contradictions.py:141,147,206,212`, `compact.py:38`, `export_card.py:54`, `export_markdown.py:49,54,104`, `import_agent.py` (many), `__init__.py:35`. Leave `"STALE"` alone — it's a different domain.

## What this does **not** fix

Extraction only eliminates **literal-string divergence**. The two backends still have fully separate propagation algorithms — `Network._compute_truth` / `_propagate` (graph walk, in-memory, `deque`) versus `PgApi._compute_truth` / `_propagate` (per-transaction SQL). That logic can — and eventually will — drift independently of the strings. The refactor needs to be paired with a backend-parity test suite that runs the same scenarios against both `Network`+`Storage` and `PgApi`. `tests/test_hide_out.py` and `tests/test_access_tags.py` exercise the `api` layer, but the observations do not show a test that runs identical scenarios against both backends, and no static type checker (mypy/pyright) is configured in `pyproject.toml`, so `Literal` gives no enforcement at runtime without one.

## What's missing from the observations

- **`pg.py` beyond line 600** — `_compute_truth`, `_propagate`, and remaining truth-value sites (the file is 3738 lines) can't be enumerated, so the true call-site count in `pg.py` is unknown.
- **`reasons/metadata.py` contents** — only `SCHEMA_VERSION` and `build_meta` are known; whether it's already large or focused affects where the constants should live.
- **`reasons_lib/`** — declared in `[tool.setuptools] packages` but no content shown; could be an alternate home.
- **The `total_count: 883`** on the string-literal grep is inconsistent with the ~30 results shown — likely a counting artifact in the gatherer, not a real 883 uses. Should not be relied on.

## Topics to Explore

- [file] `reasons/metadata.py` — The existing shared-module pattern (`SCHEMA_VERSION`, `build_meta`); best candidate home for `IN`/`OUT` constants
- [function] `reasons/pg.py:_compute_truth` — The SQL-side truth propagation; compare against `Network._compute_truth` to see how much logic divergence the constant extraction leaves unaddressed
- [file] `reasons/storage.py` — Its SCHEMA lacks the `CHECK (truth_value IN ('IN','OUT'))` constraint present in `pg.py`; the immediate cause of cross-backend divergence
- [general] `backend-parity-tests` — No test file in the observations runs identical scenarios against `Network`+`Storage` and `PgApi`; extraction needs this to be safe
- [general] `truth-value-vs-claim-status` — `"STALE"` in `import_agent.py`/`export_markdown.py` vs `"IN"`/`"OUT"` truth values; keeping these domains separate while extracting one of them

## Beliefs

- `truth-value-literals-are-duplicated-across-backends` — The strings `"IN"` and `"OUT"` appear as direct comparisons/assignments in at least 12 modules, with both `network.py` and `pg.py` defining them independently and neither importing the other's.
- `pg-schema-constrains-truth-value-storage-does-not` — `pg.py`'s SCHEMA enforces `CHECK (truth_value IN ('IN', 'OUT'))` while `storage.py`'s SCHEMA declares `truth_value TEXT NOT NULL DEFAULT 'IN'` with no CHECK, so an invalid value fails on PostgreSQL but persists silently on SQLite.
- `no-truth-value-constant-exists` — Grep for `class .*Enum | Literal[...(IN|OUT)] | \b(IN|OUT)\s*=` found only docstrings; no enum, literal alias, or module-level constant exists today.
- `truth-value-type-is-plain-str` — `Node.truth_value` is annotated `str` in `reasons/__init__.py:35`, so typos like `"INN"` or `"in"` are not caught at type-check or runtime.
- `network-and-pg-implement-duplicate-propagation` — `network.py` (in-memory graph walk with `deque`) and `pg.py` (per-transaction SQL) each implement their own `_compute_truth`/`_propagate`, so constant extraction addresses only the string-level divergence, not the algorithm-level duplication.
- `metadata-module-is-shared-infrastructure` — `reasons/metadata.py` is already imported by both `pg.py` and `storage.py` for `SCHEMA_VERSION`, making it the established location for cross-backend constants.
