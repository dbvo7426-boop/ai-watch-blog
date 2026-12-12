---
title: "Severity filters for GitHub Copilot code review"
description: "A new repository setting lets you choose which comment severities Copilot code review posts on pull requests, so minor suggestions no longer bury high-priority feedback."
pubDate: 2026-12-09
category: copilot
type: news
tags: [GitHub Copilot, Code review, Pull requests]
source: https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/
draft: false
importance: medium
---

GitHub added a repository setting that controls which comment severities Copilot code review posts on pull requests. You can hide lower-priority suggestions without turning code review off. GitHub notes this helps when minor suggestions make it hard to spot higher-priority feedback.

## Filter options

- **Show all comments (default):** Copilot posts comments at every severity. No change is needed to keep this behavior.
- **Show medium and high:** Copilot skips low-severity comments.
- **Show high only:** Copilot posts only high-severity comments.

## How to configure

1. Open the repository settings.
2. Select **Copilot**, then **Code review**.
3. Choose a filter under "Filter comments by severity."

Administrator access to the repository is required to change the setting.

## Availability

The setting is generally available on github.com for repositories where Copilot code review is available: Copilot Pro, Pro+, Max, Business, and Enterprise.
