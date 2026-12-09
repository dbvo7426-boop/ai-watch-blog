---
title: "Dependabot alerts now pause on inactive repositories"
description: "GitHub turns off Dependabot alerts on most repositories with no activity in the past year. Existing alerts are archived, not deleted, and return on any push."
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, Dependabot, Security]
source: https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/
draft: false
importance: medium
---

GitHub now turns off Dependabot alerts on most repositories with no activity in the past year. Existing alerts are archived rather than deleted and can be restored at any time. GitHub says this keeps Dependabot fast and reliable for actively developed repositories as vulnerability discovery and alert volume grow.

## Details

- **What counts as activity:** pushing to any branch or tag, creating the repository, or turning on Dependabot alerts.
- **Reactivation:** any push turns alerts back on automatically, and you can also enable them in repository settings. Archived alerts are restored and the one-year clock resets.
- **Exemptions:** alerts stay on for repositories with an enforced security configuration that enables them, and for enterprises whose Dependabot alerts policy does not let repository administrators enable or disable alerts.
- **Scope:** all github.com plans and GitHub Enterprise Cloud with data residency, where archived alerts stay in the enterprise's data region. It does not apply to GitHub Enterprise Server.
