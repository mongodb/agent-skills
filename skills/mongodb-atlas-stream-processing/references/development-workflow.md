# Development Workflow Reference

Stage choice and placement: [pipeline-patterns.md](pipeline-patterns.md).

## 5-Phase Development Lifecycle

### Phase 1: Project Setup

**Goal:** Workspace and connections ready.

1. Discover existing resources:
   - `atlas-streams-discover` → `list-workspaces` — see what already exists
   - If workspace exists, `inspect-workspace` to review config

2. Create workspace (if needed):
   - `atlas-streams-build` → `resource: "workspace"`
   - Choose region close to your data sources
   - Start with `tier: "SP10"` for development
   - For test data, add a `Sample` connection (SKILL.md, MCP Tool Behaviors)

3. Verify workspace:
   - `atlas-streams-discover` → `inspect-workspace` — confirm state and region

### Phase 2: Connection Development

**Goal:** All data sources and sinks connected and verified.

1. Identify required connections:
   - Source connections (Kafka, Cluster change streams, Kinesis, Sample)
   - Sink connections (Cluster for `$merge`, Kafka for `$emit`, S3, Kinesis)
   - Enrichment connections (Https for `$https`, Cluster for `$lookup`)

2. Create each connection (minimal create):
   - `atlas-streams-build` → `resource: "connection"` with the minimal create (SKILL.md, Elicitation)
   - See [connection-configs.md](connection-configs.md) for type-specific schemas

3. Verify connections:
   - `atlas-streams-discover` → `list-connections` — confirm all created
   - `atlas-streams-discover` → `inspect-connection` for each — verify state and config

### Phase 3: Processor Development

**Goal:** Working processor with validated pipeline.

#### Pre-Deployment Connection Validation (MANDATORY)

Validate every connection the pipeline references (SKILL.md requires it before any processor create).

**Step 1: List all connections in workspace**
```
atlas-streams-discover → action: "list-connections", workspaceName: "<your-workspace>"
```
Verify all required connections exist.

**Step 2: Inspect EACH connection referenced in pipeline**

For EVERY `connectionName` in your pipeline (source, sink, enrichment), inspect it:
```
atlas-streams-discover → action: "inspect-connection",
                         workspaceName: "<your-workspace>",
                         resourceName: "<connection-name>"
```

**Verify for each connection:**
- [ ] Connection exists and state is READY
- [ ] Connection type fits the stage that names it (roles: [connection-configs.md](connection-configs.md))
- [ ] Connection name matches actual target (avoid confusion):
  - ⚠️ BAD: connection "atlascluster" → actual target "ClusterRestoreTest"
  - ✅ GOOD: connection "cluster-restore-test" → actual target "ClusterRestoreTest"
- [ ] For Cluster connections: verify the `clusterName` field points to the intended cluster

**Step 3: Present validation summary to user**

Always show the user what connections will be used:
```
"Before creating processor '<name>', I've verified your connections:
 - ✅ sample_stream_solar → Sample data (READY)
 - ⚠️ atlascluster → ClusterRestoreTest (READY)
      Warning: Connection name 'atlascluster' doesn't match actual cluster 'ClusterRestoreTest'
 - ✅ weather-api → https://api.example.com/v1/... (READY)

Proceed with processor creation?"
```

**Step 4: Wait for user confirmation if warnings exist**

If any connection name doesn't match its target, ask the user to confirm before proceeding.

**Step 5: Only then create the processor**

This validation workflow prevents:
- Creating processors with non-existent connections (fails immediately)
- Writing data to unexpected clusters (e.g., "atlascluster" → "ClusterRestoreTest" instead of "AtlasCluster")
- Confusion when verifying output data later

#### Incremental Pipeline Development

Follow incremental pipeline development — test at each step:

**Step 1: Basic connectivity**
```json
[
  {"$source": {"connectionName": "my-source"}},
  {"$merge": {"into": {"connectionName": "my-sink", "db": "test", "coll": "step1"}}}
]
```
Create with `autoStart: false` and start only after the user confirms (SKILL.md, Safety Rules). Verify documents flow, then stop the processor.

**Step 2: Add filtering**
```json
[
  {"$source": {"connectionName": "my-source"}},
  {"$match": {"status": "active"}},
  {"$merge": {"into": {"connectionName": "my-sink", "db": "test", "coll": "step2"}}}
]
```
Modify pipeline (`stop` → `modify-processor` → `start`). Verify filtered output.

**Step 3: Add transformations**
```json
[
  {"$source": {"connectionName": "my-source"}},
  {"$match": {"status": "active"}},
  {"$addFields": {"processed_at": {"$currentDate": {}}}},
  {"$project": {"userId": 1, "amount": 1, "processed_at": 1}},
  {"$merge": {"into": {"connectionName": "my-sink", "db": "test", "coll": "step3"}}}
]
```

**Step 4: Add windowing or enrichment** (if needed)

**Step 5: Add error handling**
- DLQ: follow SKILL.md's DLQ rule. Use `"fail"` only when the user asks for fail-fast behavior.
- Add `$ifNull` for optional enrichment fields

### Phase 4: Testing & Validation

**Goal:** Processor verified working correctly.

1. Confirm processor state:
   - `atlas-streams-discover` → `inspect-processor` — state should be STARTED

2. Run diagnostics:
   - `atlas-streams-discover` → `diagnose-processor` — full health report

3. Verify data flow and classify output volume: [output-diagnostics.md](output-diagnostics.md) (DLQ and output checks, Steps 4-6)

### Phase 5: Production Deployment

**Goal:** Processor running at appropriate tier with monitoring.

1. Right-size the tier:
   - See [sizing-and-parallelism.md](sizing-and-parallelism.md) for tier selection

2. Use descriptive processor names (e.g., `fraud-detector`, `order-enricher`, `iot-rollup`)

## Debugging Decision Trees

### Connection Failures
1. `atlas-streams-discover` → `inspect-connection` — check state
2. If Cluster: verify cluster exists in project (`atlas-list-clusters`)
3. If AWS (S3/Kinesis/Lambda): verify IAM role ARN is registered in Cloud Provider Access
4. If Https: verify URL is reachable and auth headers are in connection config

### Processor Startup Failures
1. `atlas-streams-discover` → `diagnose-processor` — check state and stats
2. If FAILED: locate the failing stage from state and stats; where the error text is: SKILL.md, `diagnose-processor` row
3. Common causes:
   - A pipeline rule from SKILL.md (Pipeline Rules & Warnings) broken
   - **Referenced connection doesn't exist** — validate with `list-connections` first
   - **Connection name doesn't match expected target** — inspect connection to verify actual cluster/resource
   - OOM — tier too small for pipeline complexity

### Processing Errors (Running but DLQ filling up)
1. Read the failing stage and reason from the DLQ collection ([output-diagnostics.md](output-diagnostics.md), Step 4)
2. Common causes:
   - Schema mismatches in source data
   - `$https` enrichment failures (API down, auth expired)
   - Type errors in `$addFields` or `$project` expressions
3. Fix: `stop-processor` → `modify-processor` (fix pipeline) → `start-processor`

### Performance Issues (Running but slow)
1. `atlas-streams-discover` → `diagnose-processor` — check stats
2. Check `stats.stateSize` in `inspect-processor` against the memory limit in [sizing-and-parallelism.md](sizing-and-parallelism.md)
3. Check placement ([pipeline-patterns.md](pipeline-patterns.md)) and parallelism ([sizing-and-parallelism.md](sizing-and-parallelism.md))

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| Processor FAILED on start | Pipeline rule broken, missing connection | `diagnose-processor` → fix pipeline from state/stats; error text: [operational logs](https://www.mongodb.com/docs/atlas/atlas-stream-processing/monitoring/#stream-processing-logs) |
| DLQ filling up | Schema mismatch, `$https` failures, type errors | Read DLQ reasons ([output-diagnostics.md](output-diagnostics.md), Step 4) → fix pipeline or connection |
| Zero output (transformation) | Connection issue, wrong topic, filter too strict | Check source health → verify connections → check `$match` |
| Zero output (alert) | Probably normal — no anomalies detected | Verify with known test event |
| Windows not closing, OOM | See [output-diagnostics.md](output-diagnostics.md) | |
| Slow throughput | Low parallelism on I/O stages | See [sizing-and-parallelism.md](sizing-and-parallelism.md) |
| 404 on workspace | Doesn't exist or misspelled | `discover` → `list-workspaces` |
| 409 on create | Name already exists | Inspect existing resource or pick new name |
| 402 Payment Required | No payment method on the organization | SKILL.md, Tiers & Billing |
| "processor must be stopped" | Tried to modify running processor | `manage` → `stop-processor` first |
| "must choose at least one role" | Cluster connection whose `dbRoleToExecute` has no `role` | Pass a scoped CUSTOM role (SKILL.md, MCP Tool Behaviors) |
| "No cluster named X" | Cluster doesn't exist in project | `atlas-list-clusters` to verify |
| IAM role ARN not found | ARN not registered in project | Register via Atlas → Cloud Provider Access |
| dataProcessRegion format | Wrong region format | Pick a label from the Region Mapping Reference in [connection-configs.md](connection-configs.md) |
| 401 / 403 on API call | The MCP server's API key is invalid, expired, or has no role in this project | Ask the user to check the key and its project role in Atlas (SKILL.md, Safety Rules) |
| 429 rate limit | Too many API calls | Wait and retry; avoid tight loops of discover calls |

## Pre-Deploy Quality Checklist

Before creating a processor, verify:

- [ ] Connections validated per Pre-Deployment Connection Validation above
- [ ] Pipeline follows SKILL.md (Pipeline Rules & Warnings, MCP Tool Behaviors)
- [ ] Present each sink target to the user before deploy: the `db.coll` a `$merge` writes to (and its `whenMatched` mode), the topic for `$emit`, the bucket/path for `$iceberg`, the endpoint for `$https`. If the target collection already holds data, state what `whenMatched` will do to it (replace, merge, or delete) and confirm
- [ ] `$externalFunction` stages set `execution` explicitly
