---
title: "AI Scan adds alerts for weak and classical cryptography"
description: "AI Scan in GitHub code scanning can now flag weak cryptography and classical algorithms that may need review when planning a move to post-quantum cryptography."
pubDate: 2026-12-18
category: copilot
type: news
tags: [AI Scan, Code Scanning, Cryptography, Post-Quantum, Public Preview]
source: https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/
draft: false
importance: medium
---

GitHub announced on December 18, 2026 that AI Scan in GitHub code scanning can now flag selected uses of cryptography that are weak, or classical algorithms that may need review as you plan a move to post-quantum cryptography (PQC).

## Why

Searching for algorithm names shows where they appear, but not how they are used, such as to secure a connection, verify a signature, or run a test. AI Scan's alerts aim to close that gap.

## What it flags

- **Weak cryptography** that may need replacing or a more secure configuration.
- **Classical cryptography** that may need review for PQC planning, even if it isn't considered weak today.

Each alert points to the relevant code or configuration, explains why it was flagged, and recommends what to investigate or change. Findings appear in your repository's code scanning alerts. GitHub says the alerts are a starting point, not a complete cryptographic inventory or a compliance assessment.

## Availability and billing

- Public preview on GitHub.com, enabled by default for repositories that use AI Scan.
- Available for public repositories, and for private or internal organization repositories with GitHub Code Security or GitHub Advanced Security. Not available on GitHub Enterprise Server.
- A GitHub Copilot license isn't required. Each scan uses Code Security AI credits and GitHub Actions minutes.
