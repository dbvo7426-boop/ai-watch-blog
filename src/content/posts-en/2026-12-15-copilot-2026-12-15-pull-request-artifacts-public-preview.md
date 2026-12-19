---
title: "Pull request artifacts are now in public preview"
description: "Pull requests get an Artifacts tab where people, apps, and agents attach Markdown or HTML analysis and demos, with REST API, CLI, and MCP support."
pubDate: 2026-12-15
category: copilot
type: news
tags: [pull requests, artifacts, public preview, GitHub MCP Server]
source: https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/
draft: false
importance: medium
---

Pull requests now have an **Artifacts** tab, "a dedicated place for people, apps, and agents to attach analysis, demos, and other kinds of interactive evidence" about a change.

## Formats and uses

Artifacts are Markdown or HTML attachments. Markdown can include images and videos; HTML can be richly interactive. Each artifact can be tied to a specific commit, and agents can read them to investigate regressions or confirm fixes. Example uses include before-and-after screenshots, performance analysis, architecture diagrams, code tours, and Copilot code review overviews published as artifacts.

## Publishing

- **REST API:** `PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}` creates or updates an artifact.
- **GitHub CLI:** the `gh-pr-artifact` extension.
- **GitHub MCP Server:** enable the `pull_request_artifacts` feature flag in version 2.3.0 or later.
- **Automations:** GitHub Actions, Agentic Workflows, and Copilot automations.

## Availability

Public preview for everyone on github.com. Turn on "Pull Request Artifacts" in the Feature Preview tab, then open a pull request and select the Artifacts tab. A sample repository (github/pr-artifacts-getting-started), documentation, and a feedback discussion are linked from the announcement.
