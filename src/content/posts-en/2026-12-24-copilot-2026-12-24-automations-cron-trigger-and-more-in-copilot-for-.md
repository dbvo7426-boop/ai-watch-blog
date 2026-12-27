---
title: "Automations cron trigger and more in Copilot for JetBrains"
description: "Copilot for JetBrains adds inline chat handoff, a cron trigger for automations in preview, new ways to start remote sessions, MCP elicitation and a proxy exclusion setting."
pubDate: 2026-12-24
category: copilot
type: news
tags: [GitHub Copilot, JetBrains, Automations, MCP, Remote Sessions]
source: https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/
draft: false
importance: medium
---

GitHub released an update to GitHub Copilot for JetBrains IDEs on December 24, 2026. It adds inline chat handoff, more scheduling options for automations, new ways to start remote sessions, MCP elicitation support and a proxy exclusion setting.

## What's new

- **Continue inline chat in Copilot Chat:** move an active inline chat into Copilot Chat. Unaccepted changes move with it, and inline sessions stay in chat history.
- **Automations (preview):** a cron trigger schedules tasks at set times. You can also stop an active run from its run details.
- **Remote session starts:** start a chat session in a connected remote environment if the host allows it. With remote access enabled, other Copilot clients can start sessions on your computer. The "Allow creating new sessions" setting is on by default, and these sessions show as shared after the first message.
- **Agent request review:** when Copilot asks to run a tool, you can decline and leave feedback via Comment, or copy the command for review with Copy Command.
- **MCP elicitation:** when an MCP server requests input during a tool call, respond through a form in chat or through your browser, or cancel or decline.
- **Proxy exclusions:** under Settings > GitHub Copilot > Network, the "No proxy for" field lets Copilot connect directly to listed hosts, such as internal MCP servers, while the custom HTTP proxy still applies to others.

## Experience and quality

- Autopilot appears in the agent mode picker; the permissions picker keeps Manual Approvals and Allow All with clearer descriptions.
- "Try again" reconnects a remote environment without losing the active conversation.
- "Load Copilot Sessions" (Tools > GitHub Copilot) restores missing sessions to the current project's chat history.
- Inline change review is more reliable after repeated edits and when reopening edited files; keyboard navigation to chat actions is restored; text is easier to read when the IDE theme and editor color scheme differ.

## Changed

- Assisted approvals are now generally available for Copilot agent sessions.
- Shared remote access sessions persist after an IDE restart and resume when another device opens them.
- Enabling sandbox in enterprise managed settings disables the local harness.

## Not disclosed

The announcement gives no plugin version number and no plan or pricing details. Users are pointed to the latest GitHub Copilot plugin on the JetBrains Marketplace.
