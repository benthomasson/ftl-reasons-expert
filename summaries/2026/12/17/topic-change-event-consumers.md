---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: `grep_pubsub_code` only shows provider-side calls; identify actual `subscribe()` callers to assess who is affected by the SQLite-only rule.

`grep_pubsub_code` is not a code symbol in the observed repository. The `locate_grep_pubsub_code` result has **zero definitions and count 0**, so it appears to be a label for a grep/search that found provider-side pubsub usage, not a function you can call or inspect. The real provider-side pubsub API is in `reasons/pubsub.py`: `subscribe` is defined at `reasons/pubsub.py:38`, `unsubscribe` at `:50`, `has_subscribers` at `:61`, and `publish` around `:70`. The production integration point is `reasons/api.py:139`, where `pubsub.has_subscribers(db_path)` gates write-side pubsub work.

To find actual consumers, the useful observation is `grep_subscribe_call_sites`, pattern `\bsubscribe\s*\(`. It returns **27 matches**: 1 definition plus **26 actual `subscribe(...)` call sites**, all in `tests/test_pubsub.py`. There are **no production call sites** in the observed repo.

| Test area | `subscribe()` call sites |
|---|---|
| `TestSubscriberRegistry` | `tests/test_pubsub.py:80`, `:85`, `:92`, `:100`, `:114`, `:115`, `:122`, `:123`, `:132`, `:145`, `:146` |
| `TestApiIntegration` | `tests/test_pubsub.py:159`, `:173`, `:191`, `:208`, `:222`, `:235`, `:251`, `:266`, `:274`, `:288`, `:298`, `:299`, `:312`, `:327`, `:339` |

So the impact assessment is:

- **In-repo production code has no `subscribe()` callers.** Normal API writes only do pubsub work when `has_subscribers(db_path)` is true (`reasons/api.py:139`), so with no production subscriber the write-side pubsub path is effectively skipped.
- **The only in-repo affected consumers are tests in `tests/test_pubsub.py`** that register callbacks and assert event behavior.
- `reasons/pubsub.py` itself does not enforce SQLite storage. It treats `db_path` as an opaque scoping key in `_subscribers` (`reasons/pubsub.py:35`) and emits `ChangeEvent.db_path`. The SQLite-only rule is documented elsewhere, e.g. `README.md:226`, `CLAUDE.md:93`, and `.claude/skills/reasons/SKILL.md:268`.
- The observed test callers mostly use SQLite-style `.db` paths (`my.db`, `x.db`, `tmp_path / "test.db"`) or omit `db_path` for a global subscriber. Under a broad “SQLite, not markdown” rule they look compliant; under a stricter “only `reasons.db`” rule some test paths could need adjustment.
- **External or out-of-repo consumers cannot be assessed** from these observations. We do not see package exports or docs showing whether `reasons.pubsub.subscribe` is public API.

## Topics to Explore

- [file] `reasons/pubsub.py` — Confirms `subscribe`, `publish`, `has_subscribers`, and `db_path` scoping semantics directly.
- [function] `reasons/pubsub.py:subscribe` — The only observed `subscribe` definition; check whether it is exported as public API.
- [file] `reasons/api.py` — Shows the production provider-side gate at `:139` and how pubsub is triggered around writes.
- [file] `tests/test_pubsub.py` — Contains all 26 observed `subscribe()` callers and the behavior they expect.
- [general] `sqlite-only-rule-enforcement` — Need the exact rule and enforcement code; observations only show documentation mentions, not validation logic.

## Beliefs

- `grep-pubsub-code-is-not-a-symbol` — The `grep_pubsub_code` locate result has zero definitions and count 0.
- `subscribe-definition-is-in-reasons-pubsub` — The only observed `subscribe` definition is `reasons/pubsub.py:38`.
- `subscribe-callers-are-only-tests` — All 26 non-definition `subscribe(` call sites in the observation are in `tests/test_pubsub.py`.
- `api-write-path-checks-has-subscribers` — `reasons/api.py:139` gates write-side pubsub behavior with `pubsub.has_subscribers(db_path)`.
- `pubsub-treats-db-path-as-opaque-key` — `reasons/pubsub.py` stores `db_path` in `_subscribers` and contains no SQLite import or path validation in the observed content.
