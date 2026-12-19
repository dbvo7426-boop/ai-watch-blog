---
title: "GitHub package firewall now supports Python packages from PyPI"
description: "In public preview for GitHub Enterprise Cloud, package firewall checks PyPI packages against enterprise policy, extending beyond npm. Free during the preview."
pubDate: 2026-12-14
category: copilot
type: news
tags: [package firewall, PyPI, supply chain security, public preview]
source: https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/
draft: false
importance: medium
---

GitHub package firewall now checks Python packages installed from the public PyPI registry against your enterprise's policy. It previously covered only npm packages.

## How it works

Point your Python package manager at your enterprise's package firewall endpoint. Every package pulled through that endpoint is checked before installation, and packages that fail policy are blocked automatically.

## Policy options

- Block packages with known malware advisories.
- Block packages with vulnerabilities at or above a severity you choose.
- Require a minimum package age before installation.
- Block attestation downgrades.

As with npm, enterprise administrators can allow or block specific packages and review exception requests in enterprise settings.

## Availability

Public preview for GitHub Enterprise Cloud, including data residency, and free during the preview period. Configuration is described in the docs page "Protecting endpoints with GitHub package firewall". Feedback goes to a GitHub Community discussion.
