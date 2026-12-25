# MCP Server Troubleshooting

This skill requires the MongoDB MCP Server with Atlas Stream Processing tools enabled. If these tools are unavailable, follow the diagnostic steps below.

## Step 1: Verify MCP Server Connection

Check if the MongoDB MCP Server is connected to your environment.

**If not connected**, use the `mongodb-mcp-setup` skill when it's available. Otherwise:
- **Local server:** install the MongoDB MCP Server and set its Atlas API credentials (SKILL.md, Prerequisites)
- **Hosted Atlas server:** connect it and complete the Atlas sign-in, or configure it with a service account. For the sign-in, an Organization Owner has to enable AI client access for the organization first ([Get Started](https://www.mongodb.com/docs/mcp-server/get-started/?utm_source=agent-skills))

## Step 2: Verify Tool Availability

Check that all four streams tools are available:
- `atlas-streams-discover`
- `atlas-streams-build`
- `atlas-streams-manage`
- `atlas-streams-teardown`

If only `atlas-streams-discover` is there, the server is read-only (SKILL.md, Read-only mode).

## Fallback Options (Limited Functionality)

If you cannot configure the MCP server immediately, you have these alternatives:

### Option 1: Atlas CLI
[`atlas api streams`](https://www.mongodb.com/docs/atlas/cli/current/command/atlas-api-streams.md?utm_source=agent-skills) covers the same Admin API as the MCP tools: list, create, update, start, stop, and delete workspaces, connections, and processors. It signs in with its own Atlas CLI login. Its subcommands and flags are on that page.

**Differences from the MCP tools:**
- No elicitation: secrets for a connection go in the Atlas UI, never in chat
- No build-time checks: validate the pipeline against SKILL.md (Pipeline Rules & Warnings) yourself
- No `diagnose-processor` report: read the processor's stats and [operational logs](https://www.mongodb.com/docs/atlas/atlas-stream-processing/monitoring/?utm_source=agent-skills#stream-processing-logs)

### Option 2: mongosh with sp.process() (Prototyping Only)
Use `sp.process()` in mongosh for ephemeral pipeline testing:
```javascript
sp.process([
  { $source: { connectionName: "<your Sample connection>" } },
  { $match: { temperature: { $gt: 50 } } }
])
```

**Limitations:**
- Ephemeral only — the processor is not persisted; connect mongosh to the workspace and results print in-session
- No deployed processor to bill
- Cannot exercise the MCP validation/diagnostics workflow
- Limited to simple pipeline validation

## Recommended Action

Close the answer with this recommendation: **configure the MongoDB MCP Server with the streams tools enabled**, using API credentials (local) or an Atlas sign-in or service account (hosted), for full capabilities: elicitation, build-time checks, and `diagnose-processor`. Until then, give both: the exact `atlas-streams-*` call to run once it's connected (SKILL.md, Without the MCP server), and the Atlas CLI equivalent to run now; use `sp.process()` for prototyping.
