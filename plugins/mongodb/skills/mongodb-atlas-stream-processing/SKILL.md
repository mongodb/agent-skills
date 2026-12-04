---
name: mongodb-atlas-stream-processing
description: "Build and operate MongoDB Atlas Stream Processing (ASP) workspaces and pipelines for streaming data and event processing. Manage processors and lifecycle operations; debug diagnostics and size tiers. Configure Kafka and Atlas cluster connections as well as S3 and Azure Blob storage. Use GCP Pub/Sub and Kinesis connections or Lambda and HTTPS integrations. Manage Schema Registry and Apache Iceberg catalogs including Unity and Horizon. Set up PrivateLink and private endpoints or VPC peering. Use multi-sink and dual-write patterns to write to both MongoDB and Kafka. NOT for general MongoDB queries or Atlas cluster management. Requires MongoDB MCP Server with Atlas API credentials."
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
- Atlas API credentials (`apiClientId` and `apiClientSecret` — a project-scoped key; never an org-owner key)

The 4 tools: `atlas-streams-discover`, `atlas-streams-build`, `atlas-streams-manage`, `atlas-streams-teardown`.

**All operations require an Atlas project ID.** If unknown, call `atlas-list-projects` first to find your project ID.

**Read-only mode:** if the MCP server runs with `--readOnly`, only `atlas-streams-discover` works. `build`, `manage`, and `teardown` all fail — do not retry them; explain the restriction and give the user the equivalent Atlas UI or Admin API steps.

**Defaults over questions.** When a create request omits a name or a field you can derive, pick a sensible default (a purpose-based name, region near the data, SP10, `test` as the database), state every default you chose, and proceed. Ask only for choices that are expensive to reverse; connection credentials (passwords, API-key headers) route through the tool's elicitation via the minimal create — ask in chat only if elicitation demonstrably did not fire. Split the two kinds of credential: a credential that belongs in a call field (a Kafka password, an `X-Api-Key` header) is asked for and placed in its connection config; the MCP server's own API credentials are never asked for, never read out of its environment, and never placed in a shell command — they are redacted in the server's output and wielded only by reconnecting it, or by the Atlas CLI with its own login. When composing without the tools, write the call with placeholders for values you cannot derive (for example `<project-id>`) rather than blocking on them.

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
| `diagnose-processor` | Full health report: state, autoscaling, stats, health warning, DLQ config, pipeline, connection health, recommended actions. **It returns no error log or log lines** — for actual errors use the Atlas UI Logs tab or read the DLQ collection. When reporting a stopped or created processor, mention that its checkpoint state is retained 45 days at no charge |
| `get-networking` | Project-level PrivateLink endpoints. Optional: `cloudProvider` + `region` to get Atlas account details for PrivateLink setup. **It does not list VPC peerings** — peerings are only accepted/rejected (`manage`) or torn down (`teardown`) |

**Pagination** (all list actions): `limit` (1-100, default 20), `pageNum` (default 1).
**Response format**: `responseFormat` applies only to the list actions (`"concise"` default) and to `inspect-workspace` (`"detailed"` default). `inspect-connection`, `inspect-processor`, and `diagnose-processor` are always detailed: the field is accepted but ignored, not rejected.
**Parameter naming:** `inspect-processor`, `inspect-connection`, and `diagnose-processor` take `resourceName` (not `processorName` or `connectionName`). `workspaceName` is required for all actions except `list-workspaces` and `get-networking`.

### atlas-streams-build — ALL create operations
| Resource | Key parameters |
|----------|---------------|
| `workspace` | `cloudProvider`, `region` (Atlas name, not the cloud name: AWS `us-east-1` is `VIRGINIA_USA`, GCP `us-central1` is `US_CENTRAL1`; the wrong format fails with a cryptic `dataProcessRegion` error; on any region failure, retry with the matching label from the Region Mapping Reference in connection-configs.md — never the cloud name the error message quotes (errors use cloud names the API rejects)), `tier` (default SP10), `includeSampleData` |
| `connection` | `connectionName`, `connectionType` (exact values: `Kafka`/`Cluster`/`S3`/`Https`/`AWSKinesisDataStreams`/`AWSLambda`/`SchemaRegistry`/`GCPPubSub`/`AzureBlobStorage`/`Sample`/`DataCatalog`), `connectionConfig` |
| `processor` | `processorName`, `pipeline` (must start with `$source`, end with a sink stage: `$merge`/`$emit`/`$iceberg`/`$https`/`$externalFunction`), `dlq` (omit unless the user asks for one or a stage needs it, and offer it for production processors — without one, failing documents are silently dropped), `autoStart`, `processorTier`, `autoscaling` |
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

**Routing phrases that map to these tools:** "VPC peering request" → `accept-peering`/`reject-peering`; "remove/tear down peering" → `teardown` with `resource: "peering"`; "PrivateLink for S3/Kinesis/Azure/GCP" or "private endpoint" → `build` with `resource: "privatelink"`; "write to MongoDB and Kafka" / "multiple sinks" / "fan out" → the chained-processors pattern (one terminal sink per pipeline). These requests are stream-processing work — use these tools, not cloud-provider CLIs.

**Before deleting a workspace**, inspect it first:
1. `atlas-streams-discover` → `inspect-workspace` — get connection/processor counts
2. Present to user: "Workspace X contains N connections and M processors. Deleting permanently removes all. Proceed?"
3. Wait for confirmation before calling `atlas-streams-teardown`

## CRITICAL: Validate Before Creating Processors

**Recall, then verify.** Compose from what you know; before you commit a name to a pipeline, change a stage or field, or tell the user something is unsupported, settle it against the public docs:

1. Open both indexes in full and match by description: [stages](https://www.mongodb.com/docs/atlas/atlas-stream-processing/stream-aggregation-stages.md), [operators](https://www.mongodb.com/docs/atlas/atlas-stream-processing/stream-aggregation-operators.md). Every docs page serves markdown with `.md` appended to its URL.
2. Open the page the index links for that stage or operator. Take the syntax block from that page, not from memory of it.
3. Never build a docs URL from a guessed name. A stage that is not in the index is not a stage; there is nothing to fetch. (Known index gap: `$iceberg` has its own page, `sp-agg-iceberg.md`, without an index entry — trust the page.)
4. If the page will not load, make one docs search: `search-knowledge` with the stage and field named, e.g. "sp-agg-emit S3 path config.outputFormat". A result pointing at `github.com/mongodb/agent-skills` is this skill echoing itself from `main`, not confirmation.
5. If that leaves it unresolved, use your best reading and say it is unverified. This step is unconditional whenever a web tool is connected, and it happens before you show the user a stage, not after access is granted — run the fetch, cite the page, then compose; reserve "unverified" for actual fetch failures.

**Hard rule:** never compose a `$source`, `$merge`, or `$emit` stage that you have not settled against its docs page this conversation, or explicitly flagged unverified because a fetch failed or no web tool is connected. An agent that wrote the stage from memory while a web tool was connected has skipped a required step, whatever the answer's quality. The rule covers capability claims: a "can stream processing do X?" question is an index question — check the stage indexes before telling the user something is unsupported, because a reference file's silence is not evidence of absence.

A 404, a failed fetch, or a page that does not mention something is not evidence that a stage, operator, or field is unsupported. Only the index (stages, operators) or the item's own page (fields) can support "unsupported". In the answer, name the docs page that settled anything you were unsure of, or say it is unverified. This catches errors like `prefix` vs `path` for S3 `$emit`.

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

**Engine facts the docs under-document:** ASP supports `$$ROOT` for the whole document (`$$CURRENT` aliases it until a stage rebinds it, so prefer `$$ROOT`); some MCP server versions reject both through `atlas-streams-build` — if yours does, use explicit fields or deploy via `modify-processor`/the Admin API. `$$NOW`, `$$CLUSTER_TIME`, and `$$USER_ROLES` are unavailable (`$$NOW` substitute: `{"$currentDate": {}}` for processing time, `{"$meta": "stream.source.ts"}` or a payload field for event time). `$$SEARCH_META` evaluates to missing rather than throwing. `$where` and `$accumulator` are rejected. `$function` may be flag-gated on some deployments; if rejected, ask MongoDB support or use an alternative expression. `$createUUID` is available: `{"eventId": {"$createUUID": {}}}`.

**Use supported sources and sinks:** HTTPS is not a `$source`; the Https connection powers `$https`, which **enriches documents mid-pipeline** (response stored via `as`) and can also be the terminal sink; Kafka sources need `topic`; Lambda uses `$externalFunction`, never `$emit`; deployed pipelines need exactly one terminal sink (`$merge`, `$emit`, `$iceberg`, `$https`, `$externalFunction`); `$validate` supports only `"discard"` or `"dlq"`. Sharp edges: Kinesis `$source` uses `stream` plus `config.consumerARN` (an Enhanced Fan-Out consumer registered before creation) and `$emit` needs `partitionKey`; S3 `$emit` uses `path`, not `prefix`; change-stream `$source` takes `config.fullDocument: "updateLookup"` for full documents.

Per-stage field lists and JSON syntax: check the stage's docs page (procedure above) and [references/pipeline-patterns.md](references/pipeline-patterns.md). Confirm AWS IAM roles are registered through Atlas Cloud Provider Access before creating connections. For SchemaRegistry, use its distinct connection type and lowercase schema types; for DataCatalog, use `catalogProvider` with `catalogUrl` and reference it from `$iceberg.catalog.connectionName` — see [references/connection-configs.md](references/connection-configs.md).

## MCP Tool Behaviors

**Elicitation:** Elicitation only fires when a create call is missing fields. To collect connection details (bootstrap servers, credentials, API-key headers) without them transiting the chat, send the minimal create: `resource: "connection"` with only `projectId`, `workspaceName`, `connectionName`, and `connectionType` — omit every field the user could supply. The server prompts interactively for exactly what's missing; you see only the redacted result. After submission, run `inspect-connection` to verify what landed. Ask in chat only if elicitation demonstrably did not fire (missing-field error, or the user reports no prompt appeared). Do NOT pre-collect connection config in chat to save a round trip — that suppresses the prompt and puts secrets in the transcript.

The tool normalizes `bootstrapServers` arrays and `schemaRegistryUrls` strings; Lambda, GCP Pub/Sub, and Azure Blob Storage networking uses `publicPrivateNetworking`. If Cluster `dbRoleToExecute` is omitted the tool silently substitutes the broad built-in role `readWriteAnyDatabase` (read/write on every database in the cluster). The field takes a single `{role, type}` — built-in roles through this field are cluster-wide; there is no per-database built-in scoping. To scope, create a role in Atlas (`read` on the source database plus `write` on the sink database) and pass `{role: "<that-role-name>", type: "CUSTOM"}` — a CUSTOM role must already exist in Atlas, so this costs the user one step. Derive the role from the pipeline, state the choice and the tradeoff, and proceed; do not block the creation on the choice, and never let the broad default pass silently.

**Pipeline validation at build time** (`atlas-streams-build` only):
- The **first stage must be `$source`**, and pipelines containing `$$NOW` or `$$CURRENT` are rejected. MCP server 3.4.0 accepts `$$ROOT` here; older servers reject it too. (`$$CLUSTER_TIME` and `$$USER_ROLES` are not in this validator — the engine rejects them when the processor starts.)
- Every referenced connection — including the DLQ connection — is checked to exist. If the connection listing itself fails, the check is skipped silently.
- **The terminal-sink check is not performed by MCP** — starting with `$source` and ending with exactly one sink is an API/engine requirement, so validate it yourself before calling the tool.

**DLQ:** Do not add one unless requested or a stage needs it. If any stage's effective `onError` is `"dlq"` (`$https` defaults to it), include the actual `dlq: {connectionName, db, coll}` block in the processor — describing the DLQ in prose without the block silently drops those documents.

On create, autoscaling is passed in processor `options`; on modify, omission preserves it and `{enabled: false}` disables it.

See [references/sizing-and-parallelism.md](references/sizing-and-parallelism.md) for autoscaling and tier behavior. `includeSampleData` defaults to `true`. Regions use Atlas-specific names that differ from cloud-provider names, and a wrong format fails with a cryptic `dataProcessRegion` error; never pass the cloud name directly. If unsure of the Atlas name, inspect an existing workspace (`inspect-workspace` → `dataProcessRegion.region`) or fetch the docs.

For source/sink support, networking, and connection configuration by type, see [references/connection-configs.md](references/connection-configs.md). Remember: Kafka uses `$emit`, not `$merge`; async `$externalFunction` stages must omit `as`.

## Core Workflows

### Setup from scratch
1. `atlas-streams-discover` → `list-workspaces` (check existing)
2. `atlas-streams-build` → `resource: "workspace"` (region near data, SP10 for dev)
3. `atlas-streams-build` → `resource: "connection"` (for each source/sink/enrichment)
4. **Validate connections:** `atlas-streams-discover` → `list-connections` + `inspect-connection` for each — verify names match targets, present summary to user
5. Settle stage and field names with the docs lookup above. Fetch relevant examples from https://github.com/mongodb/ASP_example
6. `atlas-streams-build` → `resource: "processor"` (add a DLQ only if requested or needed by a stage's default error handling)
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
See the `modify-processor` row in the tool matrix above: CREATED, STOPPED, and FAILED modify directly; STARTED needs `stop-processor` first; S3 `$emit` processors are reported as not modifiable (not stated in the public docs — verify before relying on it); window and `$source` changes need a start with `resumeFromCheckpoint: false`.

**Debug a failing processor:**
1. `atlas-streams-discover` → `diagnose-processor` — one-shot health report. Always call this first. It returns no error log; for the actual failure text use the Atlas UI processor Logs tab or the DLQ collection.
2. Identify the likely cause from evidence; if inconclusive, state what evidence is needed rather than guessing.
3. Use [references/output-diagnostics.md](references/output-diagnostics.md) to interpret symptoms, then give ordered fix or evidence-gathering steps.

### Chained processors (multi-sink pattern)
**CRITICAL: A single pipeline can only have ONE terminal sink** (`$merge`, `$emit`, `$iceberg`, `$https`, or `$externalFunction`). When users request multiple output destinations (e.g., "write to Atlas AND emit to Kafka"), you MUST acknowledge the single-sink constraint and propose chained processors using an intermediate destination. See [references/pipeline-patterns.md](references/pipeline-patterns.md) for the full pattern with examples.

## Pre-Deploy & Post-Deploy Checklists

See [references/development-workflow.md](references/development-workflow.md) for the complete pre-deploy quality checklist (connection validation, pipeline validation) and post-deploy verification workflow.

## Tier Sizing & Performance

**Tier guidance:** the control plane **enforces** the minimum tier the engine reports for a pipeline. Starting below that minimum is rejected with "current tier is below the minimum tier required by this pipeline", and the same check runs on modify, including against the autoscaling `minTier`. `$function` (JavaScript UDF) and `$sessionWindow` pipelines are best sized at **SP30** for headroom; the engine does not raise their minimum tier, so a lower tier is accepted. `$tumblingWindow`/`$hoppingWindow` usually fit SP10–SP30; very large window state may need SP50. `$function` may be flag-gated on some deployments; ask MongoDB support to enable it if rejected.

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
