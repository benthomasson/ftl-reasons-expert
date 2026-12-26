---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Surfaces the commit messages and dates for both `feature/network-cache` and `ClusterCache`; the fastest way to confirm whether the cache work was deliberate and when it landed.

# Surfacing Commit Messages and Dates for the Cache Work

## First: these are two different caches

Before running any git commands, disambiguate what you're actually dating — the question names two unrelated caching mechanisms:

1. **The network cache** — `_network_cache`, `_with_network`, and `clear_network_cache` in `reasons/api.py`. This is an in-memory cache of `Network` objects keyed by db path, with mtime-based invalidation. It's exercised by `tests/test_network_cache.py` and is almost certainly what the `feature/network-cache` branch delivers.
2. **`ClusterCache`** — defined at `reasons/cluster.py:34`. This is an *embedding* cache for the clustering feature, threaded through `reasons/cluster.py` (lines 99–231), `reasons/derive.py` (lines 198, 456 — the docstringed `cluster_cache` parameter), `reasons/cli.py` (1886–1888), and `reasons/api.py` (5816–5830).

Because one is a **branch** and the other is a **symbol**, they need different git lookups: branches take `git log <ref>`, symbols take pickaxe (`git log -S`) or `git blame`.

## What the observations already pin down

- **The branch tip SHA is known**: `4af7e26754d8cd7d567b327dcb9ed56fe8271c54`, agreed on by both `.git/packed-refs:26` and `.git/FETCH_HEAD:27`. `FETCH_HEAD` marks it `not-for-merge` from `github.com:benthomasson/ftl-rea(sons)` — so the branch was fetched but not merged at last fetch.
- **History is fully local**: `.git/objects/` and `.git/logs/` (including `logs/HEAD` and `logs/refs/`) exist with 300+ entries, so commit messages and dates are recoverable offline — nothing needs fetching.
- **The changelog is a dead end for dating**: `CHANGELOG.md`'s newest entry is 0.18.0 (2026-04-25) and contains *no* mention of either cache. (It also skips 0.11.0 entirely — it's not exhaustive.)
- **A subtlety worth checking**: the working tree *already contains* the network cache (`tests/test_network_cache.py` imports `_with_network` from `reasons.api`) and all `ClusterCache` wiring. So either the branch was merged, or the work landed on the default branch and `feature/network-cache` is parallel/stale.

## The fastest path

**For `feature/network-cache`** (SHA already in hand):

```bash
# Tip commit: message, author, dates — one command
git show --no-patch --format="%H%n%an %ad%n%s%n%b" --date=iso 4af7e26

# Full branch history
git log --format="%h %ad %s" --date=short origin/feature/network-cache

# Settles merge status: empty output = branch is fully contained in HEAD
git log --oneline HEAD..origin/feature/network-cache
```

**For `ClusterCache`** (symbol, not a ref):

```bash
# Oldest pickaxe hit = the introduction commit
git log --reverse -S "class ClusterCache" \
  --format="%h %ad %an %s" --date=short | head -1

# One-liner alternative: blame the definition line directly
git blame -L 34,34 reasons/cluster.py

# When it was wired into the callers
git log -S "ClusterCache" --format="%h %ad %s" --date=short \
  -- reasons/api.py reasons/cli.py reasons/derive.py
```

**For "when the network cache landed"**, the test file is the birth certificate:

```bash
git log --diff-filter=A --format="%h %ad %s" --date=short -- tests/test_network_cache.py
```

Fallback without git porcelain: `cat .git/logs/HEAD` and `git reflog show origin/feature/network-cache` carry raw local timestamps for when refs moved.

## Reading "deliberate" off the result

Once you have the commits, weigh these signals — several are already visible in the observations:

- **Tests co-located with implementation**. `tests/test_network_cache.py` is 214 lines with a designed invalidation contract: `test_read_populates_cache`, `test_cached_read_skips_storage`, `test_write_loads_fresh`, `test_write_updates_cache`, `test_external_modification_invalidates_cache`, `test_clear_cache_specific_path`, `test_clear_cache_all`. Accidental code doesn't ship with a per-path clearing test.
- **Documented API surface**. `cluster_cache: Optional ClusterCache for embedding reuse across rounds` (`reasons/derive.py:198, 456`) and `cache: optional ClusterCache for embedding reuse` (`reasons/cluster.py:99, 212`) are docstringed parameters — intentional design, not incidental.
- **Branch naming discipline**: the `feature/` prefix is already an established convention here.
- **Commit message style**: the changelog uses `(#38, PR #42)` references; if the cache commits carry PR references, they went through review.

## What the observations don't give you

- **No actual `git log`/`git show` output was captured** — the commit messages, authors, and dates (the actual payload you want) are still unknown. The observations proved they're *retrievable*, not what they say.
- `.git/HEAD` and the local branch list weren't read, so we can't confirm the current branch or whether `4af7e26` is an ancestor of HEAD.
- The `FETCH_HEAD` repo URL is truncated (`ftl-rea…`, presumably `ftl-reasons` per the changelog's 0.3.0 PyPI note).
- Lines 120–214 of `tests/test_network_cache.py` are unread.

**Bottom line**: two commands get you ~90% of the answer — `git show 4af7e26` for the branch tip, and `git log --reverse -S "class ClusterCache" | head -1` for the class introduction — with `--diff-filter=A` on the two test files anchoring the landing dates.

## Topics to Explore

- [diff] `HEAD...origin/feature/network-cache` — Three-dot diff plus `git log HEAD..origin/feature/network-cache` settles merge status and shows exactly what the branch carries beyond the current checkout in one shot.
- [function] `reasons/api.py:_with_network` — The context manager implementing the network cache; blaming it dates the implementation commits independently of the branch.
- [file] `reasons/cluster.py` — Home of `ClusterCache` (line 34) and its usage sites (lines 99–231); `git blame -L 34,34` here yields the class's introduction commit.
- [file] `tests/test_network_cache.py` — The 214-line suite encoding the cache's invalidation contract; its file-addition commit anchors when the feature landed.
- [repo] `github.com:benthomasson/ftl-reasons` — The remote named in `FETCH_HEAD:27`; its PR history for `feature/network-cache` documents review and deliberate intent.

## Beliefs

- `network-cache-branch-tip-is-4af7e26` — Both `.git/packed-refs:26` and `.git/FETCH_HEAD:27` record `feature/network-cache` at commit `4af7e26754d8cd7d567b327dcb9ed56fe8271c54`, fetched not-for-merge from `benthomasson/ftl-reasons`.
- `clustercache-is-separate-from-network-cache` — The codebase contains two unrelated caches: `ClusterCache` (`reasons/cluster.py:34`, embedding reuse for clustering) and `_network_cache` via `_with_network` (`reasons/api.py`, in-memory `Network` objects keyed by db path).
- `clustercache-is-instantiated-in-api-and-cli` — `ClusterCache` is constructed in `reasons/api.py:5830` and `reasons/cli.py:1888` and exposed as the documented `cluster_cache` parameter in `reasons/derive.py:198` and `:456`.
- `mtime-change-invalidates-network-cache` — `_with_network` bypasses or refreshes its cached `Network` when the db file's mtime changes or when opened with `write=True` (per `test_external_modification_invalidates_cache` and `test_write_loads_fresh`).
- `changelog-omits-both-caches` — `CHANGELOG.md`'s newest entry is 0.18.0 (2026-04-25) and mentions neither cache, so landing dates must come from git history rather than release notes.
