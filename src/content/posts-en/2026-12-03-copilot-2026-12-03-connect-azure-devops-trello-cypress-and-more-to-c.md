---
title: "GitHub Copilot adds 17 connectors including Azure DevOps, Trello and Cypress"
description: "Seventeen more GitHub-verified MCP servers are available as Copilot connectors in public preview for all plans."
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub Copilot, Connectors, MCP, Azure DevOps, Trello]
source: https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/
draft: false
importance: medium
---

GitHub has added 17 more services that can be connected to GitHub Copilot as connectors, which are GitHub-verified MCP servers. They join the 30-plus connectors already available, such as Slack, Figma and Sentry.

**New connectors (public preview)**

Algolia, Attio, Azure DevOps, BrowserStack, ClickHouse, Cypress, Evernote, Fathom, Fireflies, Granola, Klaviyo, Plaid, PlanetScale, Sanity, Semgrep, Todoist and Trello.

**How to connect**

- Copilot app: open Customize and select Connect.
- Copilot CLI: run /mcp, open the Connectors tab and select Connect.
- VS Code: open the Agents window, go to Customizations and connect the service.
- github.com: choose the service on the Copilot customization page.

**Plans and requirements**

- Connectors are in public preview for all Copilot plans.
- On Copilot Business and Enterprise, admins must enable the Editor preview features policy.
- If an enterprise MCP allowlist names connectors individually rather than using a wildcard, an admin must add the new ones.
- Azure DevOps requires a Microsoft Entra ID account.
- A Cypress Cloud admin must turn on the Cloud MCP integration.
