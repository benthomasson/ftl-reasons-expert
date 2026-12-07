---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Determine the exact suffix pattern used for duplicate slugs and whether it is deterministic/stable across builds.

## Exact duplicate-slug suffix pattern

The collision logic is in `reasons/build_wiki.py:build_wiki` at lines 260–269:

```python
used_slugs: dict[str, str] = {}
label_to_file: dict[str, str] = {}
for label in groups:
    slug = _page_name(label)
    if slug in _RESERVED_SLUGS:
        slug = f"{slug}-topic"
    while slug in used_slugs:
        slug = f"{slug}-2"
    used_slugs[slug] = label
    label_to_file[label] = slug + ".md"
```

So the exact behavior is:

1. `_page_name(label)` lowercases the label, replaces non-alphanumeric runs with `-`, strips leading/trailing `-`, and falls back to `other`.
2. If the resulting slug is exactly `index`, it is first rewritten to `index-topic` via `_RESERVED_SLUGS`.
3. If the candidate slug is already used, the loop repeatedly appends the literal suffix `-2` to the *current candidate* until it is unused.
4. The first non-colliding occurrence of a base slug gets the unsuffixed filename, except for the reserved `index` case.

This means the suffix pattern is **not** `-2`, `-3`, `-4`, etc. It is repeated `-2` appending:

- `foo`
- `foo-2`
- `foo-2-2`
- `foo-2-2-2`
- …

The loop is:

```python
while slug in used_slugs:
    slug = f"{slug}-2"
```

So if `foo-2` is already occupied by another label’s sanitized slug, a second `foo` collision can jump to `foo-2-2` immediately.

## Determinism and stability

For a fixed `groups` insertion order, the result is deterministic: the same labels in the same order produce the same `label_to_file` mapping.

However, **`build_wiki` does not guarantee build-to-build stability** because the slug-assignment loop iterates over `groups` in its existing insertion order:

```python
for label in groups:
```

It does not sort labels before assigning slugs. The later index rendering does sort groups for display:

```python
for label in sorted(groups, key=lambda l: (-len(groups[l]), l)):
```

but that sorting happens after `label_to_file` has already been populated, so it does not affect filename suffixes.

Therefore:

- If the caller always supplies `groups` in the same order, duplicate slug assignment is stable.
- If upstream group construction order changes, which label receives `foo.md` versus `foo-2.md` can change.
- The code shown is insufficient to prove build-to-build stability across all callers; you would need to inspect how `groups` is constructed upstream, especially `_assign_topics` and the CLI/API pipeline.

Also note: `duplicate_of` metadata is unrelated to filename collision handling. The `duplicate_of` metadata is rendered into page content at `reasons/build_wiki.py` around lines 62–63, but it does not influence slug suffixes.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Contains `_page_name`, reserved-slug handling, and the collision loop at lines 260–269.
- [function] `reasons/build_wiki.py:_assign_topics` — Builds the `groups` dict and therefore influences insertion order used by slug assignment.
- [file] `tests/test_build_wiki.py` — Has collision-related tests, but the duplicate-slug test currently checks file count rather than exact suffix mapping.
- [general] `groups-ordering-upstream` — Need to inspect CLI/API callers to determine whether topic groups are sorted before `build_wiki`, which determines real build-to-build stability.
- [file] `reasons/network.py` — Uses different incrementing suffix schemes for nogoods/challenges, useful as a contrast to this repeated `-2` pattern.

## Beliefs

- `duplicate-slug-suffix-is-repeated--2` — For filename collisions, `build_wiki` repeatedly appends `-2` to the current slug until it is unused, rather than using `-2`, `-3`, `-4`.
- `reserved-index-slug-maps-to-index-topic` — A sanitized label equal to `index` is rewritten to `index-topic` before collision handling.
- `duplicate-slug-assignment-depends-on-groups-insertion-order` — Which label receives the unsuffixed slug depends on iteration order of the `groups` dict because slug assignment does not sort labels.
- `index-sorting-does-not-affect-slug-assignment` — The sorted index-rendering loop runs after `label_to_file` is populated and therefore does not change filename suffixes.
- `duplicate-of-metadata-does-not-drive-slug-suffixes` — `duplicate_of` metadata is rendered as page text and is separate from filename collision handling.
