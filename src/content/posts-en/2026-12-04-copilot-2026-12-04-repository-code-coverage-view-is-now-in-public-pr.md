---
title: "GitHub Code Quality adds a repository code coverage view in public preview"
description: "A new view shows default-branch line coverage, a history chart and an optional display-only coverage target."
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Code Quality, Code Coverage, Public Preview, Testing]
source: https://blog.github.com/changelog/2026-12-04-repository-code-coverage-view-is-now-in-public-preview/
draft: false
importance: medium
---

GitHub Code Quality now has a Code coverage view for each repository, in public preview. Code coverage measures the percentage of reported source-code lines that tests execute.

**What the view shows**

- Current coverage: the line coverage percentage for the default branch, based on the latest reports. Multiple reports are combined, and lines covered by more than one report count once.
- Coverage history: a line chart of default-branch line coverage over the last 30 days, with 14-day and 90-day options, updated once a day.
- Coverage target: admins and maintainers can set an overall line coverage target, visible to anyone who can see Code Quality results. It is display-only and does not block merges.

**Setup**

Enable GitHub Code Quality for the repository and upload Cobertura XML coverage reports from the default branch.

**Availability**

GitHub Enterprise Cloud and GitHub Team, including Enterprise Cloud with data residency. It is not available on GitHub Enterprise Server.
