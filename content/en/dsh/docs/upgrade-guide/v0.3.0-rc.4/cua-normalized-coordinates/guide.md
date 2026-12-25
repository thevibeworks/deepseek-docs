---
title: "Rename the CUA coordinate option to `normalized`"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.3.0-rc.4/cua-normalized-coordinates/guide.md
fetched: 2026-12-25
---
# Rename the CUA coordinate option to `normalized`

English | [中文](guide.zh.md)

## Change

The `mouseMove`, `click`, `drag` and `scroll` methods and their raw `cua` requests reject `relative: true` and suggest `normalized`. The old `relative: false` still behaves like an omitted option. `normalized: true` accepts integers from 0 to 999 in thousandths of the window width and height. Omit the option for screenshot pixels.

## Migration

1. Replace `relative: true` with `normalized: true` in CUA programs, tool arguments and saved examples. Remove `relative: false`. For example, use `win.mouseMove([500, 500], { normalized: true })` for the window center.
2. After observing the window, run the updated call and check that it targets the same point. Use `moveBy` only for signed mouse motion.
