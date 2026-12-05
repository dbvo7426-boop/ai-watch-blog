---
title: "Copilot code review adds dependency vulnerability and license compliance scans"
description: "Two public preview scans flag risky dependencies in the pull request that adds them, off by default."
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub Copilot, Code Review, Dependencies, Security, License Compliance]
source: https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/
draft: false
importance: medium
---

Copilot code review can now flag a risky dependency in the pull request that adds it, so it can be fixed before merging. Both scans are in public preview and may change.

**Dependency vulnerability scan**

Added or updated packages are checked against advisories in the GitHub Advisory Database. Comments name the advisories, their severity and the first patched version when one exists. Low-severity advisories are not reported.

**License compliance scan**

The license of each added or updated package is checked against a built-in set of commonly allowed open source licenses, and Copilot comments when a license falls outside that set. Packages without license information are not flagged. The scan does not use an enterprise's own license policy (GitHub points to open source license compliance for that), and it does not run on branches where a ruleset requires its results before merging.

**Availability and setup**

- Available on Copilot Pro, Pro+, Max, Business and Enterprise.
- Each review uses AI credits, and the scans add to that usage.
- Both scans are off by default. Enable them under Settings, Copilot, Code review at the organization or repository level; a repository setting overrides the organization default.

The full list of allowed licenses and the exact flagging criteria beyond the low-severity exclusion are undisclosed.
