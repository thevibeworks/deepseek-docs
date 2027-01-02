---
title: "Schedule cleanup failures"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.4.1-alpha.1/schedule-cleanup/guide.md
fetched: 2027-01-02
---
# Schedule cleanup failures

English | [中文](guide.zh.md)

## Change

`@deepseek-ai/dsh-schedule` no longer combines storage and Session controller cleanup failures into a `SOURCE_DISPOSAL_FAILED` error. Cordis reports each failing cleanup independently. The `SourceErrorCode` union no longer includes this case.

## Migration

1. Remove `SOURCE_DISPOSAL_FAILED` branches from `SourceErrorCode` switches. Inspect the Host logs for each cleanup failure rather than reading an aggregate cause.
2. Type-check your plugin and verify that it still handles delivery errors after a Schedule restart.
