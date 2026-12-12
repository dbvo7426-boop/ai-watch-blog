---
title: "GitHub Desktop 4.0: Copilot-assisted and per-account commits"
description: "GitHub Desktop 4.0 lets each account use its own commit name and email, and adds Copilot-assisted commits that plan and split changes into focused commits."
pubDate: 2026-12-10
category: copilot
type: news
tags: [GitHub Desktop, GitHub Copilot, Git]
source: https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga/
draft: false
importance: medium
---

GitHub Desktop 4.0 changes how you commit in two ways: each account gets its own commit identity, and Copilot can plan and create commits for you.

## Account-aware commit authorship

Previously, a repository's assigned account decided how GitHub Desktop signed in, but commits used the name and email from your Git configuration. That could attach a personal email to work repositories, or the reverse. In 4.0 each repository commits as its assigned account. You can:

- Set a commit name and email per account. Repositories assigned to that account use them automatically, without changing the identity other Git applications use.
- Choose which repositories use each account in Accounts settings.
- Pick an account when creating a new repository.
- Opt in to sharing these identities with external Git applications such as your terminal or editor. This is off by default.

This builds on version 3.7.0, which allowed personal and work accounts, including multiple accounts on the same host, to be signed in side by side.

## Copilot-assisted commits

Copilot previously wrote a message for one commit at a time. Now you select the changes to include, and Copilot plans, splits, and creates focused commits, each with its own generated message. You stay in control of the Git operations and can recover if something goes wrong.

## Availability

Copilot-assisted commits are available on all GitHub Copilot plans. GitHub Desktop is free, but Copilot-powered features require Copilot access. Update from the GitHub Desktop app page.
