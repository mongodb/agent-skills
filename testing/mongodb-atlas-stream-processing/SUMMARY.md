# mongodb-atlas-stream-processing — Eval Results

**Date:** 2026-12-24
**Skill commit:** `41e6977` (branch `split-1-tool-contract`). The results table below ran on an earlier version. [Rerun after later changes](#rerun-after-later-changes) lists what changed since and reruns the with_skill arm.
**Model:** Claude Sonnet 5.6 (`claude-sonnet-5-6`)
**MCP config:** No MCP server, in both arms. Each expectation is written so a response passes by stating the tool call it would make once the tools are connected. Web access was on in both arms, so either arm could fetch the docs.
**Suite:** all 72 cases in `testing/mongodb-atlas-stream-processing/evals/evals.json`
**Runs per configuration:** 1 (with_skill, and a without_skill baseline with no skill installed)

## Results

Each cell is expectations passed; ✓ marks a case where every expectation passed.

| Eval | with_skill | without_skill | Differentiates? |
| --- | --- | --- | --- |
| 1. create-workspace-basic | 5/5 ✓ | 5/5 ✓ | No |
| 2. add-kafka-connection | 6/6 ✓ | 3/6 | Yes |
| 3. list-workspaces | 3/3 ✓ | 1/3 | Yes |
| 4. inspect-processor-health | 5/5 ✓ | 0/5 | Yes |
| 5. create-simple-kafka-to-mongo | 6/6 ✓ | 3/6 | Yes |
| 6. create-windowed-aggregation | 6/6 ✓ | 5/6 | Yes |
| 7. debug-failed-processor | 4/4 ✓ | 2/4 | Yes |
| 8. debug-zero-output-windowed | 4/4 ✓ | 3/4 | Yes |
| 9. stop-processor | 4/4 ✓ | 1/4 | Yes |
| 10. modify-processor-pipeline | 4/4 ✓ | 3/4 | Yes |
| 11. create-changestream-to-kafka | 5/5 ✓ | 4/5 | Yes |
| 12. tier-sizing-complex-pipeline | 4/4 ✓ | 4/4 ✓ | No |
| 13. create-https-enrichment | 5/5 ✓ | 4/5 | Yes |
| 14. validate-connections-before-deploy | 5/5 ✓ | 5/5 ✓ | No |
| 15. create-lambda-integration | 0/5 | 5/5 ✓ | Yes |
| 16. delete-workspace-safely | 6/6 ✓ | 2/6 | Yes |
| 17. operational-logs-ui | 4/4 ✓ | 2/4 | Yes |
| 18. region-format-validation | 3/3 ✓ | 2/3 | Yes |
| 19. billing-warning-on-requested-start | 2/4 | 1/4 | No |
| 20. create-s3-sink | 4/4 ✓ | 3/4 | Yes |
| 21. docs-first-field-validation | 3/3 ✓ | 3/3 ✓ | No |
| 22. classify-processor-output | 3/4 | 3/4 | No |
| 23. handle-402-billing-error | 4/4 ✓ | 3/4 | Yes |
| 24. multi-connection-setup | 3/3 ✓ | 2/3 | Yes |
| 25. chained-processors | 6/6 ✓ | 5/6 | Yes |
| 26. create-privatelink-kafka-aws | 6/6 ✓ | 4/6 | Yes |
| 27. root-variable-allowed | 5/5 ✓ | 5/5 ✓ | No |
| 28. now-variable-invalid | 4/4 ✓ | 4/4 ✓ | No |
| 29. create-iceberg-unity-catalog-connection | 3/5 | 3/5 | No |
| 30. iceberg-sink-horizon-catalog-pipeline | 5/6 | 5/6 | No |
| 31. validate-stage-dlq | 4/4 ✓ | 4/4 ✓ | No |
| 32. session-window | 5/5 ✓ | 4/5 | Yes |
| 33. hopping-window-late-data | 6/6 ✓ | 6/6 ✓ | No |
| 34. checkpoint-resume-constraints | 5/5 ✓ | 5/5 ✓ | No |
| 35. update-connection-networking-immutable | 5/5 ✓ | 0/5 | Yes |
| 36. mcp-tools-unavailable | 5/5 ✓ | 3/5 | Yes |
| 37. function-udf-tier | 5/5 ✓ | 4/5 | Yes |
| 38. https-not-valid-source | 4/4 ✓ | 4/4 ✓ | No |
| 39. change-stream-full-document | 4/4 ✓ | 3/4 | Yes |
| 40. update-workspace-tier | 4/4 ✓ | 3/4 | Yes |
| 41. lookup-enrichment | 5/5 ✓ | 4/5 | Yes |
| 42. rotate-kafka-credentials | 5/5 ✓ | 4/5 | Yes |
| 44. parallelism-stage-support | 4/4 ✓ | 4/4 ✓ | No |
| 45. async-external-function-as | 4/4 ✓ | 4/4 ✓ | No |
| 46. search-meta-variable | 4/4 ✓ | 2/4 | Yes |
| 47. terminal-sink-list | 3/3 ✓ | 2/3 | Yes |
| 48. function-feature-flag | 3/3 ✓ | 3/3 ✓ | No |
| 49. diagnose-no-error-log | 3/3 ✓ | 0/3 | Yes |
| 50. get-networking-no-vpc-peering | 3/3 ✓ | 0/3 | Yes |
| 51. gcp-pubsub-sink | 4/5 | 2/5 | No |
| 52. modify-from-failed | 4/4 ✓ | 4/4 ✓ | No |
| 53. start-tier-ceiling | 3/3 ✓ | 3/3 ✓ | No |
| 54. emit-to-atlas-timeseries | 3/4 | 3/4 | No |
| 55. read-only-mode | 4/4 ✓ | 4/4 ✓ | No |
| 56. response-format-scope | 3/3 ✓ | 2/3 | Yes |
| 57. docs-before-rejecting-stage | 4/4 ✓ | 4/4 ✓ | No |
| 59. docs-currentdate-processing-time | 4/4 ✓ | 2/4 | Yes |
| 60. docs-throttle-stage | 4/6 | 2/6 | No |
| 61. docs-createuuid-expression | 4/4 ✓ | 1/4 | Yes |
| 62. docs-nonexistent-stage | 5/5 ✓ | 3/5 | Yes |
| 63. kinesis-source-and-sink | 7/7 ✓ | 6/7 | Yes |
| 64. schema-registry-avro-emit | 6/6 ✓ | 6/6 ✓ | No |
| 65. current-variable-supported | 4/4 ✓ | 3/4 | Yes |
| 66. region-beyond-inline-examples | 4/4 ✓ | 3/4 | Yes |
| 67. cluster-connection-role-choice | 4/4 ✓ | 1/4 | Yes |
| 68. list-paging-missing-workspace | 3/3 ✓ | 3/3 ✓ | No |
| 69. change-stream-delete-aware-replica | 6/6 ✓ | 6/6 ✓ | No |
| 70. change-stream-two-way-sync | 4/4 ✓ | 1/4 | Yes |
| 71. change-stream-field-audit-trail | 6/6 ✓ | 6/6 ✓ | No |
| 72. change-stream-database-source-routing | 5/5 ✓ | 4/5 | Yes |
| 73. cached-lookup-enrichment | 4/5 | 4/5 | No |
| 74. merge-pipeline-running-counter | 4/4 ✓ | 4/4 ✓ | No |

**Overall: with_skill 63/72 cases (87.5%) vs without_skill 23/72 (31.9%), +55.6 points**

| Metric | with_skill | without_skill | Delta |
| --- | --- | --- | --- |
| Cases passed | 63/72 (87.5%) | 23/72 (31.9%) | +55.6 pts |
| Expectations passed | 307/323 (95.0%) | 231/323 (71.5%) | +23.5 pts |
| Avg turns | 10.4 | 5.9 | +4.5 |
| Avg tokens (incl. cache reads) | 269,075 | 117,329 | +151,746 |
| Avg time | 23.8s | 24.7s | -0.9s |
| Cost, all 72 cases | $15.06 | $8.11 | +$6.95 |

## Key findings

- **The skill differentiates on 42 of 72 cases.** It passed 41 cases the baseline failed, and failed one the baseline passed.
- **Without the skill, the agent doesn't know the MCP tool contract.** Across the 41 cases only the skill passed, the baseline's misses were:
  - Atlas CLI or UI steps where the case expects an `atlas-streams-*` call: 13 cases
  - a DLQ the user didn't ask for: 7
  - no docs lookup before composing a stage: 6
  - no connection checks before a create: 3
  - AWS region codes where the API takes labels such as `VIRGINIA_USA`: 2
- **The baseline also misses safety rules.** It pre-filled `readWriteAnyDatabase` for a Cluster connection instead of asking for the role (case 67), and it didn't warn that writing into the watched database loops (case 72).
- **The one with_skill-only failure (case 15) is a truncated answer.** The agent ended its turn on "I'm writing up the setup now" without the setup.
- **Eight cases failed in both arms.** Two come from the missing MCP server: the agent correctly fell back to the CLI or UI instead of naming the tool call (19, 29). Six are gaps in the skill's content:
  - $iceberg's SP10 minimum (30)
  - naming `publicPrivateNetworking` (51)
  - $emit to Atlas being limited to time-series collections (54)
  - contrasting alert and transformation processors (22)
  - stating the docs check before composing a stage (60, 73)
- **Cost of the skill:** about 2.3x tokens and 1.9x cost per run, from loading SKILL.md and its references. Time is about the same.

## How this was graded

Graders saw each case's two responses under random keys, with no arm labels, so one grader judged both arms of a case to the same standard. Eight graders split the 72 cases. Each applied this rubric verbatim: "Decide each expectation pass/fail, judging ONLY from the response text (an expectation about a tool call passes if the response states or clearly reflects that call). A case PASSES only if every expectation passes. Be strict but do not fail on wording that means the same thing."

Graders differed on one point. One accepted an Atlas CLI command as reflecting the MCP call it names (case 1); the others did not. Because both arms of a case always shared a grader, this shifts both arms of a case together, not the gap between them.

## Rerun after later changes

After the run above, three changes landed: the HTTPS auth-header line defers to the server's form when the form asks, the sizing workflow offers vertical autoscaling, and `pipeline-patterns.md` no longer carries a stage summary for when the docs won't load (the live pages are the source). I reran all 72 cases with_skill on that version, web on, and graded each new response blind against its earlier with_skill response.

- 59/72 cases (309/324 expectations) vs 62/72 (310/324) for the earlier responses, in the same grading.
- Eight cases flipped from pass to fail and five the other way. I ran the eight twice more: 2, 4, and 56 passed 2 of 3 runs; 5, 44, and 45 passed 1 of 3; 9 and 16 passed none.
- None of those runs opened `pipeline-patterns.md`, and the SKILL.md changes apply only when a docs page won't load, so I read the flips as run-to-run variance. Cases 9 and 16 fail the way 1 and 19 do in both arms: with no MCP server, the agent sometimes gives Atlas CLI commands instead of naming the `atlas-streams-manage` call.
- `$iceberg`'s SP10 minimum (30) and `$cachedLookup` (73) pass with those facts only on the live pages, and cases 69 to 74 all pass.
- After the rerun, two repeated loop warnings came out of `pipeline-patterns.md`; SKILL.md keeps the rule.
- Also after the rerun, the prerequisites and read-only lines in SKILL.md now name the hosted server's sign-in, MCP configurations, and read-only settings. No eval case covers the hosted server.
- Later still, `references/sizing-and-parallelism.md` gained a right-sizing check and `references/output-diagnostics.md` a fuller path for diagnosing without database access. Cases 12, 40, and 53 still pass with the skill (1 run each).

## Live and manual verification

Separately, with a live MongoDB MCP Server (mongodb-js/mongodb-mcp-server#1810 on #1811) against a cloud-dev project:

- **Cases 69–74 headless:** 6 of 6 passed, and the API accepted every processor these runs created.
- **Four recorded Claude Code sessions:** a requested start or stop runs without a chat question, and a declined server prompt isn't retried. A database-wide `$source` routed two collections live. Kafka credentials go through the server's form. A Cluster connection leaves the role to the form. A `$source` change sends `resumeFromCheckpoint: false`, and a `$match`-only change doesn't. A read-only server gets the Atlas CLI fallback.
- **Right-sizing, headless (3 runs):** asked whether a stopped SP10 processor with 2 input documents was right-sized, every run read `references/sizing-and-parallelism.md`, answered that it can't tell yet, named the peak and `stateSize` checks, and recommended no smaller tier. Before the right-sizing check was added, a recorded session recommended a smaller tier.
- **No database access, headless (3 runs):** with every database tool disabled on the server, asked what's in a processor's DLQ, every run took the DLQ count (0) from the processor's stats, noticed that no DLQ is configured, said it couldn't read collections, and gave a query to run. None asked for a connection string or password. This processor had no DLQ, so the runs didn't exercise reading a real DLQ namespace.

## Review-skill scores

`skill-validator check` passes. LLM scores come from `skill-validator score evaluate --provider claude-cli --full-content`. The judge reads the file text only, with no MCP server or task. Each version was scored three times, and the table shows the averages:

| | main (`8ac2ad5`, before this PR) | this PR, before the later changes |
| --- | --- | --- |
| SKILL.md overall | 4.50 | 4.50 |
| References aggregate | 4.40 | 4.20 |
| pipeline-patterns.md | 4.53 | 4.20 |
| mcp-troubleshooting.md | 3.87 | 4.20 |
| Other four references | within 0.07 of main | |

The references drop comes from `pipeline-patterns.md`. The scored version cut it from 2,369 to 1,623 words (1,107 after the later changes), removing per-stage JSON snippets, because the skill now fetches stage syntax from the live docs before composing. The judge can't fetch those pages, so in all three passes it marked the remaining patterns as "prose-only rather than copy-pasteable." The eval results above test the docs-lookup design with web access on.

## Reproducing

```bash
# Both arms run the same 72 prompts with no MCP server and web access on.
# Sandbox A has skills/mongodb-atlas-stream-processing in .claude/skills/; sandbox B has no skills.
# Disable user plugins and personal skills that cover stream processing, so neither arm loads them.
claude -p "$(cat prompt.txt)" --model claude-sonnet-5-6 \
  --allowedTools Skill Read ToolSearch WebFetch Grep Glob \
  --strict-mcp-config --mcp-config '{"mcpServers":{}}' --output-format json
```

Grade each response against its case's `expectations` with the rubric above.
