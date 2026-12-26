---
title: "Create Agents through `ctx.agents`"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.4.0-alpha.2/agent-loop-create/guide.md
fetched: 2026-12-26
---
# Create Agents through `ctx.agents`

English | [中文](guide.zh.md)

## Change

`@deepseek-ai/dsh-agent-loop` no longer exposes `ctx.agentLoop.create()`, which returned an `Agent` directly. The registry returns an `AgentHandle` owned by the calling context.

## Migration

1. Add `agents` to your plugin’s `inject` list. Keep `dsh-agent-loop` mounted to register the default factory.
2. Replace `const agent = await ctx.agentLoop.create(id, options, meta)` with `const handle = await ctx.agents.create({ sessionId: id, agentOptions: options, meta })` on the same context. Omit any optional arguments you did not supply. Access the Agent through `handle.agent`.
3. Type-check the plugin or test. Create an Agent and verify that `ctx.agents.get(id)` returns `handle.agent`. After `await handle.dispose()`, the lookup should return `undefined`.
