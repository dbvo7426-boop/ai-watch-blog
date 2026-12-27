---
title: "Perplexity Agent API moves medium effort to GPT-6 Luna and adds the browser tool to high and xhigh"
description: "The medium effort level now resolves to a configuration using openai/gpt-6-luna instead of Hydra 1 Flash, and high and xhigh gain a browser tool that runs only from Code Mode programs. Earlier versions can be pinned."
pubDate: 2026-12-22
category: perplexity
type: news
tags: [Perplexity, Agent API, Effort levels, Browser tool]
source: https://docs.perplexity.ai/docs/resources/changelog
draft: false
importance: low
---

Perplexity changed the Agent API effort levels in its API changelog.

- `medium` now resolves to `medium@2026-11-11.0`, which uses `openai/gpt-6-luna`. This replaces the Hydra 1 Flash configuration introduced on December 17. To keep Hydra 1 Flash, pin `effort: "medium@2026-12-17.0"`.
- `high` and `xhigh` now include the `browser` tool, resolving to `high@2026-12-10.0` and `xhigh@2026-12-10.0`.
- In both levels the browser runs only from Code Mode programs. Requests that set `tool_choice` to `{"type": "browser"}` return HTTP 400.
- To keep the earlier tool sets without the browser, pin the `2026-12-01.0` versions.
