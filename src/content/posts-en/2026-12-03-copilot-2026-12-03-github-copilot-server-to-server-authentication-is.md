---
title: "GitHub Copilot server-to-server authentication is now generally available"
description: "Services built with the Copilot SDK can use short-lived GitHub App installation tokens, with usage billed to the organization."
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub Copilot, Copilot SDK, GitHub Apps, Authentication, GA]
source: https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/
draft: false
importance: medium
---

Server-to-server authentication for GitHub Copilot is now generally available. It entered public preview in October 2026.

**What it does**

Services and agents built with the Copilot SDK can use short-lived GitHub App installation tokens to make requests on behalf of an organization, without a signed-in user's credentials.

**Billing and controls**

- Usage is attributed and billed to the organization where the app is installed.
- The organization's model policies, budgets and spending controls still apply.
- Organization owners can find app-attributed usage in AI usage CSV reports.
- Owners can stop an app's access by suspending or uninstalling it.

Anyone already using the public preview needs no changes. GitHub points to guides on server-to-server authentication for the Copilot SDK and on managing GitHub App access to an organization's Copilot.
