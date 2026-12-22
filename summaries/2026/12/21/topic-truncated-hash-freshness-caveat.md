---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: the summary arithmetic treats `truncated_hash` entries as "fresh" (`fresh = checked - len(stale) - len(moved)`), which can overstate freshness; worth understanding before trusting the "N fresh" number.

# Why "N fresh" can quietly include unverified nodes

## The number is a residual, not a count

The headline of the stale summary is not computed by counting nodes that were *verified* unchanged. It's computed by subtraction (`reasons/cli.py:1187`):

```python
fresh = result["checked"] - len(stale) - len(moved)
```

Anything that was "checked" but didn't land in the `stale` or `moved` buckets is, by elimination, declared fresh. That makes the number only as honest as the bucket classification two lines earlier (`reasons/cli.py:1158–1159`):

```python
truncated = [i for i in result["stale"] if i.get("reason") == "truncated_hash"]
stale     = [i for i in result["stale"] if i.get("reason") != "truncated_hash"]
```

`truncated_hash` entries are explicitly pulled **out** of `stale` — and then, in every observed line, never subtracted from anything. They fall into the residual and become "fresh". Neither summary print (`cli.py:1189`, `cli.py:1192`) mentions the truncated bucket.

## What a `truncated_hash` result actually means

In `check_stale()` (`reasons/check_stale.py`), the decision bottoms out just above the git-aware section (the result dict's reason string is confirmed at `check_stale.py:313`):

```python
current_hash = hash_file(path)
unchanged = current_hash == node.source_hash or (
    len(node.source_hash) == 16 and current_hash.startswith(node.source_hash))
...
if current_hash != node.source_hash:
    if len(node.source_hash) == 16 and current_hash.startswith(node.source_hash):
        if upgrade_hashes:
            node.source_hash = current_hash   # upgraded in place, no result emitted
            upgraded += 1
            continue
        results.append({..., "reason": "truncated_hash"})   # :313
        continue
    results.append({..., "reason": "content_changed"})
```

So a `truncated_hash` result means: *the stored hash is a legacy 16-hex-char (64-bit) value, and the current full SHA-256 starts with it.* Three consequences:

1. **It's an inference, not a verification.** Full-hash equality is a strict check; a 64-bit prefix match is overwhelmingly strong evidence of identical content (2⁻⁶⁴ per comparison for organic edits) — but it is not the same claim, and with the truncated stored hash it *cannot* be made strict.
2. **It only fires when `upgrade_hashes=False`.** With the flag on, the hash is silently upgraded, no result is emitted, and the node counts as fresh *and* becomes strictly verifiable going forward. So the `truncated_hash` reason exists specifically to tell the caller "your stored hash is truncated — run the upgrade." That's the maintenance signal.
3. **The same prefix rule gates pinned-line checks.** The `unchanged` flag (computed just above `check_stale.py:296`) treats a prefix match as "file unchanged," and `if pinned and lines_hash and not unchanged:` is what triggers `locate_pinned_lines`. For a pinned node with a truncated source hash, the pinned-lines freshness also rides entirely on the 64-bit prefix — the lines-hash comparison is skipped.

`reasons/pg.py:910` emits the identical reason, so both backends feed the same CLI summary.

## How this overstates freshness

- **Verified and assumed fresh are printed with the same word.** A network where 95 of 100 nodes carry truncated hashes that prefix-match reports "95 fresh, 0 moved, 5 stale" — on screen indistinguishable from a fully migrated, fully verified network. The "run `--upgrade-hashes`" signal that `check_stale` deliberately surfaces is exactly what `cli.py:1158–1159` filters away, and nothing observed puts it back.
- **The adversarial edge is real.** A 64-bit SHA-256 prefix collision is craftable with serious (not nation-state-only) compute. Full 256-bit equality is not. In a tampering threat model, "fresh by prefix" is a genuine weakening — the one scenario where a truncated node counted fresh is actually stale.
- **The arithmetic is structurally fragile.** Because fresh is a residual, *any* result category the CLI forgets to classify silently inflates it. `truncated_hash` is the live example; `source_deleted` (see `tests/test_check_stale_issue25.py`) lands in stale only by virtue of its reason string. The next warning-shaped reason added to `check_stale.py` or `pg.py` must be handled in `cli.py` in lockstep — with two producer sites to keep in sync.

Note what this does **not** hide: a genuinely changed file fails the prefix match and is reported `content_changed`. So the overstatement is about the *level of verification behind the word "fresh"*, not about missed edits (outside the adversarial case).

## Design intent and test posture

The engine is deliberate about the semantics: `tests/test_check_stale.py:235` is literally named `test_prefix_hash_treated_as_fresh`, and `:261` asserts the result is surfaced as `truncated_hash` rather than silently passed. So the design at the `check_stale` layer is "prefix match ⇒ treat as fresh, **but tell the caller the hash is truncated**." The CLI summary keeps the first half of that contract and drops the second. And nothing pins this summary behavior: the grep for `checked - len` returns **zero** matches anywhere, including tests. The "N fresh" arithmetic is untested.

## What the observations don't show

- **`cli.py` lines ~1160–1186**: where `moved` is defined (presumably a `lines_moved` filter) and whether `stale` is re-narrowed to exclude moved entries. As written at :1159, `stale` still contains `lines_moved` results (the `check_stale` docstring says results "include the `lines_moved` entries, which are not stale") — if it isn't re-filtered, `moved` is subtracted twice and fresh is *under*stated. Also unknown: whether the `truncated` list is ever printed (a line saying "truncated hashes" without the literal `truncated_hash` would not have matched the greps).
- **How `result["checked"]` is computed** (the API wrapper — tests call `api.check_stale(...)` and get a dict with `lines_unhashed` etc.). If `checked` includes IN nodes with a source but *no stored hash* — which `check_stale` skips without a result — those never-checked nodes also leak into the residual "fresh", a larger overstatement than the truncated one.
- **The bodies of `tests/test_stale.py:235/261` and the context around `pg.py:910`** (parity of the Postgres upgrade path).

## Topics to Explore

- [file] `reasons/cli.py` — Read the full summary command (lines ~1150–1195) to see how `moved` is derived, whether `stale` is re-filtered, whether `truncated` is ever surfaced, and what `result` actually contains.
- [function] `reasons/check_stale.py:check_stale` — The complete decision tree: which branches emit results vs. silently `continue` (fresh, `upgraded`, sha-bumped), and how the `unchanged` prefix rule gates `locate_pinned_lines` for pinned nodes.
- [function] `reasons/api.py:check_stale` — The wrapper that builds `result` (`checked`, `stale`, `lines_unhashed`, …); it defines what "N fresh of M checked" actually denominates.
- [file] `reasons/pg.py` — The Postgres twin emitting `"truncated_hash"` at line 910; confirm reason parity and upgrade semantics so the CLI summary stays correct across backends.
- [general] `truncated-hash-provenance` — Where 16-char source hashes come from (legacy storage or importers) and how `--upgrade-hashes` migrates them; this sizes the hidden "assumed fresh" bucket in real databases.

## Beliefs

- `truncated-hash-requires-prefix-match` — `check_stale` reports `truncated_hash` (reasons/check_stale.py:313, reasons/pg.py:910) only when the stored hash is exactly 16 hex chars and the current full SHA-256 starts with it; any other mismatch is reported as `content_changed`.
- `summary-fresh-count-absorbs-truncated-hash` — reasons/cli.py:1159 excludes `truncated_hash` from the `stale` list, and the arithmetic at :1187 (`fresh = checked - len(stale) - len(moved)`) never subtracts the truncated bucket, so those nodes are counted as fresh.
- `upgrade-hashes-prevents-truncated-hash-result` — With `upgrade_hashes=True`, a prefix-matching truncated hash is replaced by the full hash in place and emits no result (only the `upgraded` counter moves), so the `truncated_hash` reason appears only when the flag is off.
- `prefix-match-prevents-pinned-lines-verification` — The `unchanged` flag in `check_stale` treats a 16-char prefix match as an unchanged file, which skips the `locate_pinned_lines` check for pinned nodes that have a lines hash.
- `check-stale-results-contain-moved-entries` — The results list returned by `check_stale` includes `lines_moved` entries (per its docstring), so the CLI summary must carve them out separately or the fresh count is miscomputed.
