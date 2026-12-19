---
title: "Chat mode tools and working directory context"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.3.0-rc.2/chat-tools/guide.md
fetched: 2026-12-19
---
# Chat mode tools and working directory context

English | [中文](guide.zh.md)

## Change

On Web, Desktop and the `sdk-preset` profile, the built-in `chat` preset now offers only `web_search` and `web_fetch` when available. Previously, enabling plugins such as Computer use or Change requests & worktrees could also expose their tools in Chat. Calls to excluded names now return `UNKNOWN_TOOL`.

Chat omits the routine `Current working directory` line. Earlier messages remain in Session history. A resumed Session may receive a notice that its earlier runtime context no longer applies. Directory changes and automatic recovery can still send separate notices.

## Migration

1. For tasks that need other tools, start a new Session in Standard mode. In `sdk-preset`, select `standard` as the [default preset](../../../../packages/bundle/sdk-preset/README.md#use-this-package).
2. If your profile patch replaces `preset-chat.config.plugins`, it retains your own list. To match the built-in behavior, include the `tool-registry-native` and `optional-working-directory-context` rows from the [Chat preset](../../../../packages/bundle/web-app/presets/chat.patch.yml) in that list, replacing any existing root registry row. Keep `includeRuntimeContext: false` on the persona.
3. Check the first request of a new Chat Session. It lists only available Web tools and omits the working directory line.
