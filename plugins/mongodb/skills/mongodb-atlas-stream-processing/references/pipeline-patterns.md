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

Choose the source by where the data lives: a change stream on an Atlas collection, a Kafka topic, a Kinesis stream, or inline `documents` for a test with no external setup (whether a **deployed** processor accepts an inline source depends on your Atlas deployment, so confirm before promoting past `sp.process()`). Fields and options for each (change-stream `config`, Kafka `config`, Kinesis start positions) are on [`$source`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-source.md?utm_source=agent-skills).

## Sink Patterns

Each sink's fields and examples are on its page: [`$merge`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-merge.md?utm_source=agent-skills), [`$emit`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-emit.md?utm_source=agent-skills), [`$iceberg`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-iceberg.md?utm_source=agent-skills), [`$https`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-https.md?utm_source=agent-skills), [`$externalFunction`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-externalfunction.md?utm_source=agent-skills).

### `$iceberg` with Azure Blob and a catalog

The [`$iceberg`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-iceberg.md?utm_source=agent-skills) page covers the stage's fields; these setup steps are not on it:
- The storage connection's service principal needs Storage Blob Data Contributor on the container.
- **Horizon:** create the Snowflake external volume on the Data Lake endpoint (`azure://<account>.dfs.core.windows.net/...`), not the Blob endpoint.
- **Horizon:** Snowflake's Azure app needs Storage Blob Data Contributor on the container and Storage Blob Delegator on the storage account; the Horizon connection role needs USAGE on the database and schema and CREATE ICEBERG TABLE on the schema.

## Chained Processors (Multi-Sink Pattern)

Processor A reads the source, enriches, and writes to an intermediate with `$merge` (Atlas) or `$emit` (Kafka); processor B reads that intermediate (change stream or Kafka topic) and writes to the second destination. Kafka as the intermediate is lower latency; Atlas is simpler to inspect. Show both pipelines. A mid-pipeline `$externalFunction` followed by a terminal `$merge`/`$emit` is still a single-sink pipeline.
