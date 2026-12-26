---
title: "Replace `agentCarrier(agent)` with `scopeTarget(agent, agent)`"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.4.0-alpha.1/agent-carrier/guide.md
fetched: 2026-12-25
---
# Replace `agentCarrier(agent)` with `scopeTarget(agent, agent)`

English | [中文](guide.zh.md)

## Change

`@deepseek-ai/dsh-agent` no longer exports `agentCarrier`. Plugins using `agentEvents(ctx, agent)` already get the same event target.

## Migration

1. If you pass `agentCarrier(agent)` as the third argument to `agentEvents`, omit that argument.
2. For direct Cordis dispatch, import `scopeTarget` from `@deepseek-ai/dsh-scope` and replace `agentCarrier(agent)` with `scopeTarget(agent, agent)`. Declare the scope package as a dependency if needed.
3. Remove the `agentCarrier` import. Type-check your plugin and verify that a listener scoped to one Agent receives only that Agent’s events.
