# Pipeline Patterns Reference

**Official examples repo**: https://github.com/mongodb/ASP_example (quickstarts, example processors, Terraform examples). Start with example_processors/README.md for the full pattern catalog.
Always consult the official repo for the latest validated patterns before creating processors.

## Stage Quick-Reference

| Stage | Purpose | Category |
|-------|---------|----------|
| `$source` | Data ingress (Kafka, Cluster, Kinesis, Sample) | Source (required, first) |
| `$match` | Filter documents | Stateless |
| `$project` | Select/reshape fields | Stateless |
| `$addFields` | Add computed fields | Stateless |
| `$unset` | Remove fields | Stateless |
| `$unwind` | Explode arrays into documents | Stateless |
| `$replaceRoot` | Promote nested document to root | Stateless |
| `$redact` | Field-level access control | Stateless |
| `$validate` | Schema enforcement (route invalid to DLQ) | Validation |
| `$lookup` | Enrich from Atlas collection | Enrichment |
| `$https` | Enrich from HTTP API | Enrichment |
| `$externalFunction` | Invoke Lambda (mid-pipeline or terminal sink) | Enrichment |
| `$tumblingWindow` | Fixed-size non-overlapping windows | Stateful |
| `$hoppingWindow` | Fixed-size overlapping windows | Stateful |
| `$sessionWindow` | Gap-based per-key windows | Stateful |
| `$function` | JavaScript UDF (may be flag-gated; ask support to enable it, SP30 recommended) | Custom Code |
| `$group` | Aggregate (inside windows) | Stateful |
| `$merge` | Write to Atlas collection | Output (exactly one, required, last) |
| `$emit` | Write to Kafka, Kinesis, S3, Azure Blob Storage, GCP Pub/Sub, or an Atlas **time-series** collection | Output (exactly one, required, last) |
| `$iceberg` | Append to or update an Iceberg table registered in a catalog (SP10+) | Output (required, last) |

Not exhaustive: these are the stages this file has examples for. The [stages index](https://www.mongodb.com/docs/atlas/atlas-stream-processing/stream-aggregation-stages.md) lists every supported stage.

Placement and parallelism rules: `$match` first to reduce volume. `$lookup`, `$merge`, change-stream `$source.initialSync`, `$emit` to S3/Azure Blob/time-series, and `$externalFunction` support `parallelism` (`$externalFunction` only with `execution: "sync"`, and it may be flag-gated); `$https` and top-level `$source` have no `parallelism` field. `$group`, `$count`, `$limit`, and `$sort` are valid **only inside a window** — never in the main pipeline. A pipeline can contain only one window stage.

## Invalid Constructs

**`$$ROOT` and `$$CURRENT`** — the ASP engine supports `$$ROOT` for the whole document. `$$CURRENT` aliases it until a stage rebinds it, so prefer `$$ROOT`. Some MCP server versions reject any pipeline containing either variable when **creating a processor with `atlas-streams-build`** ("not available in streaming request"). If your server version does, use explicit field references, or deploy via `modify-processor` / `atlas api streams createStreamProcessor`, which do not run that validator.

Do NOT use these in streaming pipelines:
- `$$NOW`, `$$CLUSTER_TIME`, `$$USER_ROLES` — never seeded in ASP; using them throws "Builtin variable ... is not available" (`$$NOW` substitute: `{"$currentDate": {}}` for processing time, `{"$meta": "stream.source.ts"}` for event time)
- `$$SEARCH_META` — spelled with two `$$`; it does not throw, it silently evaluates to *missing* when unset. ASP has no `$search` stage, so guard with `$ifNull` or omit
- `$where` and `$accumulator` — always rejected by the engine
- `$function` if the deployment gates it (may be rejected; ask support or use an alternative)
- HTTPS connections as `$source` — HTTPS is for `$https` enrichment or a terminal sink only
- Kafka `$source` without `topic` — topic field is required
- Pipelines without a sink — a terminal sink (`$merge`/`$emit`/`$iceberg`/`$https`/`$externalFunction`) is required for deployed processors (sinkless only works via `sp.process()`)
- Lambda connections with `$emit` — Lambda uses `$externalFunction` (mid-pipeline or terminal sink), not `$emit`

## Source Patterns

### MongoDB Change Stream
```json
{"$source": {"connectionName": "my-cluster"}}
```

With full document and pushdown pipeline:
```json
{"$source": {
  "connectionName": "my-cluster",
  "db": "mydb", "coll": "mycoll",
  "config": {
    "fullDocument": "updateLookup",
    "fullDocumentBeforeChange": "whenAvailable",
    "pipeline": [{"$match": {"operationType": "insert"}}]
  }
}}
```

### Kafka (topic is REQUIRED)
```json
{"$source": {
  "connectionName": "my-kafka",
  "topic": "my-topic",
  "config": {"auto_offset_reset": "earliest"},
  "partitionIdleTimeout": {"size": 30, "unit": "second"}
}}
```

### Kinesis
```json
{"$source": {
  "connectionName": "my-kinesis",
  "stream": "my-stream",
  "config": {
    "consumerARN": "arn:aws:kinesis:us-east-1:123456789:stream/my-stream/consumer/my-consumer:123",
    "initialPosition": "TRIM_HORIZON"
  },
  "shardIdleTimeout": {"size": 30, "unit": "second"}
}}
```

`stream` (required): Kinesis stream name. `config.initialPosition`: defaults to `LATEST`; also supports `TRIM_HORIZON` (oldest), `AT_TIMESTAMP` (requires `config.atTimestamp`), `AT_SEQUENCE_NUMBER`, and `AFTER_SEQUENCE_NUMBER`. `shardIdleTimeout`: unblocks windows when shards go idle (like Kafka `partitionIdleTimeout`). `config.consumerARN` (required): Enhanced Fan-Out consumer ARN; register the consumer (`aws kinesis register-stream-consumer`) before processor creation.

### Inline Documents (no external connection needed)
```json
{"$source": {"documents": [{"device_id": "sensor-1", "temp": 72.5}]}}
```
The fastest way to test a pipeline with zero external setup. Whether a **deployed** processor accepts an inline source depends on your Atlas deployment — confirm before promoting past local or `sp.process()` testing.

## Sink Patterns

### $merge to Atlas
```json
{"$merge": {"into": {"connectionName": "my-atlas", "db": "mydb", "coll": "mycoll"}}}
```

With match behavior and parallelism:
```json
{"$merge": {
  "into": {"connectionName": "my-atlas", "db": "mydb", "coll": "mycoll"},
  "on": "_id", "whenMatched": "replace", "whenNotMatched": "insert",
  "parallelism": 4
}}
```

`whenMatched`: `replace`, `keepExisting`, `merge`, `delete`, a pipeline, or an expression. `delete` is a direct literal value (no `$cond` needed). `whenNotMatched`: `insert`, `discard`, or an expression.

Additive merge (append to arrays):
```json
{"$merge": {
  "into": {"connectionName": "my-atlas", "db": "mydb", "coll": "mycoll"},
  "on": "device_id",
  "whenMatched": [{"$addFields": {"readings": {"$concatArrays": ["$readings", "$$new.readings"]}}}],
  "whenNotMatched": "insert"
}}
```

Dynamic routing:
```json
{"$merge": {"into": {
  "connectionName": "my-atlas", "db": "mydb",
  "coll": {"$cond": {"if": {"$eq": ["$priority", "high"]}, "then": "alerts", "else": "events"}}
}}}
```

### $emit to Atlas (time-series collections only)
```json
{"$emit": {"connectionName": "my-atlas", "db": "mydb", "coll": "events", "timeseries": {"timeField": "timestamp"}}}
```
`$emit` to an Atlas Cluster connection writes to **time-series collections only** — the engine rejects a regular collection ("$emit can only be used with a time series collection") and requires `timeseries.timeField` when the collection does not already exist. Use `$merge` for regular collections and when you need `on`/`whenMatched`/`whenNotMatched` merge semantics.

### $emit to GCP Pub/Sub
```json
{"$emit": {"connectionName": "my-pubsub", "topic": "events", "projectId": "my-project", "region": "us-central1"}}
```
Requires a `GCPPubSub` connection; `topic`, `projectId`, and `region` are all required.

### $emit to Kafka
```json
{"$emit": {
  "connectionName": "my-kafka", "topic": "output-topic",
  "config": {"key": "$device_id", "keyFormat": "string"}
}}
```

`config.keyFormat` values: `string`, `json`, `int`, `long`, `double`, `binData`. Tombstone support: `config.tombstoneWhen`, e.g. `{"$expr": {"$eq": ["$status", "deleted"]}}`.

### $emit to Kafka with Schema Registry (Avro)
```json
{"$emit": {
  "connectionName": "my-kafka", "topic": "output-topic",
  "schemaRegistry": {
    "connectionName": "my-schema-registry",
    "valueSchema": {
      "type": "avro",
      "schema": {
        "type": "record", "name": "SensorReading",
        "fields": [
          {"name": "device_id", "type": "string"},
          {"name": "temp", "type": "double"},
          {"name": "timestamp", "type": "long"}
        ]
      },
      "options": {
        "subjectNameStrategy": "TopicNameStrategy",
        "autoRegisterSchemas": true
      }
    }
  }
}}
```
Requires a `SchemaRegistry` connection (see [connection-configs.md](connection-configs.md#schemaregistry)). `valueSchema.type` must be lowercase `avro` (case-sensitive). `valueSchema.schema` is always required, even with `autoRegisterSchemas: true`. When emitting to an existing topic, verify the schema is registered and compatible with the subject's latest version (`TopicNameStrategy` uses `<topic>-value`) before deploying.

### $emit to Kinesis
```json
{"$emit": {"connectionName": "my-kinesis", "stream": "out", "partitionKey": "$device_id"}}
```

### $emit to S3
```json
{"$emit": {
  "connectionName": "my-s3", "bucket": "my-bucket",
  "path": {"$concat": ["data/", {"$dateToString": {"format": "%Y/%m/%d", "date": "$timestamp"}}]},
  "config": {"outputFormat": "relaxedJson"}
}}
```
Fields: `connectionName` (required), `bucket` (required), `path` (required — key prefix string or expression), `region` (optional), `config` (optional — `outputFormat`, `writeOptions`, `delimiter`, `compression`).

### $iceberg to S3 or Azure Blob
`$iceberg` is its own terminal stage (not `$emit`) and requires tier SP10 or higher. `connectionName` is the **storage** connection (S3 or Azure Blob), not the catalog.

```json
{"$iceberg": {
  "connectionName": "my-s3",
  "bucket": "my-bucket",
  "path": "warehouse/iceberg",
  "databaseName": "my_db",
  "tableName": {"$meta": "stream.source.ns.coll"},
  "mode": "insert",
  "catalog": {"type": "unity", "connectionName": "my-unity", "warehouse": "my_unity_catalog"}
}}
```
Fields: `connectionName`, `path` (the prefix key of the table location), `databaseName`, `tableName` (string or expression) are required. `mode` is `cdc` (default; applies inserts, updates and deletes from `stream.source.operationType`) or `insert` (appends every document as a new row, ignoring operation type). `catalog` is optional.
- **Unity does not support `cdc` mode**. With `catalog.type: "unity"`, set `mode: "insert"`. Horizon, Hadoop and Glue support `cdc`.
- **S3:** use `bucket`. `region` is required only when the workspace is not on AWS.
- **Azure Blob Storage:** use `container` instead of `bucket`; `region` is not supported.

**`catalog` by type:**

| `type` | Extra fields | Notes |
|--------|--------------|-------|
| `hadoop` | none | Built-in; type only |
| `glue` | none | Built-in; S3 only; type only |
| `unity` | `connectionName`, `warehouse` | `connectionName` is a DataCatalog connection; `warehouse` is the Unity catalog name |
| `horizon` | `connectionName`, `warehouse` | `connectionName` is a DataCatalog connection; `warehouse` is the Snowflake database |

`warehouse` and `databaseName` together identify where the table is created:
- **`unity`:** `warehouse` is the Unity catalog name; `databaseName` is the schema within that catalog.
- **`horizon`:** `warehouse` is the Snowflake database; `databaseName` is the schema within that database.

**Azure Blob Storage with a catalog:** `unity` and `horizon` work with an Azure Blob storage connection; `hadoop` is also available.
- The connection's service principal needs Storage Blob Data Contributor on the container.
- **Horizon:** create the Snowflake external volume on the Data Lake endpoint (`azure://<account>.dfs.core.windows.net/...`), not the Blob endpoint.
- **Horizon:** Snowflake's Azure app needs Storage Blob Data Contributor on the container and Storage Blob Delegator on the storage account. The Horizon connection role needs USAGE on the database and schema and CREATE ICEBERG TABLE on the schema.

Common mistakes:
- ❌ `$emit` for Iceberg → use `$iceberg`
- ❌ Unity catalog with `mode: "cdc"` (or omitting `mode`, which defaults to `cdc`) → set `mode: "insert"`
- ❌ Omitting `warehouse` for `unity`/`horizon` → rejected
- ❌ Adding `connectionName`/`warehouse` to `hadoop`/`glue` → rejected; use `type` alone
- ❌ Pointing `$iceberg.connectionName` at the DataCatalog connection → it is the S3/Azure storage connection; the DataCatalog goes in `catalog.connectionName`

Create the DataCatalog connection first (see [connection-configs.md](connection-configs.md#datacatalog)).

### $https as Sink (webhook/API)
```json
{"$https": {
  "connectionName": "my-webhook",
  "path": "/events",
  "method": "POST",
  "onError": "dlq"
}}
```

When used as a **final sink stage**, `$https` forwards each processed document out through its Https connection, one request per document. Unlike mid-pipeline usage (which enriches documents with API responses), sink usage doesn't expect a response to merge back into the document. Typical targets:
- Webhook receivers
- External REST APIs
- External systems that act on each event

The destination is the `url` of the Https connection named in `connectionName`, so confirm with the user that the connection points where they intend, and `$project` away any fields that endpoint should not receive.

### $externalFunction as Sink (Lambda)
```json
{"$externalFunction": {
  "connectionName": "my-lambda",
  "functionName": "arn:aws:lambda:us-west-1:123456789:function:my-function",
  "execution": "async",
  "onError": "dlq"
}}
```

**Important**: When used as a **final sink stage**, `$externalFunction` may use `execution: "sync"` or `"async"`; `async` is recommended for fire-and-forget. An async sink must **omit `as`**. Useful for:
- Triggering downstream AWS applications or analytics
- Notifying external systems
- Firing off alerts or billing logic
- Propagating data to external workflows

For sync mid-pipeline enrichment, include `as` to store the Lambda response. The pipeline still needs this as the terminal stage — you cannot use `$emit` to invoke Lambda.

## Window Patterns

### Tumbling
```json
{"$tumblingWindow": {
  "interval": {"size": 5, "unit": "minute"},
  "pipeline": [{"$group": {"_id": "$deviceId", "avg": {"$avg": "$temp"}, "count": {"$sum": 1}}}]
}}
```

### Hopping (with allowedLateness)
```json
{"$hoppingWindow": {
  "interval": {"size": 5, "unit": "minute"},
  "hopSize": {"size": 1, "unit": "minute"},
  "allowedLateness": {"size": 15, "unit": "second"},
  "pipeline": [{"$group": {"_id": "$region", "total": {"$sum": "$amount"}}}]
}}
```

### Session
```json
{"$sessionWindow": {
  "gap": {"size": 5, "unit": "minute"}, "partitionBy": "$userId",
  "pipeline": [{"$group": {"_id": "$userId", "actions": {"$push": "$action"}, "count": {"$sum": 1}}}]
}}
```

### Late data
```json
{"$tumblingWindow": {
  "interval": {"size": 1, "unit": "minute"},
  "allowedLateness": {"size": 30, "unit": "second"},
  "boundary": "eventTime",
  "pipeline": [{"$group": {"_id": "$sensorId", "max": {"$max": "$value"}}}]
}}
```

`boundary`: `eventTime` (default) or `processingTime` (wall clock).

## Windowing Rules
- Window pipelines are required; `$group` is the usual aggregation
- `$group`, `$count`, `$limit`, and `$sort` are supported **only** inside a window — never in the main pipeline
- Windows also accept stateless stages (`$match`, `$project`, `$addFields`, `$set`, `$unset`, `$unwind`, `$replaceRoot`/`$replaceWith`, `$redact`, `$validate`) plus `$lookup`, `$https`, and `$externalFunction`
- A pipeline can contain only one window stage
- Idle Kafka partitions block windows — use `partitionIdleTimeout`
- `allowedLateness` keeps windows open for late docs; docs arriving after it are sent to the DLQ

## Enrichment Patterns

### $https
```json
{"$https": {
  "connectionName": "my-api",
  "path": {"$concat": ["/users/", "$userId"]},
  "method": "GET", "as": "userInfo", "onError": "dlq"
}}
```

`onError`: `dlq` (recommended), `ignore`, `fail`. Store auth in connection settings, not pipeline. Place `$https` after windows to batch requests.

### $lookup
```json
{"$lookup": {
  "from": {"connectionName": "my-atlas", "db": "mydb", "coll": "users"},
  "localField": "userId", "foreignField": "_id", "as": "user",
  "parallelism": 2
}}
```

### $externalFunction (Lambda - Mid-Pipeline Enrichment)
```json
{"$externalFunction": {
  "connectionName": "my-lambda",
  "functionName": "my-function-name",
  "execution": "sync",
  "as": "lambdaResult",
  "onError": "dlq",
  "payload": [
    {"$project": {"userId": 1, "data": 1}}
  ]
}}
```

**Mid-pipeline usage:**
- `execution`: `sync` (waits for Lambda result, stores in `as` field) or `async` (non-blocking)
- `as`: Field name to store the Lambda response. Required for `sync` mid-pipeline; a sync sink may omit it. **Must be omitted whenever `execution: "async"`** — supplying it errors, sink or mid-pipeline.
- `payload`: Optional inner pipeline to customize request body sent to Lambda
- Use for enriching/transforming documents before downstream stages

**Sink usage:** See the Sink Patterns section. Sink may use `sync` or `async`; async is recommended and must omit `as`; sync mid-pipeline requires `as`.

### $validate (Schema Validation)
```json
{"$validate": {
  "validator": {"$jsonSchema": {
    "required": ["device_id", "timestamp", "reading"],
    "properties": {
      "device_id": {"bsonType": "string"},
      "reading": {"bsonType": "double"}
    }
  }},
  "validationAction": "dlq"
}}
```

`validationAction`: `"discard"` (default) or `"dlq"`. Use `"dlq"` when rejected documents should be captured — that also requires a DLQ connection. `"error"` is not supported. `validator` accepts any match expression **except `$near`, `$nearSphere`, `$text`, and `$where`** — `$jsonSchema` is one convenient option, not a requirement (`{"$expr": ...}` works too). Place early to catch bad data before expensive stages.

### $function (JavaScript UDF)
```json
{"$addFields": {
  "boostedWatts": {"$function": {
    "body": "function(watts) { return watts * 1.2; }",
    "args": ["$watts"],
    "lang": "js"
  }}
}}
```

**May be flag-gated on some deployments.** `$function` is enabled by default on current engine builds, but some deployments gate it; if the processor is rejected, ask MongoDB support or use an alternative expression. A pipeline that uses it is best sized at SP30; the engine does not enforce a tier floor for it. `body`: JavaScript function as string. `args`: array of field references. `lang`: always `"js"`.

## Common Pipeline Patterns

### Generated Fields (unique ID, processing time)
```json
[
  {"$source": {"connectionName": "my-kafka", "topic": "orders"}},
  {"$addFields": {
    "eventId":   {"$createUUID": {}},
    "processed_at": {"$currentDate": {}}
  }},
  {"$merge": {"into": {"connectionName": "my-atlas", "db": "analytics", "coll": "orders"}}}
]
```
`$createUUID` generates a unique value per document (prefer it for IDs; a deterministic `$concat` of existing fields is a secondary option when consumers need idempotency). `{"$currentDate": {}}` stamps processing time — `$$NOW` is rejected.

### Array Normalization
```json
[
  {"$source": {"connectionName": "my-kafka", "topic": "orders"}},
  {"$unwind": "$items"},
  {"$replaceRoot": {"newRoot": {"$mergeObjects": ["$items", {"orderId": "$orderId", "ts": "$timestamp"}]}}},
  {"$merge": {"into": {"connectionName": "my-atlas", "db": "mydb", "coll": "line_items"}}}
]
```

### Dynamic Kafka Topic Routing
```json
{"$emit": {
  "connectionName": "my-kafka",
  "topic": {"$switch": {
    "branches": [
      {"case": {"$eq": ["$severity", "critical"]}, "then": "alerts-critical"},
      {"case": {"$eq": ["$severity", "warning"]}, "then": "alerts-warning"}
    ],
    "default": "alerts-info"
  }}
}}
```

### Complex Event Processing (Fraud Detection)
```json
[
  {"$source": {"connectionName": "my-kafka", "topic": "transactions"}},
  {"$tumblingWindow": {
    "interval": {"size": 5, "unit": "minute"},
    "pipeline": [
      {"$group": {
        "_id": "$userId",
        "txnCount": {"$sum": 1},
        "totalAmount": {"$sum": "$amount"},
        "uniqueLocations": {"$addToSet": "$location"}
      }},
      {"$addFields": {
        "suspiciousLocations": {"$gt": [{"$size": "$uniqueLocations"}, 3]},
        "highVelocity": {"$gt": ["$txnCount", 10]}
      }},
      {"$match": {"$or": [{"suspiciousLocations": true}, {"highVelocity": true}]}}
    ]
  }},
  {"$merge": {"into": {"connectionName": "my-atlas", "db": "fraud", "coll": "alerts"}}}
]
```

### Graceful Degradation with $ifNull
```json
{"$addFields": {
  "userName": {"$ifNull": ["$userInfo.name", "unknown"]},
  "userTier": {"$ifNull": ["$userInfo.tier", "standard"]},
  "enrichmentSucceeded": {"$ne": [{"$type": "$userInfo"}, "missing"]}
}}
```

## Window Metadata

After a window stage, the `$meta` expression exposes window boundary timestamps (`stream.window.start`, `stream.window.end`) and source metadata such as `stream.source.ts`:
```json
{"$addFields": {
  "windowStart": {"$meta": "stream.window.start"},
  "windowEnd": {"$meta": "stream.window.end"}
}}
```

## Checkpoint Resume Constraints

With `resumeFromCheckpoint: true` (default), you CANNOT change: window type, interval, `hopSize`, `allowedLateness`, remove windows, or modify `$source`. Set `false` to make these changes (restarts from beginning and drops window state).

## DLQ Configuration
```json
{"dlq": {"connectionName": "my-atlas", "db": "streams_dlq", "coll": "failed_documents"}}
```
DLQ documents include: original document, error message, stage info, timestamp.

## Sample Stream Formats

| Format | Data type |
|--------|-----------|
| `sample_stream_solar` | Solar panel IoT readings (default; the only sample format documented by Atlas and used by the MCP server) |

## Chained Processors (Multi-Sink Pattern)

**CRITICAL: A single pipeline can only have ONE terminal sink** (`$merge`, `$emit`, `$iceberg`, `$https`, or `$externalFunction`). You CANNOT have more than one terminal sink stage. When a user requests multiple output destinations (e.g., "write to Atlas AND emit to Kafka" or "archive to S3 AND send to Lambda"), you MUST:

1. **Acknowledge** the single-sink constraint explicitly in your response
2. **Propose chained processors**: Processor A reads source → enriches → writes to intermediate via `$merge` (Atlas) or `$emit` (Kafka). Processor B reads from that intermediate (change stream or Kafka topic) → emits to second destination. Kafka-as-intermediate is lower latency; Atlas-as-intermediate is simpler to inspect.
3. **Show both processor pipelines** including any `$lookup` enrichment stages with `parallelism` settings.

Note: `$externalFunction` (Lambda) can be used mid-pipeline OR as a terminal sink. Async is recommended for a sink and must omit `as`; sync mid-pipeline requires `as`. A pipeline with mid-pipeline `$externalFunction` AND a terminal `$merge`/`$emit` is a valid single-sink pattern (Lambda enriches, then the result is written to the sink).

Per-stage required fields: see each stage's docs page (fetch procedure in SKILL.md) and the source/sink pattern sections above.
