---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Search for `.format(`, `%`, `globals()`, `__getattr__`, and dictionary-driven key construction to cover patterns not included here.

The scan is looking for dynamic string, attribute, and key construction that can bypass ordinary static reasoning. The results show a prompt-heavy codebase with many `.format(` prompt interpolations and many `%s` SQL placeholders, no `globals()`/`locals()`/`__getattr__` usage, but explicit dynamic behavior through `getattr(...)` and f-string key construction.

## `.format(`: primary prompt-templating surface

There are **24** `.format(` matches. Most are LLM prompt interpolation against uppercase module-level prompt constants:

- `reasons/ask.py:104,146,168,327,333`
- `reasons/contradictions.py:168,244`
- `reasons/propose_update.py:320`
- `reasons/repair.py:173,195,250,262`
- `reasons/repair_premises.py:115`
- `reasons/report_belief.py:175`
- `reasons/report_gated.py:157`
- `reasons/review.py:120,260`
- `reasons/review_justifications.py:103`
- `reasons/review_premises.py:123`
- `reasons/verify.py:135`
- `reasons/build_wiki.py:341`

The notable exception is:

- `reasons/derive.py:541` — `prompt = template.format(...)` uses a variable `template`, not an uppercase constant. That is the highest-priority `.format` call to trace because the safety depends on where `template` comes from.

There is also duplicated prompt construction:

- `reasons/api.py:4832` and `reasons/pg.py:1136` both call `NEGATIVE_CLASSIFY_PROMPT.format(candidates="\n".join(lines))`.

Interpretation: `.format` is the main prompt-interpolation mechanism. If templates are constants and interpolated values are data, the risk is bounded; if a template is variable or user-controlled, review it for format-string injection and untrusted prompt content.

## `%`: mostly SQL placeholders and standard formatting

The `%` search reports **222** matches, but the JSON only shows the first 30. From that sample, most are not Python `%` operator formatting:

- SQL placeholders in `reasons/pg.py`: lines `143`, `158`, `185`, `195`, `208`, `232`, `275`, `299`, `327`, `339`, `362`, `381-382`, `389-391`, `407`, `424-426`, `444`, `457`, `464`, `489`, `502`, `509`, `538`. These are PostgreSQL/psycopg `%s` placeholders, not string interpolation by Python `%`.
- Lazy logging: `reasons/api.py:2549` — `logger.warning("Failed to push node %s: %s", nid, exc)`.
- Datetime formatting: `reasons/api.py:4685` — `strftime("%Y-%m-%dT%H:%M:%SZ")`.
- Argparse version formatting: `reasons/cli.py:3395` — `version=f"%(prog)s {_pkg_version('ftl-reasons')}"`.

The full 222-match list is not present, so the category breakdown is illustrative rather than exhaustive. To classify all `%` usage, you need the complete match list and should distinguish SQL placeholders, logging placeholders, `strftime` format strings, argparse `%(...)s` substitutions, and actual Python `"..." % value` operations.

## `globals()`, `locals()`, and `__getattr__`

The scan found **zero** matches for:

- `globals()`
- `locals()`
- `__getattr__` definitions

That means there is no observed runtime global/local namespace lookup and no custom `__getattr__` fallback defined in classes or modules. However, this does **not** mean dynamic attribute access is absent.

There are **138** `getattr(...)` matches. The first 30 show two distinct patterns:

- Safe optional argparse attribute access in `reasons/cli.py`, e.g. lines `22`, `44`, `56-61`, `65`, `79-80`, `87`, `156`, `178`, `200`, `209-210`, `231`, `252`, `261`, `286`, `290`, `323`, `329`, `424`, `429`, `457-459`.
- Dynamic PostgreSQL method dispatch in `reasons/api.py:188`:
  - `return getattr(pg, method_name)(**kwargs)`

The `reasons/api.py:188` call is the important one: it is an explicit dynamic dispatcher. The observations do not show where `method_name` comes from, so we cannot tell whether it is allowlisted or externally controlled. Also, `reasons/api.py:3336` uses `getattr(net.nodes.get(nid), "created_at", "")` with a default, which is a safer attribute-access pattern.

Because there is no `__getattr__`, the search for `__getattribute__`, `setattr`, `delattr`, `vars`, and `dir` is still needed to fully cover dynamic attribute behavior.

## Dictionary-driven key construction

The dictionary-driven key search found **22** matches, but the regex is narrow. Most matches are f-string key/ID construction rather than dictionary lookup logic:

- `reasons/import_agent.py:222-223,244` — prefixed antecedents, outlist entries, and nodes via `f"{prefix}{a}"` / `f"{prefix}{n}"`.
- `reasons/api.py:96` — filter tags via `f"{filter_key}:{v}"`.
- `reasons/pg.py:2588-2589,2729-2730,3000` — same prefixing pattern in PostgreSQL-related code.
- `reasons/pg.py:2775` — `set_parts = [f"{k} = %s" for k in updates]`. This builds SQL `SET` clauses from dictionary keys, so the safety depends on whether `updates` keys are allowlisted.
- `tests/test_derive_budget.py:73,84,102-103,117-119,143,158,194,237,249` — test data with f-string belief IDs.

This pattern does not cover common dictionary-driven access such as:

- `dict[key]`
- `dict.get(key)`
- `setdefault(...)`
- `defaultdict(...)`
- `**kwargs` unpacking
- `setattr(obj, key, value)`
- `vars(...)`

So the current search is useful but incomplete for dictionary-driven key construction.

## What is missing from the observations

- The `%` results are truncated: only 30 of 222 are shown.
- The `getattr` results are truncated: only 30 of 138 are shown.
- There is no evidence about where `method_name` in `reasons/api.py:188` comes from.
- There is no evidence about where `template` in `reasons/derive.py:541` comes from.
- There is no evidence about whether `updates` keys in `reasons/pg.py:2775` are validated or allowlisted.
- Searches for `__getattribute__`, `setattr`, `delattr`, `vars`, `dir`, `dict.get`, `setdefault`, `defaultdict`, `**kwargs`, `format_map`, and `string.Template` are not included.

## Topics to Explore

- [file] `reasons/derive.py` — Inspect line 541 where `template.format(...)` uses a variable template instead of an uppercase prompt constant; determine the source and trust boundary.
- [file] `reasons/api.py` — Review line 188’s `getattr(pg, method_name)(**kwargs)` dynamic dispatch and whether `method_name` is allowlisted.
- [file] `reasons/pg.py` — Review SQL construction around `%s` placeholders and line 2775 where `updates` keys become SQL column names.
- [general] `dynamic-attribute-and-key-access` — Search for `__getattribute__`, `setattr`, `vars`, `dict.get`, `setdefault`, `defaultdict`, and `**kwargs` to close gaps not covered by this scan.
- [general] `prompt-template-trust-boundaries` — Classify the 24 `.format(` prompt interpolations by whether the template and arguments are constants, user input, or model output.

## Beliefs

- `str-format-used-for-prompt-templating` — The `.format(` search finds 24 prompt interpolation calls; 23 use uppercase prompt constants and one uses a variable `template` at `reasons/derive.py:541`.
- `percent-search-captures-sql-placeholders` — The `%` search includes PostgreSQL `%s` placeholders in `reasons/pg.py` and non-`%`-operator formatting in `reasons/api.py:2549`, `reasons/api.py:4685`, and `reasons/cli.py:3395`.
- `no-globals-locals-or-dunder-getattr` — The codebase has zero matches for `globals()`, `locals()`, and `__getattr__` definitions.
- `dynamic-pg-dispatch-uses-getattr` — `reasons/api.py:188` dispatches to PostgreSQL methods via `getattr(pg, method_name)(**kwargs)`.
- `pg-updates-builds-sql-set-clauses-from-keys` — `reasons/pg.py:2775` constructs SQL set clauses by iterating over `updates` keys.
