---
title: "Secret scanning for GitHub Actions workflow logs is generally available"
description: "After a workflow run completes, secret scanning checks its logs for supported provider patterns and raises alerts. Available to Enterprise Cloud customers with Secret Protection or Advanced Security."
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, Secret scanning, GitHub Actions, Security]
source: https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/
draft: false
importance: medium
---

Secret scanning alerts for GitHub Actions workflow logs are now generally available, following the public preview announced in November. After a run completes, secret scanning checks the logs for supported provider patterns and creates alerts, working alongside Actions' existing masking.

## Details

- **Finding alerts:** filter a repository's secret scanning alerts by `location:actions-logs`.
- **Remediation:** alerts do not remove credentials from logs. GitHub advises rotating the exposed credential and checking other runs of the same workflow for additional exposures.
- **Scope:** only runs that complete after the feature is enabled are scanned; existing logs are not. Generic patterns, custom patterns and AI-detected secrets are excluded.
- **Alert limits:** in private and internal repositories, up to 10 alerts per secret type are opened in each workflow, and closed alerts count toward that limit. Public repositories have no such limit.
- **Existing masking:** Actions already masks secrets passed to jobs, `GITHUB_TOKEN`, `add-mask` values and certain credential formats (such as GitHub personal access tokens, some Azure keys, npm tokens and NuGet API keys). Masked values do not generate alerts, but supported secrets that remain visible can.
- **Availability:** GitHub Enterprise Cloud customers with GitHub Secret Protection or GitHub Advanced Security. Enterprise owners enable it under Policies > Advanced Security by setting All repositories to Enabled. It is off by default, applies only to repositories with secret scanning enabled, and is not part of free secret scanning for public repositories.
