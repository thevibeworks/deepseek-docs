---
title: "MCP server instructions over the limit are cut"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.4.1-alpha.1/mcp-oversized-instructions/guide.md
fetched: 2027-01-02
---
# MCP server instructions over the limit are cut

English | [中文](guide.zh.md)

## Change

`@deepseek-ai/dsh-mcp-client` no longer fails a connection whose server instructions, counted with the `### MCP server: <name>` label, exceed `maxInstructionBytes` (default 32,768). The server connects, its tools register, and the system prompt keeps the longest prefix of whole characters that fits together with a closing `...`. A limit that fits no character of the instructions publishes none of them. Previously the connection failed with `McpLocalError` code `MCP_INSTRUCTIONS_TOO_LARGE`; that code is removed from `McpLocalErrorCode`. Code that handles the removed code, and configurations that relied on the failure to keep such a server disconnected, are affected.

## Migration

1. Delete branches and validators that match `MCP_INSTRUCTIONS_TOO_LARGE` in consumers of `McpLocalError` or `McpLocalErrorCode`.
2. To keep a server with oversized instructions disconnected, switch its entry off: set `disabled: true` on its Loader row, or `enabled: false` on its entry in the `servers` dictionary of `@deepseek-ai/dsh-mcp-manager`. `maxInstructionBytes` no longer keeps it disconnected.
3. Type-check the consumer, then connect a server whose instructions exceed the limit. Confirm that it reaches `connected` and that the log carries the warning `server instructions (<bytes> bytes) exceed maxInstructionBytes (<limit>)`.
