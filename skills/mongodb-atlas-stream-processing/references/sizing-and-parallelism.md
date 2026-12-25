# Sizing & Parallelism Reference

**The docs own the numbers.** Tier specs (vCPU, RAM, bandwidth, maximum parallelism, Kafka partition limit) are in the [Tier Selection Guide](https://www.mongodb.com/docs/atlas/atlas-stream-processing/tier-guide.md?utm_source=agent-skills), and the state-memory ceiling and what happens past it are in [Limitations](https://www.mongodb.com/docs/atlas/atlas-stream-processing/limitations.md?utm_source=agent-skills). Fetch the page before quoting a number. This file covers how to choose.

> Verify a stage's `parallelism` field against its own docs page before any tier math. If the user asserts `parallelism` on a stage whose page has no such field, correct them — never compute tier math on a field the stage does not have.

## Parallelism

The [Parallelism section of the Tier Selection Guide](https://www.mongodb.com/docs/atlas/atlas-stream-processing/tier-guide.md?utm_source=agent-skills#parallelism) lists the stages that accept `parallelism`, gives the cumulative-parallelism formula with a worked example, and maps each tier to its maximum. Each stage's own page says which variants take the field; for `$emit`, only some sinks do.

How to use it:
- Every stage runs at `parallelism: 1` by default, at no extra cost. Raise it only on the I/O-bound stage that is the bottleneck.
- Only values above 1 count. Compute the processor's cumulative parallelism with the docs formula, then take the smallest tier whose maximum covers it: that is the **minimum** tier. On a running processor, `stats.addedParallelism` reports the same number.
- A user asking for `parallelism` on a stage that has none (`$https`, an async `$externalFunction`; a `$source` takes only `initialSync.parallelism`, which sizes the initial sync, not the pipeline) needs a bigger tier instead.
- `$externalFunction` takes a `parallelism` above 1 only with `execution: "sync"`.
- Parallelism alone does not size a pipeline. Check throughput and memory against the tier table before recommending SP2 or SP5 for anything other than testing.

### API Error for Parallelism Exceeded

If you specify a tier too small for the pipeline's parallelism, the API returns:
```
"Operator parallelism requested exceeds limit for this tier.
(Requested: X, Limit: Y). Minimum tier for this workload: SPxx or larger."
```

Solution: restart on a higher tier (Phase 3 below).

## Complexity-Based Tier Selection

When parallelism is all default (1), choose tier based on pipeline complexity:

| Pipeline feature | Complexity weight | Suggested tier (advisory) |
|-----------------|-------------------|--------------|
| Simple `$match` + `$project` only | Low | SP2-SP5 |
| `$addFields` with expressions | Low-Medium | SP5-SP10 |
| `$lookup` or `$https` enrichment | Medium | SP10 |
| `$group` aggregation | Medium | SP10 |
| `$tumblingWindow` or `$hoppingWindow` | Medium-High | SP10-SP30 |
| `$sessionWindow` | High | SP30 recommended |
| `$function` (JavaScript UDFs) | High | SP30 recommended |
| Large window state (many unique keys) | Very High | SP30-SP50 |
| Multiple windows or chained enrichment | Very High | SP50 |

**Enforced floor:** below the engine-reported minimum tier, start and modify are rejected with "current tier is below the minimum tier required by this pipeline" (SKILL.md, Tiers & Billing).

**Tier selection:** the parallelism calculation sets the **minimum** tier. Take the higher of that and the SP30 recommendation for `$sessionWindow` and `$function` (SKILL.md, Tiers & Billing; not enforced), then use the complexity table only to decide whether to add headroom (usually one tier up); do not go below the parallelism-derived tier.

## Billing

The billing model, hourly prices by tier and region, and the costs billed on top of the tier (data transfer, VPC peering, PrivateLink) are on [Stream Processing Costs](https://www.mongodb.com/docs/atlas/billing/stream-processing-costs.md?utm_source=agent-skills). Quote prices from that page, never from memory.

Stopping, not deleting, is how to pause cost. When a design adds private networking or cross-region or internet egress, say that it adds cost beyond the tier.

## Sizing Workflow with MCP Tools

### Phase 1: Pre-deployment estimate

1. Calculate parallelism needs using the formula
2. Pick the tier with the Tier selection rule above
3. Start with that tier. For testing, go one tier lower only when the cumulative parallelism is 0 or 1.

### Phase 2: Validation

1. Deploy with `autoStart: false` and start after the user confirms (SKILL.md, Safety Rules)
2. Let it run through a representative period: at least one peak in the source's traffic and, for a windowed pipeline, several full windows
3. Check stats: `atlas-streams-discover` → `inspect-processor` (its raw stats include `stats.stateSize`, the bytes of window state)
4. Window state can't exceed 80% of the tier's RAM: once `stats.stateSize` passes 70% at peak, restart the processor on a higher tier. A stateless pipeline holds little or no window state, so a low `stateSize` is not evidence of over-provisioning

### Right-sizing check

Use this when asked whether a processor is right-sized, and before suggesting any tier change for a running one.

1. Gather the evidence: the tier and `stats.stateSize` from `inspect-processor`, that tier's RAM from the Tier Selection Guide, and whether the processor has run through a representative period (Phase 2). A few test documents or one off-peak reading is not one.
2. **Right-sized** means: at peak it keeps up with the source (its input grows as fast as events arrive, and any backlog, such as Kafka consumer lag, isn't growing), `stats.stateSize` stays under 70% of RAM, and the next tier down would break one of those or fall below the pipeline's minimum tier.
3. Without peak evidence, the answer is "can't tell yet". Say what to measure (input against the source's rate at peak, and `stats.stateSize` at peak) and over what period. Don't recommend a smaller tier, not even a tentative one.
4. With peak evidence, recommend the next tier down only if it passes step 2, and never below the minimum tier. Recommend a higher tier if `stats.stateSize` passes 70% or the processor falls behind at peak.

### Phase 3: Optimization

If traffic varies or the user doesn't want to tune by hand, offer [vertical autoscaling](https://www.mongodb.com/docs/atlas/atlas-stream-processing/autoscaling.md?utm_source=agent-skills): set `autoscaling` with a `minTier` at or above the pipeline's minimum tier and a `maxTier` (without one, Atlas uses the workspace's `maxTierSize`, and the processor won't start if that's unset).

To [scale manually](https://www.mongodb.com/docs/atlas/atlas-stream-processing/tier-guide.md?utm_source=agent-skills#scaling):

1. Stop processor: `atlas-streams-manage` → `stop-processor`
2. Restart with adjusted tier: `atlas-streams-manage` → `start-processor` with `tier` override
3. Monitor for another representative period
4. Stop when the processor passes the Right-sizing check above

### Cost Optimization: Time-of-Day Strategy

For workloads with predictable traffic patterns, adjust tiers by time of day:

| Period | Tier | Rationale |
|--------|------|-----------|
| Peak hours (business hours) | SP30-SP50 | Handle full volume |
| Off-peak hours | SP10-SP30 | Reduced volume |
| Maintenance windows | SP2-SP10 | Minimal processing |

To change tiers: `stop-processor` → `start-processor` with new `tier` value. Note: `resumeFromCheckpoint: true` (default) preserves state across tier changes.
