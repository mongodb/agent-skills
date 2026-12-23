# Connection Configuration Reference

**Working examples:** see ASP_example at the top of [pipeline-patterns.md](pipeline-patterns.md).

**Live docs (authority for per-type fields, IAM permissions, and source/sink roles):**
- [Manage Connections](https://www.mongodb.com/docs/atlas/atlas-stream-processing/manage-connection-registry.md?utm_source=agent-skills) — supported integration types and their source/sink roles.
- [Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md?utm_source=agent-skills) — per-type connection settings.
- Each stage's own page (e.g. [`$emit`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-emit.md?utm_source=agent-skills)) — per-stage sink fields.

## Supported connection types

Types the MCP tool accepts (its `connectionType` enum is the authority):

`Kafka`, `Cluster`, `S3`, `Https`, `AWSKinesisDataStreams`, `AWSLambda`, `SchemaRegistry`, `DataCatalog`, `AzureBlobStorage`, `GCPPubSub`, `Sample`

Source/sink roles per type are on the registry page above, the complete and current list; check it before assuming a type is unsupported. Not in its table: SchemaRegistry and DataCatalog are metadata-only (never a stage's own `connectionName`), and Sample is a test source. A Cluster connection is a change-stream source as well as a sink.

For Lambda (`$externalFunction`) sync and async modes and when `as` applies, read the [`$externalFunction`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-externalfunction.md?utm_source=agent-skills) page.

## Connection Naming Best Practices

Name each connection after its actual target, so nobody writes data to the wrong destination.

### Good Naming Patterns

**Match the actual target name:**
- Cluster connection to "ClusterRestoreTest" → name it `cluster-restore-test` or `ClusterRestoreTest`
- Cluster connection to "AtlasCluster" → name it `atlas-cluster` or `AtlasCluster`

**Use descriptive names with context:**
- `prod-kafka-orders` (indicates environment + service + purpose)
- `dev-atlas-main` (indicates environment + service + designation)
- `staging-s3-exports` (indicates environment + service + purpose)

Verify names against targets with [Pre-Deployment Connection Validation](development-workflow.md#pre-deployment-connection-validation-mandatory); for Cluster connections, `inspect-connection` already prints a note when the name differs from `clusterName`.

## Important Notes
- Store API authentication in connection settings, never hardcode in processor pipelines
- Field names and required settings per type come from the Add a Connection docs page, not this file

## Cloud Provider Access Prerequisites

Connections to cloud services authenticate as an identity the Atlas project must already trust: an AWS IAM role registered through Cloud Provider Access (S3, Kinesis, Lambda), an Azure service principal (Blob Storage), or a GCP service account (Pub/Sub). Without it, connection creation fails. Which types need it and the setup steps are on [Manage Connections](https://www.mongodb.com/docs/atlas/atlas-stream-processing/manage-connection-registry.md?utm_source=agent-skills); the permissions each type needs are in its section of [Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md?utm_source=agent-skills).

Mention this prerequisite when creating one of these connections or when creation fails with a role or permission error. Skip it when the user confirms existing working connections of that type.

**Security best practice:** Use a dedicated IAM role per processor (or group of related processors) with least-privilege permissions scoped only to the specific S3 buckets, Kinesis streams, or Lambda functions that processor needs. Avoid sharing broad-access roles across unrelated processors.

## Region Mapping Reference

Workspace `region` labels accepted by the API, by provider:

- **AWS** (city labels): `VIRGINIA_USA` us-east-1, `OHIO_USA` us-east-2, `OREGON_USA` us-west-2, `MONTREAL_CAN` ca-central-1, `SAOPAULO_BRA` sa-east-1, `DUBLIN_IRL` eu-west-1, `LONDON_GBR` eu-west-2, `PARIS_FRA` eu-west-3, `FRANKFURT_DEU` eu-central-1, `MUMBAI_IND` ap-south-1, `SINGAPORE_SGP` ap-southeast-1, `SYDNEY_AUS` ap-southeast-2, `TOKYO_JPN` ap-northeast-1, `SEOUL_KOR` ap-northeast-2
- **GCP** (uppercased): `US_CENTRAL1`, `US_EAST4`, `US_WEST1`, `EUROPE_WEST1`, `ASIA_SOUTH1`
- **Azure** (unchanged): `eastus`, `eastus2`, `westus`, `westeurope`, `northeurope`, `brazilsouth`, `australiaeast`, `eastasia`, `southeastasia`

Use only these labels, including when retrying after a region error. If a listed label is rejected, the region isn't available to this project: say so and offer the others.

If the user names a region that isn't listed, say this list doesn't include it and offer the nearest listed region. Give them the Stream Processing Workspaces section of the [AWS](https://www.mongodb.com/docs/atlas/reference/amazon-aws/?utm_source=agent-skills#stream-processing-workspaces), [Azure](https://www.mongodb.com/docs/atlas/reference/microsoft-azure/?utm_source=agent-skills#stream-processing-workspaces), or [Google Cloud](https://www.mongodb.com/docs/atlas/reference/google-gcp/?utm_source=agent-skills#stream-processing-workspaces) reference page to check: if the region is there, it is newer than this list, and they can create the workspace in the Atlas UI.

## MCP Tool Behaviors for Connections

**Elicitation:** see **Elicitation** under MCP Tool Behaviors in SKILL.md.

### What the create call carries

Every create sends `projectId`, `workspaceName`, `connectionName`, `connectionType`, and any non-secret value the user already gave. The tool's form collects the rest, except:

| Type | Also send in `connectionConfig` | Why |
|------|------|-----|
| Cluster | `dbRoleToExecute`, when the user named a role or the tool won't ask for one | SKILL.md, Cluster role |
| DataCatalog | `catalogProvider` | The call fails without it, and it can't change later |
| Https | Non-secret `headers` (such as `Content-Type`) | If the form asks for an auth header, the user enters it there. Otherwise the user adds it in the Atlas UI ([Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md?utm_source=agent-skills), HTTPS) |
| GCPPubSub | `publicPrivateNetworking`, only if the user wants private networking | It can't be added later: name the field when you ask. Tell the user Pub/Sub is sink-only, so the processor needs another source |
| Any type on private networking | `networking.access` (Kafka, S3, Kinesis) or `publicPrivateNetworking.access` (Lambda, Pub/Sub, Azure Blob) | The form doesn't offer it, and it can't be added later |

**Kafka** needs none of these: the form asks for the mechanism, then for the credentials that mechanism uses. If `inspect-connection` shows no username on a SASL connection, the server never asked for credentials; the user adds them in the Atlas UI.

**Immutability errors:** `STREAM_NETWORKING_CANNOT_BE_MODIFIED`, `STREAM_CONNECTION_TYPE_CANNOT_BE_MODIFIED`. What to do: SKILL.md, `update-connection` row.

**Kafka mechanisms and protocols:** use only values the tool's `authentication.mechanism` and `security.protocol` enums list (`PLAIN`, `SCRAM-256`, `SCRAM-512`, `OAUTHBEARER`, `AWS_MSK_IAM`; `SASL_SSL`, `SASL_PLAINTEXT`, `SSL`). One the tool doesn't list, such as mTLS, needs the Admin API or Atlas UI. For Amazon MSK IAM auth, use `mechanism: "AWS_MSK_IAM"` with `authentication: { aws: { roleArn: "<arn>" } }` — no username/password.

**Private networking by type:** Kafka supports PrivateLink and VPC Peering; Lambda, GCP Pub/Sub, and Azure Blob Storage use `publicPrivateNetworking`. GCP Pub/Sub is sink-only — `$emit` supplies `topic`, `projectId`, and `region` on the stage.

## connectionConfig by type

The [Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md?utm_source=agent-skills) docs page covers most types' settings; the Kafka and Cluster MCP call shapes (which that page defers to the Admin API) are here:

**Kafka (MCP shape):**
```json
{"connectionType": "Kafka", "connectionConfig": {"bootstrapServers": "broker1:9092,broker2:9092", "authentication": {"mechanism": "SCRAM-256"}, "security": {"protocol": "SASL_SSL"}}}
```
The call leaves out `username` and `password` (SKILL.md, Elicitation).

**Cluster (MCP shape):**
```json
{"connectionType": "Cluster", "connectionConfig": {"clusterName": "my-atlas-cluster", "dbRoleToExecute": {"role": "streams-shop-analytics", "type": "CUSTOM"}}}
```

Tool-specific notes:

- **Kafka:** for Confluent Cloud, use `mechanism: "PLAIN"`; the user enters the API key as `username` and the API secret as `password` (SKILL.md, Elicitation).
- **Cluster (Atlas):** `clusterName` is required and must be a cluster in the same project (verify with `atlas-list-clusters`). `dbRoleToExecute`: follow "Cluster role" in SKILL.md. Optional `clusterGroupId` for cross-project (requires org-level enablement).
### SchemaRegistry
Use a Schema Registry when Kafka messages are Avro: the registry holds the schemas a Kafka `$source` decodes with and a Kafka `$emit` encodes with. `connectionType` MUST be `"SchemaRegistry"` (not `"Kafka"` or `"Https"`). Its settings (provider, registry URLs, authentication type) are on [Add a Connection](https://www.mongodb.com/docs/atlas/atlas-stream-processing/add-sp-connection.md?utm_source=agent-skills). Its secrets follow SKILL.md's Elicitation rule. A SchemaRegistry connection is never referenced from a stage's `connectionName` — it attaches only through the stage-level `schemaRegistry` key on a Kafka `$source` or `$emit` stage (`$emit: {connectionName, topic, schemaRegistry: {connectionName, valueSchema: {...}}}`); there is no mid-pipeline schema-registry stage.
### DataCatalog
Iceberg catalog connection for `$iceberg` sinks. `catalogProvider` (`DATABRICKS_UNITY` or `SNOWFLAKE_HORIZON`; the tool's schema lists the current values) is required and cannot be changed after creation; `catalogUrl` is the HTTPS base URL only, with no REST path (Databricks `*.cloud.databricks.com` or `*.azuredatabricks.net`, Snowflake `*.snowflakecomputing.com`). Unity authenticates with a Databricks service principal under `databricks.authentication` (`clientId`, plus a `clientSecret` that follows the Elicitation rule), and a Unity catalog doesn't support `cdc`, so its `$iceberg` stage sets `mode: "insert"`; Horizon uses key-pair auth with an unencrypted PKCS#8 PEM. Changing `catalogUrl` through `update-connection` requires re-sending the secret. It holds catalog credentials only: an `$iceberg` sink still needs a separate S3 or Azure Blob storage connection. How `$iceberg` references both: the [`$iceberg`](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-iceberg.md?utm_source=agent-skills) page.
- **Sample:** no connectionConfig required.

### PrivateLink Reference (All Vendors)

Via the MCP tool, PrivateLink vendors are: AWS `CONFLUENT`/`MSK`/`S3`/`KINESIS`/`LAMBDA`, Azure `EVENTHUB`/`CONFLUENT`/`AZURE_BLOB_STORAGE`, GCP `CONFLUENT`/`PUBSUB`, and `GENERIC` (the tool's `vendor` field lists the current set). Omitting `vendor` defaults to `GENERIC`; the value is normalized to uppercase, and `PUBSUB` also requires `region`. Create a project-level PrivateLink first, then reference it in the connection's `networking.access` config.

**Step 1: Create project-level PrivateLink** via `atlas-streams-build` resource='privatelink'. The field is `provider`; there is no `privateLinkProvider`. The vendor settings go inside the `privateLinkConfig` wrapper (a flat payload fails validation) — complete call shape:

```json
{
  "resource": "privatelink",
  "privateLinkConfig": {
    "provider": "AWS",
    "vendor": "CONFLUENT",
    "region": "<aws-region>",
    "serviceEndpointId": "com.amazonaws.vpce.<region>.vpce-svc-<id>",
    "dnsDomain": "<confluent-dns-domain>",
    "dnsSubDomain": []
  }
}
```

Confluent supplies the `serviceEndpointId` per cluster (its VPC endpoint service name); get it from the user or their Confluent console. The `.s3`, `.kinesis-streams`, and `.lambda` names in the table below are AWS-owned and don't apply to it.

| Provider | Vendor | Required privateLinkConfig fields |
|----------|--------|----------------------------------|
| AWS | CONFLUENT | provider, vendor, region, serviceEndpointId, dnsDomain (supply when required, or set after creation while unset/`IDLE`), dnsSubDomain (array; empty only for serverless clusters, 1 or 3 for dedicated) |
| AWS | MSK | provider, vendor, arn; authenticationScheme optional (`TLS`/`SASL_SCRAM`/`IAM`) |
| AWS | S3 | provider, vendor, region, serviceEndpointId (`com.amazonaws.<region>.s3`) |
| AWS | KINESIS | provider, vendor, region, serviceEndpointId (`com.amazonaws.<region>.kinesis-streams`) |
| AWS | LAMBDA | provider, vendor, region, serviceEndpointId (`com.amazonaws.<region>.lambda`) |
| AZURE | EVENTHUB | provider, vendor, region, dnsDomain, serviceEndpointId (full Azure Resource ID) |
| AZURE | AZURE_BLOB_STORAGE | provider, vendor, region, dnsDomain, serviceEndpointId |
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

Networking is set when the connection is created and can't be updated later (SKILL.md, `update-connection` row). A connection created on a PrivateLink starts PENDING. Wait until `inspect-connection` reports READY before a processor references it.

To list PrivateLinks: `get-networking` (SKILL.md, discover table).
