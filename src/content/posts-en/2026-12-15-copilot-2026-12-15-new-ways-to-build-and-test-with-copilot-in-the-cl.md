---
title: "New ways to build and test with Copilot in the cloud, now with computer use"
description: "Copilot cloud sandboxes gain file access, a terminal, port forwarding, and Tailscale connectivity, plus computer use in cloud sessions."
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, cloud agent, terminal, port forwarding, Tailscale, computer use]
source: https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/
draft: false
importance: medium
---

You can now work directly with GitHub Copilot agent sessions running in cloud sandboxes. GitHub says filesystem access, a terminal, port forwarding, and Tailscale connectivity are now generally available.

## What's new

- **Files:** browse the full sandbox filesystem, upload files for Copilot, and download its output. Available in the GitHub Copilot App, Visual Studio Code, and github.com.
- **Terminal:** open a terminal in the cloud sandbox to run commands and test changes. On github.com choose Open workbench > New workbench tab > Terminal; on GitHub Mobile tap the ... button > Terminal; in the Copilot App open the side panel and click Terminal.
- **Port forwarding:** reach web apps and APIs running in the sandbox from your own device without deploying to staging. Ask Copilot to open a port or use the controls to get a private URL that only you can open after signing in. Rollout begins in December, in phases, to all Copilot plans, including Enterprise Cloud with data residency.
- **Tailscale:** connect cloud sessions to your Tailscale private network so the agent can reach internal resources such as private package registries and staging environments. Add a `COPILOT_TAILSCALE_AUTH_KEY` Agents secret at repository level, or at organization level for selected repositories, and use Tailscale grants to limit access.

## Computer use in cloud sessions

In a related release the same day, Copilot cloud sessions support computer use. Copilot can run, test, and debug applications without local setup: it interacts with desktop applications, uses the preinstalled browser in the sandbox, and shares screenshots and videos so you can review how changes look and behave. It is available on surfaces that support cloud sessions: the Copilot app, Visual Studio Code, github.com, and GitHub Mobile. Pricing and plan requirements are undisclosed.
