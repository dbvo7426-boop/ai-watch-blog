---
title: "Customize GitHub Copilot in the cloud with dotfiles"
description: "Push personal skills, custom agents and custom instructions to your dotfiles repository so they are available in Copilot cloud sessions across clients."
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub Copilot, Copilot Cloud Agent, Dotfiles, Custom Agents, Skills]
source: https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/
draft: false
importance: medium
---

GitHub announced on December 17, 2026 that you can bring your personal skills, custom agents, and custom instructions into Copilot in the cloud by pushing them to your dotfiles repository. They follow you across clients, including github.com and GitHub Mobile.

## Before and after

Previously, customizations in your local `~/.copilot` directory were available only locally, and skills and agents defined in a repository applied only to cloud sessions for that repository, not across your projects.

## How it works

- Copilot in the cloud reads a `.copilot` directory from your dotfiles repository, which can be the same repository you use for Codespaces dotfiles.
- The folder structure matches your local `.copilot` directory.
- Personal skills and custom agents appear in the Installed tab of the Customize page. Custom agents also appear in the agent picker when you start a cloud session on github.com.

## Getting started

1. Create a personal dotfiles repository or use an existing one. The docs page "Personalizing your cloud sessions" has a setup prompt to run in a local Copilot session.
2. In Copilot cloud settings, select your dotfiles repository and enable "Sync your customizations to the cloud."
3. View synced customizations on the Customize page.

## Availability

Available now on github.com and GitHub Enterprise Cloud. Support for GitHub Enterprise Server is planned for version 3.25.
