# Processor Output Diagnostics Reference

## The Problem

A user says "my processor isn't outputting anything" or "output seems low." Before assuming something is broken, you must **classify the processor type** — low output may be perfectly normal.

## Processor Type Classification

### Category 1: Alert / Anomaly Detection

**Expected output:** Low or zero most of the time. Spikes during anomalous events.

Examples:
- Fraud detection (flags suspicious transactions)
- Threshold alerting (temperature > 100, latency > 500ms)
- Error monitoring (filters for error-level events)
- Security alerting (unusual login patterns)

**Green flags (healthy):**
- Zero output during normal conditions
- Occasional bursts during genuine anomalies
- DLQ is empty or near-empty

**Red flags (problem):**
- Zero output during a *known* anomaly event
- DLQ filling up with errors
- Processor state is FAILED

### Category 2: Data Transformation / Ingestion

**Expected output:** Roughly 1:1 with input volume. Output should be proportional to source.

Examples:
- Format conversion (Kafka → Atlas)
- Data enrichment (add fields, lookup)
- Schema normalization
- Archive pipelines (collection → collection)

**Green flags (healthy):**
- Output volume roughly matches input volume
- Consistent throughput over time

**Red flags (problem):**
- Output is zero while source has data
- Output is much lower than expected source volume
- Growing backlog (source advancing but output not keeping up)
- DLQ accumulating documents

### Category 3: Filter / Quality Gate

**Expected output:** Variable — depends on match rate of filter criteria.

Examples:
- Quality filtering (`$match` for valid records)
- Data routing (priority-based splitting)
- Deduplication
- Sampling

**Green flags (healthy):**
- Output is a consistent percentage of input
- Percentage aligns with expected data quality/match rate

**Red flags (problem):**
- Output drops to zero when source has data
- Sudden change in output ratio without a data source change
- DLQ filling up (filter errors, not just filtered-out data)

## Diagnostic Workflow

### Step 1: Classify the processor

Ask the user what the processor does, or inspect the pipeline:
- `atlas-streams-discover` → `inspect-processor` — read the pipeline stages

**Classification heuristics from pipeline:**
- Has `$match` with narrow conditions (e.g., `severity > 8`) → likely **Alert**
- Pipeline is mostly `$addFields`/`$project`/`$merge` → likely **Transformation**
- `$match` filters broadly (e.g., `status: "active"`) → likely **Filter**
- Has `$tumblingWindow` with `$match` inside → likely **Alert** (windowed anomaly detection)
- Has `$tumblingWindow` with `$group` only → likely **Transformation** (aggregation)

### Step 2: Check processor state

- `atlas-streams-discover` → `diagnose-processor`
- If state is FAILED → the problem is not low output, it's a crash. Read "Processor Startup Failures" in [development-workflow.md](development-workflow.md#processor-startup-failures) for the causes to check.

### Step 3: Check operational logs

- When the `diagnose-processor` report has no error text, it is in the [operational logs](https://www.mongodb.com/docs/atlas/atlas-stream-processing/monitoring/?utm_source=agent-skills#stream-processing-logs). They contain runtime errors: Kafka producer/consumer failures, schema serialization issues, OOM events, connection timeouts
- **Getting the logs:** use a streams tool only if its description says it returns logs. If none does, say so, run `diagnose-processor` anyway (or write out the call with the workspace and processor names), and have the user download the logs: in the Atlas UI, the workspace's ellipsis menu on the Stream Processing page, then **Download Logs** ([steps](https://www.mongodb.com/docs/atlas/atlas-stream-processing/monitoring/?utm_source=agent-skills#stream-processing-logs)), or with the Admin API's [Download Operational Logs](https://www.mongodb.com/docs/api/doc/atlas-admin-api-v2/operation/operation-downloadgroupstreamoperationallogs?utm_source=agent-skills) endpoint and their own credentials. New log lines take up to five minutes to appear.

### Before Steps 4 and 5: database access

Steps 4 and 5 read collections with the MongoDB `count` and `find` tools. Connect to the cluster that holds the collection first, with the server's connect tool (`atlas-connect-cluster` on the local server, which may create a temporary database user, so tell the user; `remote-atlas-connect` on the hosted one).

#### Without database access

Access is missing when `count` or `find` isn't in your tool list, the connect call fails, or a read returns an authorization error. Try the connect once; don't retry it, and don't ask for a connection string or database password in chat. Then keep diagnosing:
- **DLQ count:** take it from the `diagnose-processor` or `inspect-processor` stats. Zero rules out rejected documents only if the processor has a `dlq` setting and every failure route leads to it: each effective `onError` and each `$validate`'s `validationAction` is `"dlq"`. Otherwise failing documents are dropped without being counted (`$validate` discards by default), so compare the input and output counts instead. If the count is zero, not growing, and all of that holds, go to Step 6.
- **DLQ contents:** read the DLQ namespace from the processor's `dlq` setting (`inspect-processor`). Give the user a query to run in the Atlas UI's Data Explorer or in mongosh: filter `{"processorName": "<processor>"}`, sort `{"dlqTime": -1}`, limit 5, showing `operatorName` and `errInfo`. Ask them to paste the results.
- **Output:** compare the input and output counts in the same stats. For the newest output documents, give the same kind of query on the `$merge` target, sorted `{"_id": -1}`.
- Say which checks you couldn't run. State, stats, and the operational logs don't need database access.

### Step 4: Check DLQ

- Use MongoDB `count` on the DLQ collection with `query: {"processorName": "<processor>"}` (`count` takes `query`; `find` takes `filter`): several processors can share one DLQ collection (DLQ document shape: [Dead Letter Queue](https://www.mongodb.com/docs/atlas/atlas-stream-processing/monitoring/?utm_source=agent-skills#dead-letter-queue); its field names win if they differ)
- If it has documents → use MongoDB `find` with the same filter, `projection: {"operatorName": 1, "errInfo": 1, "dlqTime": 1}`, `sort: {"dlqTime": -1}`, and `limit: 5` to read the failing stage and reason. Leave out `doc` (the failed input payload) unless the reason doesn't explain the failure or the user asks for it
- Growing DLQ means documents are being *rejected*, not that nothing is flowing

### Step 5: Check output collection

- Use MongoDB `count` tool on the output collection
- Use MongoDB `find` with `sort: {"_id": -1}`, `limit: 5`, and a projection of only the fields you are checking (timestamps, fields the pipeline sets) to see the most recent documents
- Check timestamps — are documents recent?

### Step 6: Interpret based on processor type

Tell the user which type their processor is and how the answer would change for the others: zero output is normal for an alert, but a problem for a transformation.

| Processor type | Zero output | Low output | Action |
|---------------|-------------|------------|--------|
| **Alert** | Probably normal | Probably normal | Verify a known test event triggers output |
| **Transformation** | Problem — check connections, DLQ | Problem — check filters, DLQ | Debug pipeline and connections |
| **Filter** | Could be normal if no data matches | Could be normal | Verify filter criteria against actual source data |

## Common Diagnostic Patterns

Match the evidence to these patterns. `diagnose-processor` supplies state and stats; when its report lacks error text (such as "no partitions found") or restart history, get them from the operational logs.

| Symptom | Root Cause | Fix |
|---------|------------|-----|
| **Error 419 + "no partitions found"** | Kafka topic doesn't exist or is misspelled | Verify topic name with Kafka broker; check connection config |
| **State: FAILED + multiple restarts** | Connection-level error (bypasses DLQ) | Check operational logs for repeated error; fix connection config or pipeline |
| **State: STARTED + zero output + windowed pipeline** | Idle Kafka partitions blocking window closure | Add the source idle timeout (SKILL.md, Pipeline Rules & Warnings) |
| **State: STARTED + zero output + non-windowed** | Source has no data or filter too strict | Check if source (Kafka topic, collection) has data; review `$match` filters |
| **High `stats.stateSize` approaching tier memory** (from `inspect-processor`) | OOM risk — window state or pipeline too large | Past 70% of tier RAM, restart on a higher tier; read [sizing-and-parallelism.md](sizing-and-parallelism.md) to choose it |
| **DLQ count increasing** | Per-document processing errors | Read the failing stage and reason from the DLQ collection (Step 4) |

**When providing fix steps:**
- Name the most likely root cause the evidence supports, or state what evidence is needed
- Provide concrete, ordered steps (e.g., "stop → modify pipeline → confirm it saved → start"). Adding `partitionIdleTimeout` changes `$source`, which needs `resumeFromCheckpoint: false` on the modify once the processor has run: read [Checkpoint-Incompatible Changes](development-workflow.md#checkpoint-incompatible-changes) for the steps and what they discard. After the checkpoint is cleared, a Kafka source resumes from its consumer group's committed offsets; `auto_offset_reset` applies only when the group has none ([`$source`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-source.md?utm_source=agent-skills)).
- When `diagnose-processor` is blocked, denied, or inconclusive, walk the symptom → cause → fix table and deliver, for each likely cause, the fix and the evidence (diagnose output field or log line) that would confirm it

## Contextual Factors

Before concluding there's a problem, consider:

- **Time of day:** Business-hours-only data sources produce nothing at night
- **Seasonality:** Holiday periods, end-of-month spikes, etc.
- **Source health:** Is the source (Kafka topic, collection) actually receiving data?
- **Window timing:** Windowed processors only emit when the window closes — a 5-minute tumbling window outputs nothing for up to 5 minutes after start

