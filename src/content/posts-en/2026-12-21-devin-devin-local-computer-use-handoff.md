---
title: "Devin desktop app v3.18.2 adds computer use for Devin Local and Windows Remote SSH"
description: "Devin Local sessions can now control apps on macOS, Windows and Linux, and Remote SSH opens Windows hosts running OpenSSH in Editor mode. The release also adds a start-at-login setting and Implement in Cloud for local plans."
pubDate: 2026-12-21
category: devin
type: news
tags: [Devin, Devin Local, Computer Use, Remote SSH]
source: https://docs.devin.ai/desktop/changelog
draft: false
importance: medium
---

The Devin desktop changelog lists v3.18.2, dated December 21, 2026.

**New**

- Devin Local sessions can use computer use to control applications on macOS, Windows and Linux.
- Remote SSH can open Windows hosts that run the OpenSSH server, in Editor mode.
- A "Start Devin at login" setting is available on macOS and Linux, in onboarding and in Settings > General.
- `/handoff` offers to push your branch when the cloud session cannot get all your local work from the diff.
- A plan written by Devin Local can be sent to Devin Cloud with "Implement in Cloud".
- Smaller additions: "New tab to the right" in the tab context menu, copy or save Mermaid diagrams and images from chat via right-click, `Cmd/Ctrl+B` to bold selected text in the composer, and retrying a failed Devin Local plugin install from the session menu.

**Fixed (selection)**

- Devin Cloud terminals keep their shell after a connection drop.
- Several Devin Local issues, including "Request payload is too large" errors, Stop being ignored and a missing `rg` command.
- Faster window tab switching, and keys and clicks no longer act on hidden tabs.
- A macOS window crash during bursts of Devin Local activity.
