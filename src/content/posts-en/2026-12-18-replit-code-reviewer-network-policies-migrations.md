---
title: "Replit adds Code Reviewer, Network Policies, migration validation and a Daybreak scanning waitlist for Enterprise"
description: "Replit Code Reviewer posts severity-ranked findings on GitHub PRs and GitLab MRs without approving or merging. Network Policies control outbound access, and migrations are validated against a temporary copy of the production database."
pubDate: 2026-12-18
category: replit
type: news
tags: [Replit, Enterprise, Code Review, Security, Database]
source: https://docs.replit.com/updates
draft: false
importance: medium
---

Replit posted several updates on December 18, 2026, mostly for Enterprise.

- Replit Code Reviewer for Cloud Agents: automatically reviews GitHub pull requests and GitLab merge requests on Replit Enterprise. It posts inline findings by severity and category, and never approves, merges or deploys. Admins enable it per repository.
- Network Policies (Enterprise workspaces): Environments and Projects can be set to Full or Limited outbound access, with up to 25 policies attached. Deny rules override allow rules. Replit-managed presets and custom lists support hostnames, wildcard subdomains and IPv4 CIDRs. Blocked destinations appear as cards in chat.
- Database: an upgraded migration engine validates generated SQL against a temporary copy of the production database before publishing, and apps can opt out of Replit-managed publish migrations. A new Production Monitoring tab shows active queries and query performance. Backups and point-in-time recovery are described as more reliable.
- OpenAI Daybreak security scanning: an Enterprise early-access waitlist for scanning in Cloud Agents, started with `/scan`. It builds and tests apps in isolated sandboxes, verifies high-priority findings with proofs of concept and can prepare fix pull requests. Replit manages model access, and it works with Bring Your Own Cloud. This is a waitlist, not general availability.
- Smaller items: Replit Voice (beta) dictation in Desktop App v1.1.37 for Mac and Windows, a Cmd/Ctrl+K then Enter shortcut for a new chat, and refreshed light and dark themes.
