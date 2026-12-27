---
title: "Kiro IDE 1.7.76 and CLI 3.14.0 add an auto-compaction threshold and kmux layout control"
description: "The IDE's Approve for me prompts less often and explains blocks, and a new setting controls automatic compaction. The CLI can arrange kmux tabs and panes by request or with kiro-cli kmux commands."
pubDate: 2026-12-22
category: kiro
type: news
tags: [Kiro, Kiro IDE, Kiro CLI, kmux, Release]
source: https://kiro.dev/changelog/
draft: false
importance: low
---

Kiro shipped two releases on December 22.

**Kiro IDE 1.7.76**

- Approve for me prompts less often and explains the reason when it blocks an action the agent would retry.
- The new `kiroAgent.compaction.autoCompactionThreshold` setting controls when conversations compact automatically.

**Kiro CLI 3.14.0**

- You can ask Kiro to arrange kmux tabs and panes, or script changes with `kiro-cli kmux` commands such as `layout`, `show` and `tab new`.
- Kiro asks before one session messages another local session.
- On Windows, kmux runs only when your Kiro home is private to you.
- Adds kmux mouse and keyboard shortcuts, faster terminal UI startup and a December Christmas theme.
