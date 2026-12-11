---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Trace `reasons retract <id> --reason ...` to see how a retraction proposal becomes an actual `OUT` belief with `retracted_at` and propagation-log effects.

## Trace: `reasons retract <id> --reason ...`

The visible path is a **direct retraction mutation**, not a two-phase proposal/approval flow. The CLI forwards the node ID and reason straight into `api.retract_node`; the actual `OUT` state and `retracted_at` are applied inside the network object and then persisted by storage. The `PROPOSALS_SCHEMA` import in `reasons/api.py` suggests proposals exist elsewhere, but no proposal acceptance path appears in the observed retract command.

### 1. CLI receives the retract command

In the `reasons/cli.py` excerpt, `cmd_retract` does:

```python
result = api.retract_node(args.node_id, reason=args.reason or "", **_backend_kwargs(args))
```

So the `--reason` value is passed through as `reason`, and backend flags such as the SQLite DB path / PostgreSQL conninfo are handled by `_backend_kwargs`.

After the API call:

- If `result["changed"]` is false, the CLI prints `"{id} is already OUT"`.
- If changed, it prints `"Retracted {id}"`, then `_print_cascade(result)`.
- `_print_cascade` splits `result["went_out"]` and `result["went_in"]`.
- If `result["restoration_hints"]` exists, it prints hints for multi-premise justifications that went OUT with surviving premises.

This means the CLI’s contract expects `api.retract_node` to return at least:

- `changed`
- `went_out`
- `went_in`
- `restoration_hints`

The exact body of `api.retract_node` is not included in the observations.

### 2. API layer loads the network and persists changes

`reasons/api.py` uses the `_with_network(db_path, write=True)` context manager for write operations. The visible `_with_network` implementation:

- Loads a fresh `Network` from `Storage` for writes.
- Captures before-truth-values if pubsub subscribers exist.
- On successful `__exit__`, calls `self.store.save(self.network)`.
- Computes changed truth values and publishes pubsub events via `pubsub.compute_changes(...)` and `pubsub.publish(...)`.

The actual `api.retract_node` function is not shown, but this is the persistence boundary it should use. That boundary is what turns the in-memory retract into a saved node update and propagation-log rows.

### 3. Network mutation sets `OUT` and `retracted_at`

The visible timestamp writes are in `reasons/network.py`:

- `network.py:164` — `node.retracted_at = now`
- `network.py:170` — `node.retracted_at = now`
- `network.py:195` — `node.retracted_at = ""`

So retraction writes the timestamp on the target node, and restoration clears it. The exact retract method body is not shown, but these are the visible writes that make `retracted_at` part of the retracted belief.

The network also keeps an in-memory propagation audit trail:

- `network.py:24` — `self.log: list[dict] = []  # propagation audit trail`
- `network.py:928` — `"BFS propagation of truth value changes through dependents."`
- `network.py:995` — `"Record a propagation event."`

The retraction causes the target node to become `OUT`, then BFS propagation updates dependents. Each propagation event is recorded into the network log and later persisted by storage.

### 4. Storage persists `retracted_at`

SQLite:

- `reasons/storage.py:40` — node schema has `retracted_at TEXT DEFAULT ''`
- `reasons/storage.py:271` and `288` — `Storage.save` writes node fields including `node.retracted_at`
- `reasons/storage.py:65` — `propagation_log` table exists
- `reasons/storage.py:378` — inserts propagation events:
  ```sql
  INSERT INTO propagation_log (timestamp, action, target, value)
  ```
- `reasons/storage.py:502` — reads propagation history:
  ```sql
  SELECT timestamp, action, target, value FROM propagation_log ORDER BY rowid
  ```

PostgreSQL:

- `reasons/pg.py:37` — `retracted_at TIMESTAMPTZ`
- `reasons/pg.py:381`, `390`, `425` — update `retracted_at` on retraction/restoration paths
- `reasons/pg.py:61` — `rms_propagation_log` table
- `reasons/pg.py:3281` — inserts propagation log rows:
  ```sql
  INSERT INTO rms_propagation_log (domain_id, timestamp, action, target, value)
  ```
- `reasons/pg.py:1810` and `1820` — read propagation history

So the propagation-log effect is: the retraction mutation adds event rows to `propagation_log` / `rms_propagation_log` with `timestamp`, `action`, `target`, and `value`. The visible schema does **not** show a `reason` column in the propagation log. If `--reason` is persisted, it must be elsewhere, e.g. node metadata or an event payload, or it may only be used transiently.

### 5. Later reads round-trip `retracted_at`

The API serializes `retracted_at` in node dicts:

- `reasons/api.py:981`
- `reasons/api.py:1938`
- `reasons/api.py:4274`

And it restores it when loading node data:

- `reasons/api.py:2261`
- `reasons/api.py:2305`
- `reasons/api.py:4480`

The CLI also formats timestamp fields including `retracted_at` at `reasons/cli.py:578`.

### Summary

The effective trace is:

```text
reasons retract <id> --reason ...
  -> reasons/cli.py:cmd_retract
  -> api.retract_node(node_id, reason=...)
  -> _with_network(write=True)
  -> Network mutation sets truth value OUT and node.retracted_at = now
  -> BFS propagation through dependents
  -> network.log records propagation events
  -> Storage.save persists node.retracted_at and propagation_log rows
  -> API returns changed / went_out / went_in / restoration_hints
  -> CLI prints retraction and cascade
```

### What the observations do not prove

The exact `api.retract_node` body is missing, so we cannot confirm:

- Whether `--reason` is stored, and where.
- The exact propagation-log `action` string.
- The exact return shape beyond what `cmd_retract` consumes.
- Whether retraction is idempotent with respect to `retracted_at` when the node is already `OUT`.

## Topics to Explore

- [function] `reasons/api.py:retract_node` — Confirms how `reason` is handled and how `changed`, `went_out`, `went_in`, and `restoration_hints` are produced.
- [file] `reasons/network.py` — Inspect retract/restore methods around lines 140-200 and propagation BFS/record-event logic around lines 928-1000.
- [function] `reasons/cli.py:cmd_retract` — Confirms `--reason` parsing and backend dispatch through `_backend_kwargs`.
- [file] `reasons/storage.py` — Confirms transaction ordering between node updates and `propagation_log` inserts.
- [general] `retraction-reason-persistence` — Determine whether `--reason` is stored in node metadata, propagation events, or discarded after the API call.

## Beliefs

- `cli-retract-forwards-reason-to-api` — `cmd_retract` in `reasons/cli.py` calls `api.retract_node(args.node_id, reason=args.reason or "", **_backend_kwargs(args))`.
- `retracted-at-set-and-cleared-in-network` — `reasons/network.py` sets `node.retracted_at = now` at lines 164 and 170 and clears it to `""` at line 195.
- `propagation-log-omits-reason-column` — SQLite inserts `timestamp, action, target, value` at `reasons/storage.py:378`, and PostgreSQL inserts `domain_id, timestamp, action, target, value` at `reasons/pg.py:3281`; neither visible insert includes a `reason` field.
- `write-context-saves-network-and-publishes` — `_with_network(write=True)` in `reasons/api.py` calls `Storage.save(self.network)` and publishes computed pubsub changes on successful exit.
- `retracted-at-roundtrips-through-api` — API serialization includes `retracted_at` at `reasons/api.py:981` and `1938`, and load code restores it at `reasons/api.py:2261` and `2305`.
