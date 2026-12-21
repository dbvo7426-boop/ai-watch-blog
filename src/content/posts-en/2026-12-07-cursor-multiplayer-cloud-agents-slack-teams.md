---
title: "Cursor makes Cloud Agents multiplayer by default across Slack, Teams, GitHub, Linear and Jira"
description: "Teammates can mention @Build in Slack or Teams, or @cursor on GitHub PRs, and steer a running agent together. Agents use team-owned service accounts, and personal secrets are no longer loaded. Plan tiers are undisclosed."
pubDate: 2026-12-07
category: cursor
type: news
tags: [Cursor, Cloud Agents, Slack, Microsoft Teams, GitHub]
source: https://cursor.com/changelog/multiplayer-slack
draft: false
importance: medium
---

Cursor says Cloud Agents are now built for multiplayer teamwork and steering by default. Users start one by mentioning `@Build` in a Slack or Microsoft Teams channel or thread, or `@cursor` on a GitHub pull request. Linear and Jira are also listed as supported surfaces.

**What changes**

- Teammates can add context or steer a running agent inside the thread.
- `@Build` confirms its task right away and posts status updates. Replies are shorter, and agents respond only to relevant messages.
- Agents ask the appropriate person in the thread for authentication or guidance.

**Accounts and billing**

- Agents on shared surfaces run under team-owned service accounts, so personal secrets, files and skills are not attached to the cloud agent VM.
- An agent runs as the teammate who is steering it: that person's authentication, private approval prompts, commit and PR attribution, and billing apply.
- Only members of the same Cursor team who have their own access to the repository can view or steer an agent.
- Automation and API service accounts still run on their own with team credentials and MCP connections.

**Action required**

- Enable shared follow-ups under Team Followups in Cloud Agents settings, or ask a team admin to.
- Workflows that depend on personal secrets, files or skills must move to team- or environment-level configuration.
- Agents fall back to a personal account on personal self-hosted machines, personal environments, or teams that restrict Cloud Agent access to individual users.

The entry does not state plan tiers, pricing or rollout timing; these are undisclosed.
