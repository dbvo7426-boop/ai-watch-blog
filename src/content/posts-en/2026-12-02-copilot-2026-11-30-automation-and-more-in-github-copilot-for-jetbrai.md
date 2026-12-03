---
title: "GitHub Copilot for JetBrains adds Automation preview and more model options"
description: "The update adds scheduled automated tasks, Microsoft Foundry and Azure OpenAI models, and drops support for JetBrains IDEs 2025.2."
pubDate: 2026-11-30
category: copilot
type: news
tags: [GitHub Copilot, JetBrains, IntelliJ IDEA, Automation, MCP]
source: https://blog.github.com/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/
draft: false
importance: medium
---

GitHub released an update to GitHub Copilot for JetBrains that adds automation, more model options and expanded change review, and makes settings and chat sessions easier to use and more reliable.

**What is new**

- **Automation (Preview):** create automated tasks and run them on a regular schedule.
- **More model options for the Copilot agent:** configure Microsoft Foundry and Azure OpenAI models and select a thinking effort. Custom agents automatically use the first available model from their preferred list.
- **Continue GitHub Copilot app sessions in IntelliJ IDEA:** opening a session from the Copilot app takes you directly to it in IntelliJ IDEA.

**User experience**

- Copilot Fusion in inline chat shows clearer model and token details and a more reliable model picker. Organization-default models carry an "org default" label.
- Voice dictation settings have a wider microphone picker and clearer device and language details.
- The settings page groups options into dedicated pages.
- The view for completed thinking and subagent activity opens at the start and remembers scroll position.
- Plugin update prompts include a "View release notes" link.
- Slash-command suggestions use distinct icons for commands and skills, search uses fuzzy matching, and the `#` picker filters as you type.

**Quality fixes**

The update fixes issues that could delete saved chat history, stall large sessions on resume, or block sign-in behind an HTTPS proxy. It also makes background-agent file changes easier to track and restores unread indicators for cloud sandbox replies that finish after you navigate away.

**Changed and deprecated**

- The built-in JetBrains MCP server integration is generally available in JetBrains IDEs 2026.1 and later.
- When you open or import a Maven project, automatic vulnerability checks again send dependency coordinates to the GitHub Advisory Database.
- **Deprecation:** GitHub Copilot no longer supports JetBrains IDEs 2025.2. Upgrade to 2025.3 or later to keep receiving Copilot updates.

Update the plugin from the JetBrains Marketplace. Feedback can go through in-IDE options or the microsoft/copilot-intellij-feedback repository.
