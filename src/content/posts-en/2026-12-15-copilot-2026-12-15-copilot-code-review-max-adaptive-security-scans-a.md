---
title: "Copilot code review: Max, Adaptive, security scans generally available, new 30% off discount"
description: "Five Copilot code review features reach GA, and automatic Adaptive-effort reviews dispatched December 15-31, 2026 cost 30% less."
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, code review, GA, pricing]
source: https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/
draft: false
importance: high
---

Five Copilot code review features are now generally available, and GitHub is running a holiday discount on automatic reviews.

## Holiday discount

Automatic reviews at **Adaptive** effort dispatched from December 15 through December 31, 2026 (Pacific time; ends 23:59 PT) cost 30% less, regardless of when automatic review was turned on. Manual reviews and automatic reviews at Lite, Balanced, or Max are not eligible. To qualify, enable automatic review with Adaptive as the effort level. Full terms are at gh.io/ccr-holiday-promotion-2026.

## Generally available features

- **Adaptive review effort:** Copilot assesses each pull request's complexity and risk and reviews at Lite, Balanced, or Max, never exceeding the maximum set at enterprise, organization, or repository level. Each review shows the level chosen.
- **Max review effort:** the most thorough option; it runs independent passes using models from different providers and merges findings into one review. Estimated average AI credit cost per review: about $0.25 (Lite), $1.50 (Balanced), $10 (Max).
- **Secret Protection AI Scan:** flags exposed secrets in a pull request's added lines, covering known formats (500+ types from 150+ partners) and unformatted secrets via LLMs. Off by default; uses Secret Protection AI credits.
- **Dependency vulnerabilities:** checks added or updated packages against the GitHub Advisory Database and comments with severity and first patched version. Low-severity advisories are not reported. Off by default.
- **License compliance:** comments when a package's license falls outside a built-in list of commonly allowed open source licenses; it does not use your enterprise's license policy. Off by default.

The last three are enabled under Copilot > Code review in organization or repository settings, and add to AI credit usage.

## Changes to note

On **January 14, 2027**, the built-in default review effort changes from Balanced to Adaptive when no other setting applies. Adaptive may choose Max where allowed, using more AI credits; select Balanced to keep the current behavior. Also, Max, Adaptive, and scan settings saved during the preview now apply even in organizations that had preview features turned off, so reviews there may use more credits.
