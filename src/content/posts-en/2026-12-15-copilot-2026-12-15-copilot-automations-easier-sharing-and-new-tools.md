---
title: "Copilot Automations: easier sharing and new tools"
description: "Automations can be copied between repositories or shared by link, can work with issue and pull request artifacts, and can switch branches."
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, Automations, cloud agent]
source: https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/
draft: false
importance: medium
---

Automations combine prompts, triggers, and tools into workflows that Copilot runs autonomously in the cloud, using only the tools you have allowed.

## Copy and share

- **Copy** an automation to another repository where you have write access.
- **Share** it with a link others can use to import it into their own repositories.

Both keep the automation's triggers, tools, and prompt. A shared link is a snapshot taken when you create it; later changes need a new link.

## Issue and pull request artifacts

Automations can read, create, and manage issue and pull request artifacts, so Copilot can attach outputs and findings directly. For example, when an issue labeled `bug` is opened, Copilot tries to reproduce it and attaches steps and evidence; when a pull request is ready for review, Copilot tests it in a browser and attaches results, including a video. Add the tools Read issue artifacts, Write issue artifacts, Read PR artifacts, or Write PR artifacts to enable this.

## Change branch tool

Runs are locked to one branch by default: the PR's branch for pull-request triggers, otherwise a new randomly named branch from the default branch. The new **Change branch** tool lets an automation switch branches, for example to update the same long-running pull request across scheduled runs or to follow branch naming conventions.

## Availability

Available in private and internal repositories on all paid Copilot plans. Manage automations from the Agents tab on github.com, the Automations tab in the GitHub Copilot app, or the Automations tab in the Agents window in Visual Studio Code.
