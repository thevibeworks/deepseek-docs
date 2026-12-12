---
title: "SSH execution hosts provision Node by default"
source: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-node-runtime/guide.md
fetched: 2026-12-12
---
# SSH execution hosts provision Node by default

English | [中文](guide.zh.md)

## Change

An `@deepseek-ai/dsh-exec-host-ssh` configuration without `node` used to resolve `node` from the remote `PATH`. It now provisions a managed runtime. Existing explicit `node` values still select the installed destination executable.

## Migration

1. To keep using the destination's `PATH`, set `node: node` in the provider's YAML configuration. For discovered hosts, set `ssh.node: node` in the `@deepseek-ai/dsh-exec-host-ssh-config` configuration instead.
2. Run a function on that SSH host and confirm it connects without provisioning a runtime. To use managed Node instead, leave `node` unset and follow the [runtime configuration reference](../../../../packages/experimental/exec-host-ssh/README.md#node-runtime).
