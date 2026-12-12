---
title: "Programmatic tool calling in GitHub Copilot"
description: "Copilot can now run a short JavaScript program through a run_program tool instead of returning to the model after each tool call. It is an opt-in public preview."
pubDate: 2026-12-10
category: copilot
type: news
tags: [GitHub Copilot, Copilot CLI, Copilot SDK, Public preview]
source: https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
draft: false
importance: medium
---

GitHub Copilot can now run a short JavaScript program, through a `run_program` tool, instead of returning to the model after every tool call. The program can chain dependent calls, loop over items, filter large outputs, and return only the final result. GitHub says this means fewer model round trips, faster multi-step tasks, less clutter in the context window, and lower token use for predictable workflows.

## Security model

Programs run locally in a restricted JavaScript environment built into the Copilot runtime, with no direct access to your filesystem, network, or shell beyond Copilot's existing tools. Each program and every tool call it makes still goes through your normal permission prompts, hooks, and sandbox settings.

## How to opt in

The feature is off by default during the public preview.

- **Copilot CLI (v1.0.123+):** run `/settings programmaticToolCalling on`, or toggle it under Behavior in `/settings`, then restart.
- **Copilot app (v1.7.0+):** enable Programmatic tool calling under Settings, Experimental. It applies to new sessions.
- **Visual Studio Code (v1.150.0+):** enable `chat.copilot.programmaticToolCalling.enabled`. It applies to new and resumed sessions.
- **Copilot SDK (v2.0.11+):** set `tools.programmaticToolCalling.enabled` to `true` in session options.

## Availability

Public preview on all Copilot plans. On Business and Enterprise, access follows your organization's existing Copilot policies.
