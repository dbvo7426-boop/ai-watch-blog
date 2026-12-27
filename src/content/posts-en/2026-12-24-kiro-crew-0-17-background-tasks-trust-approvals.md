---
title: "Kiro Crew 0.17.0 adds background tasks, timed Trust approvals and a Linux Computer Use driver, with several breaking defaults"
description: "Approval cards show the full command with Reject, Trust and Allow once. Long tool calls can run as stoppable background tasks. Built-in denied-command rules are now off by default and Crew needs its own sign-in."
pubDate: 2026-12-24
category: kiro
type: news
tags: [Kiro, Kiro Crew, Computer Use, Release]
source: https://kiro.dev/changelog/
draft: false
importance: low
---

Kiro released Crew 0.17.0.

**New**

- One approval card shows the full command with Reject, Trust and Allow once. Trust can last 1 hour, today, or the chat.
- A Background tasks list for long tool calls in Kiro Agent chats lets you stop tasks.
- Each chat gets its own browser window.
- Large diffs show in full, more file types can be compared, and Office files open in the browser.
- A built-in Linux driver for Computer Use needs no download.

**Changes to review before upgrading**

- Sign in to Kiro Crew once, because it no longer reads `kiro-cli login`.
- Built-in denied-command rules are off by default.
- YOLO moved to Settings > Security.
- Update overnight is off by default.
- Long commands move to the background by default.
- Crew API replies can span several `output` items.
- Each app grant is limited to 600 requests a minute.
