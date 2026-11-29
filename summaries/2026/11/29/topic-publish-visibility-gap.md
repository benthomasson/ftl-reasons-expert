---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: determine whether `reasons/pubsub.py` (live publish) is a leakage path that `--visible-to` does not cover

## Verdict

Yes — **`reasons/pubsub.py` is an unfiltered in-process event path**. If a subscriber consumes live change events, it can receive node IDs and truth-value transitions for nodes that `--visible-to` would otherwise hide. The `--visible-to` read filter does **not** apply to `pubsub.publish`.

Important qualifier: this is **in-process pub/sub**, not a CLI/API read endpoint. So it is not automatically a remote leakage path. It becomes a leakage path if any subscriber feeds a model, UI, log, or external system while using `pubsub` as its data source.

## Why it is not covered by `--visible-to`

`visible_to` is implemented as a filter on read methods in `reasons/pg.py`, e.g.:

- `get_status(..., visible_to=None)` at `reasons/pg.py:649`
- `show_node(..., visible_to=None)` at `reasons/pg.py:678`
- `search(..., visible_to=None, ...)` at `reasons/pg.py:736`
- `lookup(..., visible_to=None, ...)` at `reasons/pg.py:940`
- `export_network(visible_to=None)` at `reasons/pg.py:1342`

Those methods check `_is_visible(meta, visible_to)` before returning restricted nodes.

The pubsub path is different:

- `ChangeEvent` in `reasons/pubsub.py` contains only:
  - `type`
  - `node_id`
  - `old_truth_value`
  - `new_truth_value`
  - `db_path`

It does **not** contain `access_tags`, metadata, or any visibility context.

- `subscribe(callback, db_path=None)` in `reasons/pubsub.py` scopes subscriptions only by database path, not by access tags.

- `publish(events, db_path)` in `reasons/pubsub.py:70` dispatches to all global subscribers plus all subscribers for that `db_path`. There is no `visible_to` parameter and no access check.

- `compute_changes(...)` diffs raw before/after truth-value snapshots and emits every changed `node_id`. It has no metadata or access-tag information to filter on.

- The API wires this into writes at `reasons/api.py:139`, `reasons/api.py:155`, and `reasons/api.py:158`:

  ```python
  if write and pubsub.has_subscribers(db_path):
      ...
      events = pubsub.compute_changes(...)
      ...
      pubsub.publish(events, db_path)
  ```

So live pubsub events expose **existence and truth-value changes** for all changed nodes in the transaction, regardless of `access_tags`.

## Important naming confusion

There is a CLI command named `publish` with a `--visible-to` option:

- `reasons/cli.py:3618` defines the `publish` parser.
- `reasons/cli.py:3626` adds `--visible-to`.
- `reasons/cli.py:1020` defines `cmd_publish`, which calls `api.publish_hf(...)`.

That `--visible-to` applies to **HuggingFace publish/export**, not to `reasons/pubsub.py` live publish.

So:

- `publish_hf --visible-to` → filtered export.
- `pubsub.publish(...)` → unfiltered live change event bus.

They share the word “publish” but are unrelated paths.

## What is and is not leaked

The pubsub event does **not** include node text, source metadata, or justification details.

But it does include:

- restricted node IDs,
- old/new truth values,
- database path,
- timing of changes.

For many access-control models, node existence and status transitions are themselves sensitive. So this is still a meaningful leakage surface if the subscriber is less trusted than the database reader.

## Missing from the observations

The observations do not show actual `subscribe(...)` call sites outside tests. That is the key missing piece for determining whether this is a real data-exfiltration path in the product.

We also do not see the full body of the `_with_network` wrapper in `reasons/api.py`, only the relevant calls around lines `139–158`. The available code is enough to conclude that the bus itself is unfiltered, but not enough to prove any specific subscriber leaks data externally.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the `_with_network` wrapper around lines 139–158 to confirm the snapshot scope and whether writes can be invoked from restricted contexts.
- [function] `reasons/api.py:publish_hf` — Verify that HuggingFace publish uses `export_network(visible_to=...)` and is unrelated to `pubsub.publish`.
- [general] `pubsub-subscribers` — Search for `pubsub.subscribe(...)` call sites to see whether any subscriber feeds a model, UI, log, or external channel.
- [function] `reasons/pubsub.py:compute_changes` — Confirm that change events contain no access-tag or metadata fields that could support filtering.
- [file] `tests/test_pubsub.py` — Check that pubsub tests do not exercise `visible_to` or `access_tags`, which explains the coverage gap.

## Beliefs

- `pubsub-change-event-lacks-access-tags` — `ChangeEvent` contains only `type`, `node_id`, `old_truth_value`, `new_truth_value`, and `db_path`; it has no `access_tags` or `visible_to` field.
- `pubsub-publish-has-no-visible-to-filter` — `reasons/pubsub.py:publish` dispatches events to global and `db_path`-scoped subscribers without any access filtering.
- `pubsub-emission-is-post-save` — `reasons/api.py` computes and publishes pubsub events after a successful write transaction when subscribers exist.
- `cli-publish-visible-to-is-hf-export` — The CLI `publish --visible-to` option maps to `api.publish_hf`/`export_network`, not to `pubsub.publish`.
- `visible-to-is-read-time-filter` — `visible_to` is implemented on read methods in `reasons/pg.py` and is not part of the pubsub subscription or publish API.
