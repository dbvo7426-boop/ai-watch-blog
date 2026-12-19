---
title: "Agent Merge in the cloud adds review fixes and easier rollout"
description: "Cloud Agent Merge can now fix review comments and code scanning alerts, and pull request policies can enable it automatically across repositories."
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, Agent Merge, pull requests, cloud agent]
source: https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/
draft: false
importance: medium
---

With Agent Merge, Copilot watches your pull request and automatically fixes blockers that stand in the way of merging. It is available in the cloud and locally in the GitHub Copilot App and Visual Studio Code.

## New: what it can fix

Cloud Agent Merge previously fixed failed Actions workflows and resolved merge conflicts. It can now also address:

- Reviews from Copilot code review.
- Reviews from human reviewers.
- Code scanning alerts from GitHub Advanced Security.

When enabling Agent Merge, you choose which issue types Copilot handles. When one occurs, Copilot starts work in a cloud development environment, posts an update to the pull request timeline, and shows progress in the merge box.

## Automatic enablement with policies

Pull request policies can turn on Agent Merge and set which issues Copilot addresses, so developers don't have to click "Watch and fix" on every pull request. Repository administrators can enable it for every eligible pull request in a repository. Organization owners can apply one policy across multiple repositories, selecting them by name or properties, similar to rulesets.

## Billing and availability

Usage is billed to the user who opened the pull request. Pull requests opened by users without Copilot licenses, including bots, are not automatically enrolled. Agent Merge in the cloud is available on all paid Copilot plans. To start, click "Watch and fix" in the merge box, or enable it for all your pull requests in user settings.
