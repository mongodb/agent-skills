# Connection Configuration Reference

**Official examples repo**: https://github.com/mongodb/ASP_example — check quickstarts, example processors, and Terraform examples. Start with quickstarts.

**Live docs (authority for per-type fields, IAM permissions, and source/sink roles):**
- [Manage Connections](https://www.mongodb.com/docs/atlas/atlas-stream-processing/manage-connection-registry.md) — supported integration types and their source/sink roles. Where it disagrees with this file, follow it.
- [Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md) — per-type connection settings.
- Each stage's own page (e.g. [`$emit`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-emit.md)) — per-stage sink fields.

## Supported connection types

`Kafka`, `Cluster`, `S3`, `Https`, `AWSKinesisDataStreams`, `AWSLambda`, `SchemaRegistry`, `DataCatalog`, `AzureBlobStorage`, `GCPPubSub`, `Sample`

Source/sink roles per type: Kafka, Kinesis, Cluster change streams and Sample are sources; S3, Azure Blob Storage and GCP Pub/Sub are sink-only; HTTPS is enrichment or a terminal `$https` sink, never a `$source`; Lambda is `$externalFunction` only; SchemaRegistry and DataCatalog are metadata-only. The registry page above is the complete and current list — check it before assuming a type is unsupported.

**Common connection usage mistakes to avoid:**
- ❌ Using HTTPS connections as `$source` → HTTPS is for enrichment or sink only
- ❌ Setting `as` with `execution: "async"` → omit it whenever execution is async, sink or mid-pipeline; only sync stages take `as`
- ❌ Forgetting change streams exist → Atlas Cluster is a powerful source, not just a sink
- ❌ Using `$merge` with Kafka → Use `$emit` for Kafka sinks

**$externalFunction execution modes:**
- **`execution: "sync"`** — blocks until Lambda returns. Mid-pipeline it requires `as` to store the response; as a terminal sink the response has nowhere to go, so `as` may be omitted
- **`execution: "async"`** — non-blocking; **must omit `as`** (supplying both errors). Works as a sink or mid-pipeline.

## Connection Naming Best Practices

**CRITICAL**: Connection names should clearly indicate their actual targets to avoid confusion and prevent writing data to wrong destinations.

### Good Naming Patterns

**Match the actual target name:**
- Cluster connection to "ClusterRestoreTest" → name it `cluster-restore-test` or `ClusterRestoreTest`
- Cluster connection to "AtlasCluster" → name it `atlas-cluster` or `AtlasCluster`

**Use descriptive names with context:**
- `prod-kafka-orders` (indicates environment + service + purpose)
- `dev-atlas-main` (indicates environment + service + designation)
- `staging-s3-exports` (indicates environment + service + purpose)

### Bad Naming Patterns (AVOID)

❌ **Generic names that don't match targets:**
- Connection "atlascluster" pointing to "ClusterRestoreTest" ← CONFUSING!
- Connection "kafka" pointing to multiple different topics ← NOT SPECIFIC!

❌ **Reusing names across workspaces without context:**
- "myconnection" in workspace A and workspace B with different targets

❌ **Names that don't indicate connection type:**
- "connection1", "test", "temp" ← NO CONTEXT!

### Verification Workflow

**Before creating processors**, always inspect your connections to verify they point where you expect:
```
1. atlas-streams-discover → action: "list-connections"
2. atlas-streams-discover → action: "inspect-connection" for each
3. Verify connection name matches actual target (clusterName, bootstrapServers, url, etc.)
4. If mismatch exists, consider renaming or warn the user
```

See [development-workflow.md](development-workflow.md) "Pre-Deployment Connection Validation" section for the complete validation procedure.

## Important Notes
- HTTPS connections are for `$https` enrichment or as a terminal `$https` sink — they are NOT valid as `$source` data sources
- Store API authentication in connection settings, never hardcode in processor pipelines
- AWS connections (S3, Kinesis, Lambda) require IAM role ARN registered via Atlas Cloud Provider Access first
- Field names and required settings per type come from the Add a Connection docs page, not this file

## AWS Cloud Provider Access Prerequisites

**For S3, Kinesis, and Lambda connections:**

AWS connections (S3, Kinesis, Lambda) require that the IAM role ARN be **registered in the Atlas project via Cloud Provider Access** before creating the connection. This is a prerequisite — the connection creation will fail without it.

Mention this prerequisite when creating AWS connections or when creation fails with an IAM/role error. Skip it when the user confirms existing working AWS connections.

**Security best practice:** Use a dedicated IAM role per processor (or group of related processors) with least-privilege permissions scoped only to the specific S3 buckets, Kinesis streams, or Lambda functions that processor needs. Avoid sharing broad-access roles across unrelated processors.

## Region Mapping Reference

The `region` field for workspace creation uses Atlas-specific names that differ by cloud provider. Using the wrong format returns a cryptic `dataProcessRegion` error. Never pass the cloud name (e.g. `us-east-1`) directly. If unsure of the Atlas name, inspect an existing workspace with `atlas-streams-discover` → `inspect-workspace` and check `dataProcessRegion.region`.

## MCP Tool Behaviors for Connections

**Elicitation:** When required fields are missing, the build tool auto-prompts for them via an interactive form (MCP elicitation protocol). Do NOT manually ask the user for passwords or bootstrap servers — let the tool collect them.

**Auto-normalization:**
- `bootstrapServers` passed as array → auto-converted to comma-separated string
- `schemaRegistryUrls` passed as string → auto-wrapped in array
- Networking → moved between `networking` and `publicPrivateNetworking` by connection type (Lambda and GCP Pub/Sub use `publicPrivateNetworking`); setting `connectionId` infers `access.type: "PRIVATE_LINK"`; setting both fields to conflicting values throws

**Privilege default (not normalization):** if Cluster `dbRoleToExecute` is omitted, the tool silently substitutes a broad built-in role that grants read/write on every database in the cluster. Always pass `dbRoleToExecute` explicitly with a custom role scoped to the pipeline's source and sink databases; do not rely on the default.

**Immutability:** networking, the connection type, and the connection's region cannot be modified after creation (`STREAM_NETWORKING_CANNOT_BE_MODIFIED`, `STREAM_CONNECTION_REGION_CANNOT_BE_MODIFIED`). Delete and recreate, confirming with the user first; deleting a connection breaks processors that reference it. Auth/credential fields are updatable in place via `update-connection`.

**Kafka enums are closed:** `authentication.mechanism` accepts `PLAIN`, `SCRAM-256`, `SCRAM-512`, `OAUTHBEARER`, or `AWS_MSK_IAM`; `security.protocol` accepts `SASL_SSL`, `SASL_PLAINTEXT`, or `SSL`. mTLS (`mechanism: "NONE"`) and `plaintext` are rejected by the tool and need the Admin API or Atlas UI. For Amazon MSK IAM auth, use `mechanism: "AWS_MSK_IAM"` with `authentication: { aws: { roleArn: "<arn>" } }` — no username/password.

**Private networking by type:** Kafka supports PrivateLink and VPC Peering. Lambda and GCP Pub/Sub private networking goes in `connectionConfig.publicPrivateNetworking` (not `networking`). GCP Pub/Sub is sink-only — `$emit` supplies `topic`, `projectId`, and `region` on the stage.

## connectionConfig by type

The full field reference per type is the [Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md) docs page. Tool-specific notes:

- **Kafka:** `bootstrapServers` is a comma-separated string, not an array. For Confluent Cloud, use `mechanism: "PLAIN"` with your API key as `username` and API secret as `password`.
- **Cluster (Atlas):** `clusterName` is required and must be a cluster in the same project (verify with `atlas-list-clusters`). `dbRoleToExecute`: see the privilege default above. Optional `clusterGroupId` for cross-project (requires org-level enablement).
- **SchemaRegistry:** `connectionType` MUST be `"SchemaRegistry"` (not `"Kafka"` or `"Https"`). `provider` is optional and defaults to `"CONFLUENT"`, the only supported value. `schemaRegistryUrls` is an array (the tool auto-wraps a string). `schemaRegistryAuthentication.type`: `"USER_INFO"` or `"SASL_INHERIT"`. Elicitation collects secrets — don't ask the user for them directly.
- **DataCatalog:** Iceberg catalog connection for `$iceberg` sinks. `catalogProvider` is required and cannot be changed after creation; `catalogUrl` is the HTTPS base URL only. Unity authenticates with a Databricks service principal; Horizon uses key-pair auth with an unencrypted PKCS#8 PEM. A DataCatalog connection holds catalog credentials only — the `$iceberg` sink still needs a separate storage connection. When your `$iceberg` stage uses a Unity catalog, it must set `mode: "insert"` — Unity does not support `cdc`.
- **Sample:** No connectionConfig required. `sample_stream_solar` is the sample format (auto-created with `includeSampleData: true`).

### PrivateLink Reference (All Vendors)

Via the MCP tool, PrivateLink vendors are: AWS `CONFLUENT`/`MSK`/`S3`/`KINESIS`/`LAMBDA`, Azure `EVENTHUB`/`CONFLUENT`, GCP `CONFLUENT`/`PUBSUB`, and `GENERIC`. Omitting `vendor` defaults to `GENERIC`; the value is normalized to uppercase, and `PUBSUB` also requires `region`. Create a project-level PrivateLink first, then reference it in the connection's `networking.access` config.

**Step 1: Create project-level PrivateLink** via `atlas-streams-build` resource='privatelink'. The field is `provider`; there is no `privateLinkProvider`. The vendor settings go inside the `privateLinkConfig` wrapper (a flat payload fails validation) — complete call shape:

```json
{
  "resource": "privatelink",
  "privateLinkConfig": {
    "provider": "AWS",
    "vendor": "CONFLUENT",
    "dnsDomain": "<confluent-dns-domain>",
    "dnsSubDomain": []
  }
}
```

| Provider | Vendor | Required privateLinkConfig fields |
|----------|--------|----------------------------------|
| AWS | CONFLUENT | provider, vendor, region, serviceEndpointId, dnsDomain (supply when required, or set after creation while unset/`IDLE`), dnsSubDomain (array; empty only for serverless clusters, 1 or 3 for dedicated) |
| AWS | MSK | provider, vendor, arn; authenticationScheme optional (`TLS`/`SASL_SCRAM`/`IAM`, default `SASL_SCRAM`) |
| AWS | S3 | provider, vendor, region, serviceEndpointId (`com.amazonaws.<region>.s3`) |
| AWS | KINESIS | provider, vendor, region, serviceEndpointId (`com.amazonaws.<region>.kinesis-streams`) |
| AWS | LAMBDA | provider, vendor, region, serviceEndpointId (`com.amazonaws.<region>.lambda`) |
| AZURE | EVENTHUB | provider, vendor, region, dnsDomain, serviceEndpointId (full Azure Resource ID) |
| AZURE | CONFLUENT | provider, vendor, region, dnsDomain, azureResourceIds |
| GCP | CONFLUENT | provider, vendor, region, dnsDomain, gcpServiceAttachmentUris |
| GCP | PUBSUB | provider, vendor, region (required) — omit `dnsDomain` (Atlas derives it), `serviceEndpointId`, and `gcpServiceAttachmentUris` |
| GCP | GENERIC (default) | provider, vendor, region, dnsDomain, gcpServiceAttachmentUris (exactly 1 or 3); omit serviceEndpointId. Feature-flagged. |
| AZURE | GENERIC (default) | provider, vendor, region, dnsDomain (must end in `servicebus.windows.net`), serviceEndpointId (EventHub namespace resource ID) |

AWS rejects vendor `GENERIC`; name a specific AWS vendor (CONFLUENT, MSK, S3, KINESIS, or LAMBDA).

**Step 2: Reference in connection networking config:**
```json
{
  "networking": {
    "access": {
      "type": "PRIVATE_LINK",
      "connectionId": "<PrivateLink _id from Step 1>"
    }
  }
}
```

Use `atlas-streams-discover` action='get-networking' to list project-level PrivateLink endpoints (and Atlas account details for a provider/region). It does **not** list VPC peerings — peerings are managed with `accept-peering`/`reject-peering` and `teardown`.

**Note:** Networking config cannot be modified after connection creation (`STREAM_NETWORKING_CANNOT_BE_MODIFIED`). Record the config, list dependent processors, and confirm with the user before deleting and recreating the connection.
