---
title: "Weekly scheduled AI scans for repositories"
description: "AI Scan for repositories can now run weekly on the default branch, enabled in repository settings or via the REST API, in public preview."
pubDate: 2026-12-16
category: copilot
type: news
tags: [Code Scanning, AI Scan, Public Preview, Security]
source: https://blog.github.com/changelog/2026-12-16-code-scanning-automatic-triggers-for-full-repo-ai-scans-public-preview/
draft: false
importance: medium
---

You can now schedule AI Scan for repositories to run weekly on the default branch, so scans run without being started manually. The schedule can be enabled in repository settings or through the REST API. This is a public preview.

## How it works

- **Who can enable it:** repository administrators and security managers, after AI Scan for repositories is enabled.
- **Timing:** scans are spread across the week, so the first scheduled scan may not run right away. After that, the repository is scanned on the same day and time each week.
- **On-demand scans:** start one for a single repository from its code scanning alerts page, or select up to 20 repositories from the organization-level alerts list. On-demand scans do not change the weekly schedule. If one is running when a weekly scan is due, the weekly scan is skipped.
- **Visibility:** the code scanning page shows when the last scan ran, whether it was scheduled or on demand, and when the next weekly scan is due.
- **API:** set `scheduled_repository_scan` to `enabled` or `disabled` when updating AI Scan enablement for a repository.

## Availability and cost

Public preview for GitHub Team and GitHub Enterprise Cloud. Not available on GitHub Enterprise Server. Each scan, scheduled or on demand, uses Code Security AI credits and GitHub Actions minutes on GitHub-hosted runners.
