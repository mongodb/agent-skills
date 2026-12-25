# Pipeline Patterns Reference

**Working examples:** [ASP_example](https://github.com/mongodb/ASP_example) has `quickstarts/` for minimal pipelines and `example_processors/README.md` for the pattern catalog. Start a non-trivial processor from one.

| Quickstart | Pattern |
|-----------|---------|
| `quickstarts/00_hello_world.json` | Inline `$source.documents` with `$match` (no external connection needed) |
| `quickstarts/01_changestream_basic.json` | Change stream → tumbling window → `$merge` to Atlas |
| `quickstarts/03_kafka_to_mongo.json` | Kafka source → tumbling window rollup → `$merge` to Atlas |
| `quickstarts/04_mongo_to_mongo.json` | Chained processors: rollup → archive to separate collection |
| `quickstarts/05_kafka_tail.json` | Real-time Kafka topic monitoring (sinkless, like `tail -f`) |

## Choosing Stages

The [stages list](https://www.mongodb.com/docs/atlas/atlas-stream-processing/stream-aggregation-stages.md?utm_source=agent-skills) lists every supported stage and which core stages run in the main pipeline, inside a window, or inside an `$https`/`$externalFunction` payload.

Pick by job: start with `$source`; filter with `$match` and reshape with `$project`/`$addFields`; reject malformed input with `$validate`; enrich from Atlas with `$lookup`, from an HTTP API with `$https`, or from Lambda with `$externalFunction`; aggregate only inside a window; end with exactly one sink (say why it fits the target): `$merge` for regular Atlas collections, `$emit` for streams, object storage, Pub/Sub, and time-series collections (the only Atlas collections it writes to), `$iceberg` for Iceberg tables, or `$https`/`$externalFunction` to hand each document to an endpoint. No stage can follow the sink. When you answer, say why the sink fits: `$emit` to Atlas is limited to time-series collections, and `$merge` is for regular ones.

### Placement

`$match` first to reduce volume, then `$project` to shrink documents; `$https` after windows. Before setting `parallelism`, read [sizing-and-parallelism.md](sizing-and-parallelism.md).

## Example: Validate, Aggregate, Emit

Kafka sensor readings, averaged per device each minute, back out to a second Kafka topic. Malformed readings go to the DLQ, so the build call also needs its `dlq` block.

```json
[
  {"$source": {"connectionName": "plant-kafka", "topic": "sensor-readings",
    "timeField": {"$toDate": "$readAt"},
    "partitionIdleTimeout": {"size": 30, "unit": "second"}}},
  {"$validate": {"validator": {"$jsonSchema": {"required": ["deviceId", "temp"]}}, "validationAction": "dlq"}},
  {"$tumblingWindow": {"interval": {"size": 1, "unit": "minute"},
    "pipeline": [{"$group": {
      "_id": {"deviceId": "$deviceId", "windowStart": {"$meta": "stream.window.start"}},
      "avgTemp": {"$avg": "$temp"}}}]}},
  {"$emit": {"connectionName": "plant-kafka", "topic": "device-minutes"}}
]
```

`partitionIdleTimeout` sits on `$source` itself, not in `config`: without it, one idle partition holds every window open.

## Source Patterns

Choose the source by where the data lives: a change stream on an Atlas collection, database (omit `coll`), or cluster (omit `db` too), a Kafka topic, a Kinesis stream, or inline `documents` for a test with no external setup (whether a **deployed** processor accepts an inline source depends on your Atlas deployment, so confirm before promoting past `sp.process()`). Fields and options for each (change-stream `config`, Kafka `config`, Kinesis start positions) are on [`$source`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-source.md?utm_source=agent-skills).

## Atlas-to-Atlas Patterns

### Replica that follows deletes

A delete event has no `fullDocument`: take `_id` from `documentKey`, and choose the `$merge` action from the operation type. `$meta` still works after `$replaceRoot`; `$operationType` doesn't.

Three stages: `$source` with `initialSync: {"enable": true}` and `config.fullDocument`, then `$replaceRoot`, then `$merge`. With `isDelete` standing for `{"$eq": [{"$meta": "stream.source.operationType"}, "delete"]}` (write the expression out each time):

| Field | Value |
|-------|-------|
| `$replaceRoot.newRoot` | `{"$cond": [isDelete, "$documentKey", "$fullDocument"]}` |
| `$merge.whenMatched` | `{"$cond": [isDelete, "delete", "replace"]}` |
| `$merge.whenNotMatched` | `{"$cond": [isDelete, "discard", "insert"]}` |

`initialSync` copies the documents already there; without it, only later changes arrive. It can't be combined with a window. The conditional actions are on the [`$merge`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-merge.md?utm_source=agent-skills) page.

### Every collection in a database

One processor covers the whole database: `into.coll: {"$meta": "stream.source.ns.coll"}` with a fixed `into.db`. Choose the source by what the user wants, and say which one you chose:
- **Ongoing changes, including new collections:** `db` with no `coll`. Documents already there aren't copied.
- **Existing documents too:** list the collections in `coll` (an array) with `initialSync`. The list is fixed at start, and the tier limits how many ([multi-collection initial sync](https://www.mongodb.com/docs/atlas/atlas-stream-processing/multi-collection-initial-sync.md?utm_source=agent-skills)).

Handle deletes as above, or filter them out and say so.

### Two-way sync

Use two processors, one per direction. Each stamps its writes with an origin field (`syncOrigin: "a"`) and starts with a `$match` that drops events the other one wrote. Before deploying, tell the user:
- Without the filter, each processor's writes reach the other's source and loop between the clusters forever.
- An edit made on one side to a document the sync wrote still carries the stamp, so the filter drops it. Fix it by having the application set or clear the origin field on every write; otherwise it is a limitation.
- Edits to the same document on both sides at once can cross in flight and leave the two copies different, with no error. To keep the newer edit, have the application set a timestamp on every write and give `$merge` a `whenMatched` pipeline that keeps whichever document has the later one; otherwise it is a limitation.
- Create both processors stopped, and start them only once both filters are in place.

### Audit trail with old and new values

Set `config.fullDocumentBeforeChange` (`"whenAvailable"`, or `"required"` to fail the processor when a pre-image is missing). Pre-images must be enabled on the source collection first. This is an administrative change the MCP server can't make, so the user, or whoever administers the source cluster, makes it. Scope: the source cluster, and only the `<db>.<coll>` the processor watches. Authorization: a database user with a custom role that grants only the `collMod` action on that collection; don't suggest a broader role for this. Command, in mongosh on that cluster: `db.getSiblingDB("<db>").runCommand({collMod: "<coll>", changeStreamPreAndPostImages: {enabled: true}})`. Earlier writes have no pre-image.

In each record, keep `operationType`. For an update, take the changed fields and new values from `updateDescription.updatedFields` and the removed ones from `updateDescription.removedFields` (not from comparing whole documents), and look up their old values in `fullDocumentBeforeChange`. Inserts, replaces, and deletes have no `updateDescription`: keep `fullDocument` for an insert, both `fullDocument` and `fullDocumentBeforeChange` for a replace, and `fullDocumentBeforeChange` for a delete. Keep the change event's own `_id` (its resume token) as the record's `_id`, and tell the user why: it is unique per event, even within one transaction, and the same on replay, so a replay overwrites its own record instead of adding a duplicate.

### Running count per key

A running total needs no window. Filter to inserts, shape each event as `{"_id": <key>, "count": 1}` (with the key as `_id`, `$merge` needs no extra unique index), then add to what is stored: `whenMatched: [{"$set": {"count": {"$add": ["$count", "$$new.count"]}}}]` (`$$new` is the incoming document) and `whenNotMatched: "insert"`.

Processing is [at-least-once](https://www.mongodb.com/docs/atlas/atlas-stream-processing/limitations.md?utm_source=agent-skills), so a replay can count an event twice. Store the last `clusterTime` per key and add only when the new one is later. Inserts from one transaction share a `clusterTime`, so this guard counts only the first of them for a key; if one transaction can insert several documents for the same key, call the count approximate instead.

## Sink Patterns

Each sink's fields and examples are on its page: [`$merge`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-merge.md?utm_source=agent-skills), [`$emit`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-emit.md?utm_source=agent-skills), [`$iceberg`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-iceberg.md?utm_source=agent-skills), [`$https`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-https.md?utm_source=agent-skills), [`$externalFunction`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-externalfunction.md?utm_source=agent-skills).

### `$iceberg` with Azure Blob and a catalog

The [`$iceberg`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-iceberg.md?utm_source=agent-skills) page covers the stage's fields; these setup steps are not on it:
- The storage connection's service principal needs Storage Blob Data Contributor on the container.
- **Horizon:** create the Snowflake external volume on the Data Lake endpoint (`azure://<account>.dfs.core.windows.net/...`), not the Blob endpoint.
- **Horizon:** Snowflake's Azure app needs Storage Blob Data Contributor on the container and Storage Blob Delegator on the storage account; the Horizon connection role needs USAGE on the database and schema and CREATE ICEBERG TABLE on the schema.

## Chained Processors (Multi-Sink Pattern)

Processor A reads the source, enriches, and writes to an intermediate with `$merge` (Atlas) or `$emit` (Kafka); processor B reads that intermediate (change stream or Kafka topic) and writes to the second destination. Kafka as the intermediate is lower latency; Atlas is simpler to inspect. Show both pipelines. A mid-pipeline `$externalFunction` followed by a terminal `$merge`/`$emit` is still a single-sink pipeline.
