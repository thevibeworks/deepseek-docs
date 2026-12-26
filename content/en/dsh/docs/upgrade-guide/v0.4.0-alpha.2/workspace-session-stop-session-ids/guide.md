---
title: "Session stop requests carry several Sessions"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.4.0-alpha.2/workspace-session-stop-session-ids/guide.md
fetched: 2026-12-26
---
# Session stop requests carry several Sessions

English | [中文](guide.zh.md)

## Change

The `workspace/session-stop` event of `@deepseek-ai/dsh-workspace` now receives a `SessionStopRequest` `{ sessionIds }` instead of a `SessionActivityRequest` `{ sessionId }`. Archiving with `stopActivity: true` dispatches it with the one archived Session. Permanent Session deletion dispatches it once with every member of the deletion set, root first, before it takes the write locks, and waits up to `deleteReleaseTimeoutMs`.

A listener must stop the work it owns for each listed Session and release what it holds for that Session, such as Agent handles. It does not need to tell archive and deletion apart. The job registry seam now kills jobs with the reason `session stopped` instead of `session archived`.

## Migration

1. Replace `({ sessionId }) => …` with `({ sessionIds }) => …` in every `workspace/session-stop` listener and handle each listed Session.
2. Replace `SessionActivityRequest` with `SessionStopRequest` where a listener names the request type.
3. Release Agent handles and other per-Session resources your plugin holds in the listener; a listener that does not finish within `deleteReleaseTimeoutMs` makes a deletion fail.
4. Code that matches the kill reason `session archived` must match `session stopped`.
5. Type-check the plugin, then archive a Session with work running and confirm that your work stops.
