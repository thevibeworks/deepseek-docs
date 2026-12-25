---
title: "Subagents return the final assistant output"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.3.0-rc.4/subagent-results/guide.md
fetched: 2026-12-25
---
# Subagents return the final assistant output

English | [中文](guide.zh.md)

## Change

`@deepseek-ai/dsh-subagent` drops `SubagentStartRequest.outputSchema`, `SubagentCapabilities.outputSchema`, `SubagentResult.structured`, and the `STRUCTURED_OUTPUT_TOOL` export. A child no longer receives a `structured_output` tool. Parent notifications carry the completion status, closing text when applicable, and any diagnostic.

## Migration

1. Remove `outputSchema` from `ctx.subagents.startActivation()` calls and provider capabilities. Remove instructions asking the child to submit its answer through `structured_output`.
2. Check `result.stopReason` before reading `result.output`. If the caller needs a file or plugin, validate that artifact before using it. Remove handlers for `INPUT_CLOSED` and `STRUCTURED_OUTPUT_PENDING_INPUT`.
3. Remove references to the `STRUCTURED_OUTPUT` system prompt section order. Run a delegation and verify that a normal text reply completes without a tool call.
