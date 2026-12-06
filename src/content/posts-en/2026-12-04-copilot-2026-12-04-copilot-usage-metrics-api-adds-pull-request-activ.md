---
title: "Copilot usage metrics API adds pull request activity to user reports"
description: "User-level 1-day and 28-day reports now include per-user counts of pull requests created, reviewed and merged, with Copilot attribution."
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Copilot, Usage Metrics, REST API, Pull Requests]
source: https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/
importance: medium
---

The user-level 1-day and 28-day reports in the Copilot usage metrics API now include pull request activity for enterprises and organizations. Each user row has a `pull_requests` object with counts of pull requests the user created, reviewed and merged, and how many involved Copilot cloud agent or Copilot code review.

**Fields in `pull_requests`**

- `total_created`: pull requests the user created that day. Pull requests created by Copilot cloud agent count for the user who started the agent.
- `total_created_by_copilot`: the part of `total_created` that Copilot cloud agent created for the user.
- `total_reviewed`: pull requests the user reviewed that day, excluding their own.
- `total_reviewed_by_copilot`: the user pull requests that Copilot code review reviewed that day.
- `total_merged`: the user pull requests merged that day.
- `total_merged_created_by_copilot`: the part of `total_merged` created by Copilot cloud agent.
- `total_merged_reviewed_by_copilot`: the part of `total_merged` reviewed by Copilot code review.

**Why it matters**

Pull request metrics were previously available only in aggregate enterprise, organization and repository reports. Per-user counts let you compare throughput and Copilot-assisted work across users and teams without combining separate API calls.

**Access**

Enterprise owners, billing managers, organization owners, and users with a custom role holding the View Organization Copilot Metrics or View Enterprise Copilot Metrics permission can access the reports. The Copilot usage metrics policy must be enabled.

**Notes**

- Only users who used Copilot on a given day appear in the reports.
- Pull requests from bots other than Copilot cloud agent are not attributed to a user, so user totals can be lower than enterprise or organization totals.
- A pull request with two reviewers counts once per reviewer, so summed `total_reviewed` can exceed the aggregate.
- Users with no pull request activity on a day show zeros.
- Median time to merge is not included; it is available only in enterprise, organization and repository reports.
