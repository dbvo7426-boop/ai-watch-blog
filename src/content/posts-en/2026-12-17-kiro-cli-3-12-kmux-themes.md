---
title: "Kiro CLI 3.12.0 adds kmux for tabbed and split-pane sessions, plus a /theme command"
description: "kiro-cli kmux organizes local sessions into tabs and split panes with a sidebar for sessions needing attention. /theme offers Default or Classic looks, and custom theme files are supported."
pubDate: 2026-12-17
category: kiro
type: news
tags: [Kiro, Kiro CLI, kmux, Release]
source: https://kiro.dev/changelog/cli/3-12/
draft: false
importance: low
---

Kiro CLI 3.12.0 was released on December 17, 2026.

- kmux: running `kiro-cli kmux` organizes local Kiro CLI sessions into tabs and split panes. A sidebar shows which sessions need attention. Sessions in the same project can read and message each other by default. The project saves its layout, and `kiro-cli kmux --resume` reopens recent work. Pressing Ctrl+Q twice from a chat opens kmux.
- Themes: `/theme` lets you choose the Default or Classic look for the terminal UI and pair it with a color palette. You can also write a theme file with your own colors, or ask Kiro to change the active theme.
- The release also improves MCP servers, Hooks, terminal behavior and file handling; details are not listed on the page.

A patch, 3.12.1, shipped the same day.
