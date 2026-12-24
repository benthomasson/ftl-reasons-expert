---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Trace `reasons/cli.py:3903` to see what inputs are available when source URLs are rewritten.

# Tracing `reasons/cli.py:3903`: inputs available when source URLs are rewritten

## Where line 3903 lands

The read window (lines 3850–3969 of this 4468-line file) is inside the argparse subcommand-construction block — a long run of `sub.add_parser(...)` calls. Counting from `start_line: 3850`, the `pin-sources` block maps as follows:

| Line (approx.) | Content |
|---|---|
| 3897 | `# pin-sources` comment |
| 3898 | `p = sub.add_parser("pin-sources", help="Pin source links to git commit SHA")` |
| 3899–3900 | `--force`: "Re-pin even nodes that already have a `pinned_sha`" |
| 3901–3902 | `--pin-urls`: "Rewrite source_url from branch URLs to SHA-pinned URLs" |
| 3903 | blank line closing the block |

So the trace lands **exactly at the close of the `pin-sources` subparser definition** — the command whose `--pin-urls` flag is the source-URL rewrite path. This is the parser surface only; the rewrite *implementation* is not in this window.

## Inputs available at the CLI level

The `pin-sources` parser defines exactly two arguments:

1. **`--force`** (`store_true`) — re-pin even nodes that already have a `pinned_sha`. The phrasing implies the default behavior *skips* already-pinned nodes.
2. **`--pin-urls`** (`store_true`) — the rewrite trigger: convert `source_url` from branch URLs to SHA-pinned URLs.

Two notable **absences**:

- **No positional node IDs.** Contrast `pin-update` (~3905), which requires `node_ids` positional args, and `pin-lines` (~3908), which takes `node_id`, `start`, `end`.
- **No `--visible-to` access-tag filter**, even though the neighboring commands in the same window all expose one (`export` at ~3852, `check-quotes` at ~3888, `search`, `compact`, `embed`). As defined, URL rewriting appears to be an unscoped, store-wide operation with no filtering input.

## Inputs available at the data level (inferred from siblings)

The handler isn't visible, but the surrounding pin/stale commands reveal the node state the rewrite consumes:

- **`source_url`** — the field being rewritten; the help text implies it holds branch-based URLs that get a SHA substituted in.
- **`pinned_sha`** — a stored per-node git commit SHA. Confirmed as a node field by three independent hints: `--force`'s help ("already have a pinned_sha"), `pin-update` ("Bump pinned_sha to current HEAD"), and `check-stale --git` ("reads its pinned text from the pinned commit").
- **Git repo / HEAD** — `check-stale --git` and `pin-sources` both lean on git; presumably the handler resolves the repo at runtime, but that's not visible here.

Also relevant: just above the window (3850–3851), the tail of an export-style parser defines `--source-repos` ("Source repository identifiers"), suggesting repo identity is tracked alongside nodes and may feed the URL→repo mapping during rewriting.

**Unresolved interaction:** whether `--pin-urls` alone rewrites URLs for *all* nodes or only for nodes being (re-)pinned under `--force`'s gating. That lives in the handler.

## A caveat on the observations: the greps are unreliable

Both greps returned zero matches, which is contradicted by the read itself — line ~3902 literally contains the string `source_url` (and `Rewrite`, capitalized, at the start of that help string). A case-sensitive grep for `rewrite` would miss `Rewrite`, but an empty result for `source_url` cannot be correct for this file. The greps were evidently scoped elsewhere or misapplied. Do **not** conclude from them that nothing in the codebase references `source_url` or the rewrite logic.

What's genuinely missing:

- The `pin-sources` handler implementation (URL patterns recognized as "branch URLs", the target pinned-URL format, which SHA is used, failure handling for non-matching URLs).
- The dispatch mechanism binding subparsers to handlers (`set_defaults(func=...)` or a dispatch dict, presumably in the unread ~500 lines after 3969).

## Topics to Explore

- [general] `pin-sources-dispatch` — Find where the `pin-sources` parser binds its handler (search for `set_defaults` or a dispatch table after the parser block); the URL-rewrite implementation and its true runtime inputs live there.
- [file] `reasons/cli.py` — Read lines ~3970–4468; the window ends mid-`similar` parser, and the remaining ~500 lines likely contain dispatch plus handler implementations for the whole pin family.
- [general] `node-source-fields` — The storage-layer schema for `source_url`, `pinned_sha`, and line pins; the rewrite's read/write set is defined there.
- [diff] `reasons/cli.py` — Git history for the `--pin-urls` introduction (e.g., `git log -S "pin-urls"`) to learn which branch-URL formats are recognized and what the pinned-URL output looks like.
- [general] `pinning-command-family` — The interplay between `pin-sources`, `pin-update`, `pin-lines`, `hash-sources`, and `check-stale` (~3854–3912): which command establishes `pinned_sha` and how the others consume it.

## Beliefs

- `pin-sources-defines-two-flags` — The `pin-sources` subparser in `reasons/cli.py` (~3898) defines exactly two arguments, `--force` and `--pin-urls`, both `store_true` flags with no positional arguments.
- `pin-urls-rewrites-source-url-to-sha` — Passing `--pin-urls` to `pin-sources` rewrites node `source_url` values from branch URLs to URLs pinned to a git commit SHA.
- `pin-sources-skips-pinned-nodes-by-default` — `pin-sources` only processes nodes lacking a `pinned_sha` unless `--force` is passed.
- `pin-sources-lacks-visible-to` — Unlike the export, check-quotes, search, compact, and embed subcommands, `pin-sources` exposes no `--visible-to` access-tag filter, so it takes no scoping input beyond `--force`.
- `pin-update-requires-node-ids-positional` — `pin-update` takes one or more positional `node_ids` and bumps each listed node's `pinned_sha` to the current git HEAD.
