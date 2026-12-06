---
title: "GitHub Copilot in VS Code, November 2026 releases: browser use, inbox mode and chat windows"
description: "Highlights from VS Code v1.145 to v1.148, including Browser Use, experimental Inbox mode, chat windows and Dev Containers for agent sessions."
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Copilot, VS Code, Agents, Dev Containers]
source: https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/
importance: medium
---

GitHub summarized the Copilot updates in VS Code v1.145 through v1.148, shipped throughout November 2026. The changelog does not assign each feature to a specific version.

**Agent browser use and remote HTML preview**

- Remote HTML preview: the integrated browser can open HTML files from SSH, WSL and Dev Container workspaces without copying them locally, and preview apps running on remote agent hosts. Enable `workbench.browser.enableRemoteProxy`, then right-click a remote HTML file and choose Open in Integrated Browser.
- Browser Use (preview): Copilot can interact with your default Chrome or Edge browser, including existing signed-in sessions, for example to check navigation or capture a screenshot. You complete sign-in and sensitive steps yourself. Setup: install the GitHub Copilot browser extension, have Node.js 22 or later on PATH, enable `chat.agentHost.browserUse.enabled` and restart, run `/plugin enable browser-use` in a local Copilot harness session, and approve site access.

**Inbox mode (experimental)**

Organizes agent sessions like an email inbox, with sessions needing attention at the top and workspace and environment filters. Acknowledge hides sessions that no longer need attention; Put on Hold and Snooze defer follow-up. New activity clears an acknowledgement, and acknowledging does not stop or archive a session. Enable `sessions.list.inboxEnabled`, then turn on the Inbox toggle.

**Chat windows (preview)**

Open chats in separate windows to follow progress next to editors and terminals. Each window can hold multiple chats with a customizable layout, and windows restore after restart. Enable `sessions.chatWindows.enabled` in Stable, then use Open in > New Window; Move to Main Window returns a chat.

**Remote environments and Dev Containers**

- A redesigned Remote Environments editor shows connection status, last activity and operating system. Manage Remote Environments opens from the Environment picker, with a Troubleshoot option for failed connections.
- Share as GitHub Environment makes agent sessions on a connected SSH host, WSL distribution or Dev Tunnel reachable from another device or supported Copilot client.
- Dev Containers for agent sessions (experimental) create isolated Linux workspaces without writing container configuration. Enable `chat.agentHost.devContainer.environments.enabled`, then use More Actions > Create Dev Container on a Docker-enabled host.

**Sandbox access and password prompts**

- Sandbox retries: a command blocked by file or folder restrictions can be retried inside the sandbox with updated permissions.
- Sandbox bypass approvals: grant access for the session, workspace or user; commands still do not run outside the sandbox.
- Commands like `sudo -A`, `ssh` and `git` can prompt for a password, passphrase or confirmation in chat. Responses go only to the requesting program, not the model, when the connection supports private delivery; in some relayed sessions you can only cancel.

The changelog also mentions inline HTML previews, model comparison updates, MCP skills and Markdown editor enhancements.
