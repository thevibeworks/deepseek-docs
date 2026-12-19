---
title: "Computer Use"
description: "Computer Use lets the model follow your instructions to complete tasks in desktop apps."
source: https://api-docs.deepseek.com/guides/computer_use/
fetched: 2026-12-19
---

# Computer Use

Computer Use lets the model follow your instructions to complete tasks in desktop apps.

Based on what’s visible in the app window, the model decides where to click, what to type, or when to scroll. The client carries out these actions on your computer and returns the results so the model can determine the next step.

## Supported Models

**DeepSeek-V4.1-Flash-1214** and later models support Computer Use. Older models, including DeepSeek-V4.1-Flash-1017 and DeepSeek-V4-Pro, were not specifically trained for computer use tasks and are not recommended.

- **DeepSeek Platform** — Continue to use `deepseek-flash` as the model ID.
- **Third-party providers** — Check that your provider serves DeepSeek-V4.1-Flash-1214 or later.

## Computer Use in DeepSeek Harness

DeepSeek Harness (DSH) includes built-in support for Computer Use.

### Set Up Computer Use

**[Windows]**

Starting with DSH 0.3.0-rc.3, Computer Use is on by default. To turn it on or off, open **Plugins** in the sidebar and use the **Computer use** switch under **Built-in plugin settings**.

![The Computer use switch under Built-in plugin settings](https://api-docs.deepseek.com/img/computer_use/enable_en_rc3.png)

**[macOS]**

Starting with DSH 0.3.0-rc.3, Computer Use is on by default. To turn it on or off, open **Plugins** in the sidebar and use the **Computer use** switch under **Built-in plugin settings**. On macOS, you also need to grant two additional system permissions: **Accessibility** and **Screen Recording**.

![The Computer use switch under Built-in plugin settings](https://api-docs.deepseek.com/img/computer_use/enable_en_rc3.png)

Open the **Computer use** plugin page, click **Request permission** for both permissions, then allow the helper in System Settings (drag it into the list if it isn’t listed). Return to the page and check that both show **Allowed**.

![Request both permissions, enable DSH Computer Use in System Settings, and confirm access in DSH](https://api-docs.deepseek.com/img/computer_use/mac_permissions_en.png)

### Give the Agent a Task

Tell the agent what you want to do in plain language. When DSH asks for access, check the app name and click **Allow** to continue. **The agent can only control apps you approve.**

![DSH asks for permission to control Calendar. The checkbox lets you save your decision.](https://api-docs.deepseek.com/img/computer_use/app_approval_en.png)

### Usage Tips

Before granting access, check that the app supports automated control and that its terms of use allow you to automate the task.

We recommend using **PTC mode**. If a task requires precise timing or rapid input, turn off animations in settings.

To minimize interruptions, the agent simulates keystrokes and clicks in the background whenever possible. Some apps need to be in the foreground, and some require direct control of the mouse and keyboard. If an app you need genuinely requires this access, turn on **Allow requests to use the system mouse and keyboard** in the **Computer use** plugin settings so the agent can ask for your permission when needed.

### Limitations

- Computer Use supports macOS 14 or later and Windows 11 x64. WSL is not supported.
- Some system apps on macOS and Windows don’t support Computer Use.
- On Windows, a locked screen or a User Account Control (UAC) prompt can block the agent. Unlock your computer or respond to the prompt to continue.

If you build DSH from source, see the DeepSeek Harness documentation for [helper signing instructions](https://deepseek-harness.github.io/deepseek-harness/en/guide/computer-use#building-from-source-permissions-and-security) to avoid repeated permission prompts on macOS or Windows blocking the helper.

## Other Computer Use Apps

**DeepSeek-V4.1-Flash-1214** works out of the box in other apps with built-in computer use, such as Codex and Cua Driver ([trycua](https://cua.ai/cua-driver)). These apps execute desktop actions directly—no DeepSeek Harness installation required. Simply configure the app to use the new `deepseek-flash` model.

### Example: Codex

1. Follow the [Codex configuration guide](../quick_start/agent_integrations/codex.md) to connect Codex to DeepSeek. If you configured Codex with an older version of the setup script, run the latest script again and select option 1 to refresh `models.json`; this enables Computer Use. Restart Codex and select `deepseek-flash`.
2. Type `@computer` in the Codex message box and press **Enter** to select **Computer**. Describe your task and send the message.

![Selecting Computer in Codex and asking it to open Calendar and show tomorrow’s schedule](https://api-docs.deepseek.com/img/computer_use/codex_en.png)

## Adding Computer Use via MCP in Other Apps

Apps such as Claude Code and Cursor don’t have built-in computer use capabilities and need an MCP server to gain them. DSH also includes a built-in Computer Use MCP server: the client communicates with it over `stdio`, and when the model calls a tool, DSH runs the action on your computer.

If you already use [DeepSeek Harness](#computer-use-in-deepseek-harness) or [other apps with built-in computer use](#other-computer-use-apps), you can skip this section.

### Install the `dsh` Command

1. Download and install the latest [DeepSeek Harness desktop app](https://www.deepseek.com/en/harness/).
2. Open the app and select **Manage dsh Command…** from the **DeepSeek Harness** menu on macOS or the **Application** menu on Windows. Click **Install** and authenticate as an administrator if prompted.

   ![Manage dsh Command in the macOS DeepSeek Harness menu and the Windows Application menu](https://api-docs.deepseek.com/img/computer_use/install_dsh_en.png)
3. Open a new terminal and verify the installation.

   - **macOS** — Run `which dsh` and note the absolute path (usually `/usr/local/bin/dsh`).
   - **Windows** — Run `dsh --version` and check that it prints a version number.

### Grant System Permissions

Follow [Set Up Computer Use](#enable-computer-use) in the DeepSeek Harness section above to grant system permissions. If you have already done so, you don’t need to repeat this step.

### Connect Your MCP Client

By default, `DSH_CUA_CONSENT` is set to `elicit`. The client asks you to approve access to each app.

For unattended runs such as `claude -p`, set `DSH_CUA_CONSENT` to `allow` only if you want to approve **all app access requests** automatically for that connection.

#### Claude Code

**[Windows]**

Run this command in Command Prompt (`cmd.exe`):

```bat
claude mcp add-json dsh_cua "{\"type\":\"stdio\",\"command\":\"cmd\",\"args\":[\"/c\",\"dsh\",\"--profile\",\"cua-mcp\"],\"env\":{\"DSH_CUA_CONSENT\":\"elicit\"},\"timeout\":600000,\"alwaysLoad\":true}"
```

**[macOS]**

Replace `/absolute/path/to/dsh` with the path returned by `which dsh` above, then run:

```sh
claude mcp add-json dsh_cua '{"type":"stdio","command":"/absolute/path/to/dsh","args":["--profile","cua-mcp"],"env":{"DSH_CUA_CONSENT":"elicit"},"timeout":600000,"alwaysLoad":true}'
```

By default, the configuration is private to you and applies only to the current project. To use it across all your projects, add `--scope user` after `add-json`.

Run `claude mcp list` and check that `dsh_cua` shows `✔ Connected`.

#### Other MCP Clients

For MCP-compatible clients such as Cursor and VS Code, add the `dsh_cua` entry below to your configuration file. In [VS Code’s `.vscode/mcp.json`](https://code.visualstudio.com/docs/agents/reference/mcp-configuration), change the top-level key from `mcpServers` to `servers`.

**[Windows]**

```json
{
  "mcpServers": {
    "dsh_cua": {
      "type": "stdio",
      "command": "cmd",
      "args": ["/c", "dsh", "--profile", "cua-mcp"],
      "env": { "DSH_CUA_CONSENT": "elicit" }
    }
  }
}
```

**[macOS]**

Replace `/absolute/path/to/dsh` with the path returned by `which dsh` above:

```json
{
  "mcpServers": {
    "dsh_cua": {
      "type": "stdio",
      "command": "/absolute/path/to/dsh",
      "args": ["--profile", "cua-mcp"],
      "env": { "DSH_CUA_CONSENT": "elicit" }
    }
  }
}
```
