---
title: "Assign code scanning alerts to agentic autofix via REST API"
description: "A new REST API endpoint assigns up to 25 code scanning alerts from one repository to a single agentic autofix session."
pubDate: 2026-12-16
category: copilot
type: news
tags: [Code Scanning, Agentic Autofix, REST API, Security]
source: https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/
draft: false
importance: low
---

You can now use the GitHub REST API to assign up to 25 code scanning alerts from the same repository to a single agentic autofix session. This automates what you could already do by selecting alerts in the alert list and assigning them to Copilot.

## How it works

Send a POST request to `/repos/{owner}/{repo}/code-scanning/agentic-autofixes` with an `alert_numbers` array. A `202 Accepted` response means the session has been queued.

## Requirements

- Write access to the repository.
- Permission to manage code scanning alerts.
- Agentic autofix enabled for the repository.

## Availability

Available to GitHub Code Security and GitHub Advanced Security customers on GitHub Enterprise Cloud, including Enterprise Cloud with data residency. Not available on GitHub Enterprise Server.
