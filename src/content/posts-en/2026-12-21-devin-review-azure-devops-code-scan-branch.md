---
title: "Devin improves GitLab and Azure DevOps support in Devin Review and adds branch targeting for Code Scans"
description: "Devin Review gains Azure DevOps PR labels and work item support and starts a fresh review when Devin is re-requested as reviewer. A beta v3 API returns a Code Scan finding's activity timeline, and API-created scans can target a specific branch."
pubDate: 2026-12-21
category: devin
type: news
tags: [Devin, Devin Review, Azure DevOps, Code Scan]
source: https://docs.devin.ai/release-notes/overview
draft: false
importance: low
---

The Devin release notes for December 21, 2026 list three changes.

**Devin Review**

- Better compatibility with GitLab and Azure DevOps, including Azure DevOps pull request labels and work item support through the existing connection.
- A fresh Devin Review starts when Devin is re-requested as a reviewer.

**Security**

- A beta v3 API endpoint returns the activity timeline of a Code Scan finding at the organization or enterprise level. It includes up to the 1,000 most recent events, plus referenced board statuses, tags and users.
- Single-repository scans (Normal, Deep and Threat Model) accept a `branch` target when created via the API. The scan checks out that branch for the initial run and for re-runs.
