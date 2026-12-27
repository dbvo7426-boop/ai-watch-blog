---
title: "Public monitoring adds alerts for generic patterns"
description: "The enterprise Public monitoring view now shows alerts for secrets not tied to a specific provider, such as private keys and database connection strings."
pubDate: 2026-12-22
category: copilot
type: news
tags: [GitHub, Secret Protection, Secret Scanning, Public Monitoring, Security]
source: https://blog.github.com/changelog/2026-12-22-public-monitoring-adds-alerts-for-generic-patterns/
draft: false
importance: medium
---

GitHub announced on December 22, 2026 that the "Public monitoring" view in an enterprise now shows alerts for secrets that are not tied to a specific provider, such as private keys and database connection strings.

## What changes

- Public monitoring alerts now cover generic patterns in addition to provider-specific secrets.
- Existing Public monitoring users may see more alerts even if no new leaks occurred. These can include secrets detected as far back as when Public monitoring was enabled.

## Availability

The feature is available at no additional cost to GitHub Enterprise Cloud customers with GitHub Secret Protection or GitHub Advanced Security. GitHub's documentation covers how to view and manage Public monitoring alerts.

## Not disclosed

The announcement does not list the full set of generic patterns beyond the examples above.
