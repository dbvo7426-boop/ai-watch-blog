---
title: "Trigger Dependabot version updates with the REST API (GA)"
description: "A REST API now triggers Dependabot version updates for a dependabot.yml entry or a multi-ecosystem group and reports job status. Generally available on github.com."
pubDate: 2026-12-15
category: copilot
type: news
tags: [Dependabot, REST API, GA, supply chain security]
source: https://blog.github.com/changelog/2026-12-15-trigger-version-updates-from-the-dependabot-api-ga/
draft: false
importance: low
---

GitHub now lets you trigger Dependabot version updates through the REST API.

## What you can do

- **Trigger a single entry** from your `dependabot.yml`, identified by package ecosystem, directory, and optionally target branch.
- **Trigger a multi-ecosystem group:** all its entries run together and update the group's combined pull request.
- **Track progress:** check each job's status and the pull requests it opened until it finishes.

## Limits and availability

Requests are rate limited per account and per repository; request and response details are in the REST API documentation for Dependabot updates. It is generally available on github.com for all plans and will arrive in GitHub Enterprise Server 3.25.
