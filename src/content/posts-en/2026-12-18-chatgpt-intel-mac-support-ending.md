---
title: "OpenAI to end Intel Mac support for ChatGPT and Codex on January 15, 2027"
description: "The change covers the ChatGPT desktop app, Codex CLI and Codex IDE extension. Existing installations will not be disabled and ChatGPT on the web still works. Some Apple silicon users may need to install the native version."
pubDate: 2026-12-18
category: chatgpt
type: news
tags: [ChatGPT, Codex, macOS, End of Support]
source: https://help.openai.com/articles/20001756
draft: false
importance: medium
---

OpenAI will end official support for Intel-based Macs on January 15, 2027.

**What is affected**

- The ChatGPT desktop app
- The Codex CLI, including `codex exec`
- The Codex IDE extension

Macs managed by organizations, including Enterprise and Edu, are covered too.

**What it means**

- OpenAI says it does not plan to disable existing installations.
- Staying on a supported version on macOS requires a Mac with Apple silicon.
- Regular chats remain available in ChatGPT on the web.

**What to check**

- An Apple silicon Mac may still be running the Intel version. In Finder, open Get Info for the app; if Kind says Intel, install the Apple silicon version.
- If you run `codex exec` in automated jobs, check which machine runs them and move them to an Apple silicon Mac or a compatible Linux runner.
