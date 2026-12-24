---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Decide whether `metadata["verified_at"]` is legacy pin-review metadata, a bug, or a value that should be backfilled into `node.verified_at`.

# Verdict: intentional pin-review metadata (with a naming collision) — but two decisive artifacts are missing

**Short answer:** The evidence most strongly supports `metadata["verified_at"]` being **deliberate pin-review metadata** — a compound record stored alongside `pinned_sha` by the staleness-check feature — rather than a typo-level bug or a backfill candidate. However, the observations are **insufficient to fully rule out the "missed migration" reading**, because the two artifacts that would settle it (`reasons/verify.py` and the full function behind `check_stale.py:599`) were never retrieved. Details below.

## There are two distinct mechanisms sharing one name

| | First-class `node.verified_at` | `metadata["verified_at"]` |
|---|---|---|
| **Declared** | `reasons/__init__.py:48` (`verified_at: str = ""`), threaded through the Network constructor at `reasons/network.py:84` and `:112` | Ad-hoc dict key, no declaration |
| **Schema** | Real column: `reasons/storage.py:39` (`verified_at TEXT DEFAULT ''`), `reasons/pg.py:36` (`verified_at TIMESTAMPTZ`) | Lives inside the serialized `meta_json` blob (`storage.py:444`) |
| **Written by** | *No direct writer appears anywhere in the 46 matches.* A stamping path is only implied: `cli.py:2599` warns `failed to stamp verified_at` from `result['stamp_failed']`, and the `ts_col` loops at `pg.py:2359`, `storage.py:169`, `pg.py:140` could be `setattr`/UPDATE-style writers | `check_stale.py` only: lines 273, 328, 629, 694, 754 |
| **Read by** | `api.py:980`, `api.py:1937`; CLI display loop `cli.py:578`; round-tripped by `storage.py:271/287/461`, `pg.py:683–732`, `pg.py:1348–1376` | **No literal reader anywhere in the matches** |
| **Format** | Empty-string default (SQLite) / TIMESTAMPTZ formatted via `_fmt_ts` (`pg.py:732`, `:1376`) | `date.today().isoformat()` — date-only strings |
| **Semantics** | One of five lifecycle timestamps: `created_at, updated_at, reviewed_at, verified_at, retracted_at` (`storage.py:169`, `pg.py:683`) | "The pinned source lines were confirmed unchanged on this date" — paired with `pinned_sha` |

The key semantic evidence is the docstring at `check_stale.py:599`: **"Stores pinned_sha and verified_at in node metadata. Also backfills…"** (truncated). This documents a *compound provenance record*: the verification date is bound to a specific content hash. That matches the README's description of `pin-lines` (line 190: pin a node to source lines and store a hash) and `check-stale` (line 188: staleness is judged per pinned lines). The first-class column, by contrast, belongs to the belief-lifecycle family alongside `reviewed_at` and `retracted_at`.

## The reader/writer asymmetry is the crux

Across all 46 occurrences of the pattern:

- Every reference outside `check_stale.py` points at the **first-class field/column**.
- All six `check_stale.py` occurrences are **writes** to the metadata key (plus the docstring). Nothing literally reads `metadata["verified_at"]` back — so within the repo it appears **write-only**, consumed only implicitly if metadata is exported wholesale.
- Conversely, **nothing visibly assigns to `node.verified_at`**. The `col`/`ts_col` iteration loops (`storage.py:169`, `pg.py:140`, `pg.py:2359`) could be dynamic writers, readers, or normalizers — the grep only captured the tuple lines, not the loop bodies.

## Scoring the three hypotheses

**1. Legacy pin-review metadata — plausible, unproven.** The changelog (0.1.0 → 0.18.0) never mentions `verified_at`, `pin-lines`, or a verify command, so it can't order the two mechanisms. Note also that the `backfill|migrat|legacy` search returning **zero matches is unreliable**: `check_stale.py:599` literally says "Also backfills" and CLAUDE.md documents `backfill-hashes`. That search was evidently scoped to the wrong files (probably the 3-line `reasons_lib/` shims, consistent with the other shim-only observations) and should not be treated as evidence of absence.

**2. Bug — unlikely at the typo level, real at the integration level.** Six write sites across multiple functions plus an explicit docstring is systematic, deliberate code — not an accidental `metadata[...]` instead of `node.verified_at`. But there is a genuine smell: after `check-stale` verifies a node, `reasons show` (backed by `api.py:980`) still reports `verified_at: ""` because the write went to metadata. Whether that's a bug depends entirely on whether the two concepts are supposed to be the same — which is exactly what's missing.

**3. Backfill candidate — only if the concepts are unified, and there are obstacles.** Semantically, copying a pin-verification date into the lifecycle column would detach it from the `pinned_sha` it attests to. Practically, the formats differ (date-only strings vs. TIMESTAMPTZ/`_fmt_ts`), so a backfill needs normalization. The project does have an established backfill idiom (`backfill-hashes` command per CLAUDE.md), so it wouldn't be foreign — but nothing observed indicates one is *intended* for this key.

## What the observations can't tell us (missing evidence)

1. **`reasons/verify.py` contents.** The shim `reasons_lib/verify.py` proves this module exists, yet it has *zero* `verified_at` matches — odd for a module named "verify." If it implements the stamping behind `cli.py:2599`'s `stamp_failed`, the two-concepts story is confirmed. If nothing anywhere stamps the column, the bug hypothesis strengthens sharply.
2. **The full function at `check_stale.py:599`.** "Also backfills…" *what*? `pinned_sha`? The column? This single sentence may settle everything.
3. **Any reader of `metadata["verified_at"]`** — `tests/test_check_stale.py` (listed in CLAUDE.md), `reasons/metadata.py` (the real module behind the shim, also not retrieved), or export filtering (changelog 0.16.0 mentions internal metadata keys like `_retracted` being filtered).
4. **The bodies of the loops at `storage.py:169`, `pg.py:140`, `pg.py:2359`** — write, stamp, or normalize?
5. **Git history** dating the column (`storage.py:39`, `pg.py:36`) against the metadata writes.

**Practical recommendation:** treat the two as distinct concepts until proven otherwise, and treat the *naming collision* as the actual defect. Do not backfill until you've read `reasons/verify.py` and the function at `check_stale.py:599`.

---

## Topics to Explore

- [file] `reasons/verify.py` — The real module behind the `reasons_lib/verify.py` shim; almost certainly implements the `verified_at` stamping whose failures `cli.py:2599` reports, and would settle whether the lifecycle column has a writer independent of `check_stale.py`
- [file] `reasons/metadata.py` — The real module behind the other shim; likely defines sanctioned metadata keys and export filtering (changelog 0.16.0), determining whether `metadata["verified_at"]` is an intentional contract or incidental bookkeeping
- [file] `reasons/check_stale.py` — Read lines ~560–760 in full: the docstring at 599 ("Stores pinned_sha and verified_at in node metadata. Also backfills…") and surrounding functions reveal the pin-review record's intended semantics and what the "backfill" refers to
- [file] `tests/test_check_stale.py` — CLAUDE.md lists it among the 211 tests; assertions (or absence of assertions) on `metadata["verified_at"]` encode the intended contract better than the implementation does
- [general] `verified-at-provenance` — Git history ordering: did the `verified_at` column (`storage.py:39`, `pg.py:36`) land before, alongside, or after check_stale's metadata writes? This distinguishes "legacy" from "parallel design" from "missed migration"

## Beliefs

- `check-stale-writes-verified-at-to-metadata-not-column` — Every `verified_at` write in `reasons/check_stale.py` (lines 273, 328, 629, 694, 754) targets `node.metadata["verified_at"]`; the module never assigns the first-class `node.verified_at` field.
- `node-verified-at-is-a-lifecycle-column` — `verified_at` is a real schema column in both backends (`storage.py:39` SQLite TEXT, `pg.py:36` Postgres TIMESTAMPTZ) and one of the created/updated/reviewed/verified/retracted lifecycle timestamps surfaced by `api.py:980,1937` and `cli.py:578`.
- `metadata-verified-at-has-no-literal-reader` — Across all 46 occurrences of the pattern, no code literally reads `metadata["verified_at"]`; every observed read of a verification timestamp uses the first-class field.
- `pin-review-couples-pinned-sha-and-verified-at` — The docstring at `check_stale.py:599` documents `pinned_sha` and `verified_at` as a single compound record stored together in node metadata, binding the verification date to a specific content hash.
- `cli-warns-on-verified-at-stamp-failure` — `cli.py:2599` prints a warning listing node IDs from `result["stamp_failed"]` when a bulk `verified_at` stamping operation partially fails, proving a stamping path for the field exists that is disjoint from `check_stale.py`'s metadata writes.
