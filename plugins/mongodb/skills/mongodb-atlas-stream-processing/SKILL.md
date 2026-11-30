---
name: mongodb-atlas-stream-processing
description: "Manages MongoDB Atlas Stream Processing (ASP) workflows. Handles workspace provisioning, data source/sink connections, processor lifecycle operations, debugging diagnostics, and tier sizing. Supports Kafka, Atlas clusters, S3, Apache Iceberg (with Unity and Horizon catalogs), HTTPS, and Lambda integrations for streaming data workloads and event processing. NOT for general MongoDB queries or Atlas cluster management. Requires MongoDB MCP Server with Atlas API credentials."
license: Apache-2.0
metadata:
  version: "1.1.0"
  user-invocable: "true"
  labelText: "Build, operate, and debug Atlas Stream Processing pipelines."
---

# MongoDB Atlas Streams

Build, operate, and debug Atlas Stream Processing (ASP) pipelines using four MCP tools from the MongoDB MCP Server.

## Prerequisites

This skill requires the **MongoDB MCP Server** connected with:
- Atlas API credentials (`apiClientId` and `apiClientSecret`)

The 4 tools: `atlas-streams-discover`, `atlas-streams-build`, `atlas-streams-manage`, `atlas-streams-teardown`.

**All operations require an Atlas project ID.** If unknown, call `atlas-list-projects` first to find your project ID.

**Read-only mode:** if the MCP server runs with `--readOnly`, only `atlas-streams-discover` works. `build`, `manage`, and `teardown` all fail — do not retry them; explain the restriction and give the user the equivalent Atlas UI or Admin API steps.

## If MCP tools are unavailable

If the MongoDB MCP Server is not connected or the streams tools are missing, see [references/mcp-troubleshooting.md](references/mcp-troubleshooting.md) for diagnostic steps and fallback options.

## Tool Selection Matrix

### atlas-streams-discover — ALL read operations
| Action | Use when |
|--------|----------|
| `list-workspaces` | See all workspaces in a project |
| `inspect-workspace` | Review workspace config, state, region |
| `list-connections` | See all connections in a workspace |
| `inspect-connection` | Check connection state, config, health |
| `list-processors` | See all processors in a workspace |
| `inspect-processor` | Check processor state, pipeline, config |
| `diagnose-processor` | Full health report: state, autoscaling, stats, health warning, DLQ config, pipeline, connection health, recommended actions. **It returns no error log or log lines** — for actual errors use the Atlas UI Logs tab or read the DLQ collection |
| `get-networking` | Project-level PrivateLink endpoints. Optional: `cloudProvider` + `region` to get Atlas account details for PrivateLink setup. **It does not list VPC peerings** — peerings are only accepted/rejected (`manage`) or torn down (`teardown`) |

**Pagination** (all list actions): `limit` (1-100, default 20), `pageNum` (default 1).
**Response format**: `responseFormat` applies only to the list actions (`"concise"` default) and to `inspect-workspace` (`"detailed"` default). `inspect-connection`, `inspect-processor`, and `diagnose-processor` are always detailed: the field is accepted but ignored, not rejected.
**Parameter naming:** `inspect-processor`, `inspect-connection`, and `diagnose-processor` take `resourceName` (not `processorName` or `connectionName`). `workspaceName` is required for all actions except `list-workspaces` and `get-networking`.

### atlas-streams-build — ALL create operations
| Resource | Key parameters |
|----------|---------------|
| `workspace` | `cloudProvider`, `region` (Atlas name, not the cloud name: AWS `us-east-1` is `VIRGINIA_USA`, GCP `us-central1` is `US_CENTRAL1`; the wrong format fails with a cryptic `dataProcessRegion` error), `tier` (default SP10), `includeSampleData` |
| `connection` | `connectionName`, `connectionType` (exact values: `Kafka`/`Cluster`/`S3`/`Https`/`AWSKinesisDataStreams`/`AWSLambda`/`SchemaRegistry`/`GCPPubSub`/`AzureBlobStorage`/`Sample`/`DataCatalog`), `connectionConfig` |
| `processor` | `processorName`, `pipeline` (must start with `$source`, end with a sink stage: `$merge`/`$emit`/`$iceberg`/`$https`/`$externalFunction`), `dlq` (omit unless the user asks for one, and offer it for production processors — without one, failing documents are silently dropped), `autoStart`, `processorTier`, `autoscaling` |
| `privatelink` | `privateLinkConfig` (project-level, not tied to a specific workspace) |

**Field mapping:** Set `projectId` and only the fields for the selected resource: workspace (`workspaceName`, `cloudProvider`, `region`, `tier`); connection (`workspaceName`, `connectionName`, `connectionType`, `connectionConfig`); processor (`workspaceName`, `processorName`, `pipeline`, optional `dlq`, `autoStart`, `processorTier`, `autoscaling`); PrivateLink (`privateLinkConfig`, project-level; omit `workspaceName`). See the references for schemas and pipeline requirements.

### atlas-streams-manage — ALL update/state operations
| Action | Notes |
|--------|-------|
| `start-processor` | Begins billing. Optional `tier` override (bounded by the workspace `streamConfig.maxTierSize`), `resumeFromCheckpoint` (a **start** parameter, not a modify one), `autoscaling` |
| `stop-processor` | Stops billing. Retains state 45 days |
| `modify-processor` | Works in any state **except** STARTED — CREATED, STOPPED, and FAILED are all modifiable. Change pipeline, DLQ, name, tier, or autoscaling. **Exception:** processors whose sink is an S3 `$emit` are reported as not modifiable (not stated in the public docs — verify before relying on it). **Window constraint:** with `resumeFromCheckpoint: true` (the start default), changing the window type or interval, removing windows, or modifying `$source` is blocked — stop the processor, then start it with `resumeFromCheckpoint: false` to make the change (it drops window state and restarts from the beginning: warn the user first). If modify is rejected, export the pipeline, warn that deletion discards checkpoints and window state, confirm with the user, then delete and recreate |
| `update-workspace` | Change tier or region (`newTier` maps to Admin API `streamConfig.tier`). A region change requires the workspace to have **zero processors**; warn that deleting them discards checkpoints and window state, export the pipelines, and confirm with the user before deleting |
| `update-connection` | Update config. Auth/credentials are updatable; networking, connection **type**, and **region** are immutable — delete and recreate |
| `accept-peering` / `reject-peering` | VPC peering management |

**Field mapping:** Always set `projectId`, `workspaceName`, and `resourceName` where applicable. `start-processor` accepts optional `tier`, `resumeFromCheckpoint`, ISO 8601 `startAtOperationTime`, and `autoscaling`; the tier cannot exceed workspace `maxTierSize`. `modify-processor` requires at least one of `pipeline`, `dlq`, `newName`, `tier`, or `autoscaling`; `resumeFromCheckpoint` belongs to start, not modify, and its `true` default gates window and `$source` changes. `update-workspace` takes `newRegion` or `newTier`. `update-connection` takes `resourceName` and `connectionConfig`: credentials can be updated, but networking, connection type, and region are immutable. Peering actions take `peeringId`; accepting also needs requester account and VPC IDs.

### atlas-streams-teardown — ALL delete operations
| Resource | Safety behavior |
|----------|----------------|
| `processor` | Auto-stops before deleting |
| `connection` | Blocks if referenced by running processor |
| `workspace` | Cascades to all connections and processors in the workspace — export pipelines and confirm with the user first |
| `privatelink` / `peering` | Remove networking resources |

**Field mapping:** Always set `projectId` and `resource`; use `workspaceName` for workspaces, connections, and processors, and `resourceName` for connections, processors, PrivateLinks, and peerings. PrivateLinks and peerings are project-level.

**Before deleting a workspace**, inspect it first:
1. `atlas-streams-discover` → `inspect-workspace` — get connection/processor counts
2. Present to user: "Workspace X contains N connections and M processors. Deleting permanently removes all. Proceed?"
3. Wait for confirmation before calling `atlas-streams-teardown`

## CRITICAL: Validate Before Creating Processors

**Recall, then verify.** Compose from what you know; before you commit a name to a pipeline, change a stage or field, or tell the user something is unsupported, settle it against the public docs:

1. Open both indexes in full and match by description: [stages](https://www.mongodb.com/docs/atlas/atlas-stream-processing/stream-aggregation-stages.md), [operators](https://www.mongodb.com/docs/atlas/atlas-stream-processing/stream-aggregation-operators.md). Every docs page serves markdown with `.md` appended to its URL.
2. Open the page the index links for that stage or operator. Take the syntax block from that page, not from memory of it.
3. Never build a docs URL from a guessed name. A stage that is not in the index is not a stage; there is nothing to fetch.
4. If the page will not load, make one docs search: `search-knowledge` with the stage and field named, e.g. "sp-agg-emit S3 path config.outputFormat". A result pointing at `github.com/mongodb/agent-skills` is this skill echoing itself from `main`, not confirmation.
5. If that leaves it unresolved, use your best reading and say it is unverified. This step is unconditional whenever a web tool is connected, and it happens before you show the user a stage, not after access is granted — run the fetch, cite the page, then compose; reserve "unverified" for actual fetch failures.

A 404, a failed fetch, or a page that does not mention something is not evidence that a stage, operator, or field is unsupported. Only the index (stages, operators) or the item's own page (fields) can support "unsupported". In the answer, name the docs page that settled anything you were unsure of, or say it is unverified. This catches errors like `prefix` vs `path` for S3 `$emit`.
- **Pattern examples:** query `search-knowledge` with `dataSources: [{"name": "devcenter"}]` for working pipelines, e.g. "Atlas Stream Processing tumbling window example".

**Without the MCP server** the `atlas-streams-*` tools do not exist; the pipeline rules, references, and docs links here still apply. Use them to compose and explain pipelines, and state which tool call the user would need to run. A connection failure blocks only live inspection — the docs lookup and the composed answer are still yours to deliver; do not stall or hand the design question back to the user.

Also fetch examples from the official ASP examples repo when building non-trivial processors: **https://github.com/mongodb/ASP_example** (quickstarts, example processors, Terraform examples). Start with `example_processors/README.md` for the full pattern catalog.

Key quickstarts:
| Quickstart | Pattern |
|-----------|---------|
| `00_hello_world.json` | Inline `$source.documents` with `$match` (no external connection needed) |
| `01_changestream_basic.json` | Change stream → tumbling window → `$merge` to Atlas |
| `03_kafka_to_mongo.json` | Kafka source → tumbling window rollup → `$merge` to Atlas |
| `04_mongo_to_mongo.json` | Chained processors: rollup → archive to separate collection |
| `05_kafka_tail.json` | Real-time Kafka topic monitoring (sinkless, like `tail -f`) |

## Pipeline Rules & Warnings

**Docs decide names; this skill decides tool calls.** These rules can lag the product. Where the docs disagree with them about names, fields, or whether something is supported, follow the docs, checked with the lookup procedure above. How to call the `atlas-streams-*` tools is decided by this skill, not the docs.

**`$$ROOT` is supported** — use it in `$addFields`, `$group`, or `$replaceRoot` when you need the whole document.

**Invalid constructs** — these are NOT valid in streaming pipelines:
- **`$$NOW`**, **`$$CURRENT`** — NOT available in stream processing. NEVER use these. For the current processing time, use `{"$currentDate": {}}`; for event time, use `{"$meta": "stream.source.ts"}` (the source record timestamp) or a timestamp field from the event payload.
- **`$createUUID`** — available; generates a unique value per document given an empty object: `{"eventId": {"$createUUID": {}}}`. Use it for generated IDs.
- **HTTPS connections as `$source`** — HTTPS is for `$https` enrichment or sink only, NOT as a data source
- **Kafka `$source` without `topic`** — topic field is required
- **Pipelines without a sink** — terminal stage (`$merge`, `$emit`, `$iceberg`, `$https`, or `$externalFunction` async) required for deployed processors (sinkless only works via `sp.process()`)
- **Lambda as `$emit` target** — Lambda uses `$externalFunction` (mid-pipeline enrichment), not `$emit`
- **`$validate` with `validationAction: "error"`** — crashes processor; use `"dlq"` instead

**Required fields by stage:**
- **`$source` (change stream)**: include `fullDocument: "updateLookup"` to get the full document content
- **`$source` (Kinesis)**: use `stream` (NOT `streamName` or `topic`)
- **`$emit` (Kinesis)**: MUST include `partitionKey`
- **`$emit` (S3)**: use `path` (NOT `prefix`)
- **`$iceberg`**: terminal stage (not `$emit`); needs `connectionName`, `path`, `databaseName`, `tableName`, plus `bucket` (S3) or `container` (Azure Blob). `catalog.type` of `unity`/`horizon` also needs `catalog.connectionName` and `catalog.warehouse`. Requires SP10+.
- **`$https`**: must include `connectionName`, `path`, `method`, `as`, `onError: "dlq"`
- **`$externalFunction`**: must include `connectionName`, `functionName`, `execution`, `as`, `onError: "dlq"`
- **`$validate`**: must include `validator` with `$jsonSchema` and `validationAction: "dlq"`
- **`$lookup`**: include `parallelism` setting (e.g., `parallelism: 2`) for concurrent I/O
- **AWS connections** (S3, Kinesis, Lambda): IAM role ARN must be registered via Atlas Cloud Provider Access first. Always confirm this with user. See [references/connection-configs.md](references/connection-configs.md) for details.

See [references/pipeline-patterns.md](references/pipeline-patterns.md) for stage field examples with JSON syntax.

**DataCatalog connection:** `connectionType` must be `"DataCatalog"` with `catalogProvider` (`DATABRICKS_UNITY` or `SNOWFLAKE_HORIZON`) and `catalogUrl`. Reference it from `$iceberg.catalog.connectionName`; it is not a `$source` or sink itself. See [references/connection-configs.md](references/connection-configs.md#datacatalog) for fields.

**SchemaRegistry connection:** `connectionType` must be `"SchemaRegistry"` (not `"Kafka"`). Schema type values are case-sensitive (use lowercase `avro`, not `AVRO`). See [references/connection-configs.md](references/connection-configs.md#schemaregistry) for required fields and auth types.

## MCP Tool Behaviors

**Elicitation:** When creating connections, the build tool auto-collects missing sensitive fields (passwords, bootstrap servers) via MCP elicitation. Do NOT ask the user for these — let the tool collect them.

The tool normalizes `bootstrapServers` arrays and `schemaRegistryUrls` strings; Lambda and GCP Pub/Sub networking uses `publicPrivateNetworking`. If Cluster `dbRoleToExecute` is omitted the tool silently substitutes a broad built-in role (read/write on every database in the cluster); always pass a custom role scoped to the pipeline's source and sink databases.

**Pipeline validation at build time** (`atlas-streams-build` only):
- The **first stage must be `$source`**, and pipelines containing `$$NOW`, `$$ROOT`, or `$$CURRENT` are rejected. (`$$CLUSTER_TIME` and `$$USER_ROLES` are not in this validator — the engine rejects them when the processor starts.)
- Every referenced connection — including the DLQ connection — is checked to exist. If the connection listing itself fails, the check is skipped silently.
- **The terminal-sink check is not performed by MCP** — starting with `$source` and ending with exactly one sink is an API/engine requirement, so validate it yourself before calling the tool.

**DLQ:** Do not add one unless requested or a stage needs it. If any stage sets `onError: "dlq"` (for example `$https`, per the checklist), include the actual `dlq: {connectionName, db, coll}` block in the processor — describing the DLQ in prose without the block silently drops those documents.

On create, autoscaling is passed in processor `options`; on modify, omission preserves it and `{enabled: false}` disables it.

See [references/sizing-and-parallelism.md](references/sizing-and-parallelism.md) for autoscaling and tier behavior. `includeSampleData` defaults to `true`. Regions use Atlas-specific names that differ from cloud-provider names — AWS `us-east-1` is `VIRGINIA_USA`, GCP `us-central1` is `US_CENTRAL1` — and a wrong format fails with a cryptic `dataProcessRegion` error. Use the mapping table in [references/connection-configs.md](references/connection-configs.md); never pass the cloud name directly.

For source/sink support, networking, and connection configuration by type, see [references/connection-configs.md](references/connection-configs.md). Remember: Kafka uses `$emit`, not `$merge`; async `$externalFunction` stages must omit `as`.

## Connection Capabilities — Source/Sink Reference

Know what each connection type can do before creating pipelines:

| Connection Type | As Source ($source) | As Sink ($merge / $emit) | Mid-Pipeline | Notes |
|-----------------|---------------------|--------------------------|--------------|-------|
| **Cluster** | ✅ Change streams | ✅ $merge to collections | ✅ $lookup | Change streams monitor insert/update/delete/replace operations |
| **Kafka** | ✅ Topic consumer | ✅ $emit to topics | ❌ | Source MUST include `topic` field |
| **Sample Stream** | ✅ Sample data | ❌ Not valid | ❌ | Testing/demo only |
| **S3** | ❌ Not valid | ✅ $emit to buckets; `$iceberg` (SP10+) | ❌ | Sink only - use `path` and `config.outputFormat` (no top-level `format`); `compression` under `config`. Supports AWS PrivateLink. |
| **Https** | ❌ Not valid | ✅ $https as sink | ✅ $https enrichment | Can be used mid-pipeline for enrichment OR as final sink stage |
| **AWSLambda** | ❌ Not valid | ✅ $externalFunction (async only) | ✅ $externalFunction (sync or async) | **Sink:** `execution: "async"` required. **Mid-pipeline:** `execution: "sync"` or `"async"` |
| **AWS Kinesis** | ✅ Stream consumer | ✅ $emit to streams | ❌ | Similar to Kafka pattern |
| **SchemaRegistry** | ❌ Not valid | ❌ Not valid | ✅ Schema resolution | **Metadata only** - used by Kafka connections for Avro schemas |
| **AzureBlobStorage** | ❌ Not valid | ✅ $emit to containers; `$iceberg` (SP10+) | ❌ | Sink only - use `container` and `path`. Needs an existing Azure service principal with access to the storage account |
| **DataCatalog** | ❌ Not valid | ❌ Not valid | ❌ | **Metadata only** - Unity or Horizon catalog referenced by `$iceberg.catalog.connectionName` |

**Common connection usage mistakes to avoid:**
- ❌ Using `$externalFunction` as sink with `execution: "sync"` → Must use `execution: "async"` for sink stage
- ❌ Forgetting change streams exist → Atlas Cluster is a powerful source, not just a sink
- ❌ Using `$merge` with Kafka → Use `$emit` for Kafka sinks

See [references/connection-configs.md](references/connection-configs.md) for detailed connection configuration schemas by type.

## Core Workflows

### Setup from scratch
1. `atlas-streams-discover` → `list-workspaces` (check existing)
2. `atlas-streams-build` → `resource: "workspace"` (region near data, SP10 for dev)
3. `atlas-streams-build` → `resource: "connection"` (for each source/sink/enrichment)
4. **Validate connections:** `atlas-streams-discover` → `list-connections` + `inspect-connection` for each — verify names match targets, present summary to user
5. Settle stage and field names with the docs lookup above. Fetch relevant examples from https://github.com/mongodb/ASP_example
6. `atlas-streams-build` → `resource: "processor"` (with DLQ configured)
7. `atlas-streams-manage` → `start-processor` (warn about billing)

### Workflow Patterns

**Incremental pipeline development (recommended):**
See [references/development-workflow.md](references/development-workflow.md) for the full 5-phase lifecycle.
1. Start with basic `$source` → `$merge` pipeline (validate connectivity)
2. Add `$match` stages (validate filtering)
3. Add `$addFields` / `$project` transforms (validate reshaping)
4. Add windowing or enrichment (validate aggregation logic)
5. Add error handling / DLQ configuration

**Modify a processor pipeline:**
1. `atlas-streams-manage` → `action: "stop-processor"` — **processor MUST be stopped first**
2. `atlas-streams-manage` → `action: "modify-processor"` — provide new pipeline
3. `atlas-streams-manage` → `action: "start-processor"` — restart

**Debug a failing processor:**
1. `atlas-streams-discover` → `diagnose-processor` — one-shot health report. Always call this first.
2. **Commit to a specific root cause.** Match symptoms to diagnostic patterns:
   - **Error 419 + "no partitions found"** → Kafka topic doesn't exist or is misspelled
   - **State: FAILED + multiple restarts** → connection-level error (bypasses DLQ), check connection config
   - **State: STARTED + zero output + windowed pipeline** → likely idle Kafka partitions blocking window closure; add `partitionIdleTimeout` to Kafka `$source` (e.g., `{"size": 30, "unit": "second"}`)
   - **State: STARTED + zero output + non-windowed** → check if source has data; inspect Kafka offset lag
   - **High memoryUsageBytes approaching tier limit** → OOM risk; recommend higher tier
   - **DLQ count increasing** → per-document errors; use MongoDB `find` on DLQ collection
   See [references/output-diagnostics.md](references/output-diagnostics.md) for the full pattern table.
3. Classify processor type before interpreting output volume (alert vs transformation vs filter).
4. Provide concrete, ordered fix steps specific to the diagnosed root cause. Do NOT present a list of hypothetical scenarios.
5. Always direct the user to the Atlas UI for detailed operational logs: **Atlas → Stream Processing → Workspace → Processor → Logs tab**.

### Chained processors (multi-sink pattern)
**CRITICAL: A single pipeline can only have ONE terminal sink** (`$merge`, `$emit`, or `$iceberg`). When users request multiple output destinations (e.g., "write to Atlas AND emit to Kafka"), you MUST acknowledge the single-sink constraint and propose chained processors using an intermediate destination. See [references/pipeline-patterns.md](references/pipeline-patterns.md) for the full pattern with examples.

## Pre-Deploy & Post-Deploy Checklists

See [references/development-workflow.md](references/development-workflow.md) for the complete pre-deploy quality checklist (connection validation, pipeline validation) and post-deploy verification workflow.

## Tier Sizing & Performance

See [references/sizing-and-parallelism.md](references/sizing-and-parallelism.md) for tier specifications, parallelism formulas, complexity scoring, and performance optimization strategies.

## Troubleshooting

See [references/development-workflow.md](references/development-workflow.md) for the complete troubleshooting table covering processor failures, API errors, configuration issues, and performance problems.

## Billing & Cost

**Atlas Stream Processing has no free tier.** All deployed processors incur continuous charges while running.

- Charges are per-hour, calculated per-second, only while the processor is running
- `stop-processor` stops billing; stopped processors retain state for 45 days at no charge
- **For prototyping without billing:** Use `sp.process()` in mongosh — runs pipelines ephemerally without deploying a processor
- See `references/sizing-and-parallelism.md` for tier pricing and cost optimization strategies

## Safety Rules

- `atlas-streams-teardown` and `atlas-streams-manage` require user confirmation — do not bypass. An explicit "start X" in the user's message is not the confirmation: state what the action will do and get an explicit go-ahead first
- **BEFORE calling `atlas-streams-teardown` for a workspace**, you MUST first inspect the workspace with `atlas-streams-discover` to count connections and processors, then present this information to the user before requesting confirmation
- **BEFORE creating any processor**, you MUST validate all connections per the "Pre-Deployment Validation" section in [references/development-workflow.md](references/development-workflow.md)
- Deleting a workspace removes ALL connections and processors permanently
- After stopping a processor, state is preserved 45 days — then checkpoints are discarded
- `resumeFromCheckpoint: false` drops all window state — warn user first
- Moving processors between workspaces is not supported (must recreate)
- Dry-run / simulation is not supported — explain what you would do and ask for confirmation
- Always warn users about billing before starting processors
- Never hardcode API authentication credentials in processor pipelines — keep them in connection settings, where the MCP server redacts them from tool output

## Reference Files

| File | Read when... |
|------|-------------|
| [`references/pipeline-patterns.md`](references/pipeline-patterns.md) | Building or modifying processor pipelines |
| [`references/connection-configs.md`](references/connection-configs.md) | Creating connections (type-specific schemas) |
| [`references/development-workflow.md`](references/development-workflow.md) | Following lifecycle management or debugging decision trees |
| [`references/output-diagnostics.md`](references/output-diagnostics.md) | Processor output is unexpected (zero, low, or wrong) |
| [`references/sizing-and-parallelism.md`](references/sizing-and-parallelism.md) | Choosing tiers, tuning parallelism, or optimizing cost |
