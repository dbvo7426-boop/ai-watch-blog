---
title: "Kiro Enterprise gets Claude Fable 5.2, GPT 6.2 Astra and GPT 6 Luna in Preview"
description: "Between November 23 and 27, Kiro began rolling out three models in Preview for Kiro Enterprise organizations, each with a 1M-token context window, US-only inference and different credit multipliers."
pubDate: 2026-11-23
category: kiro
type: news
tags: [Kiro, Enterprise, Claude Fable 5.2, GPT 6.2 Astra, GPT 6 Luna]
source: https://kiro.dev/changelog/models/claude-fable-5-2-for-enterprise/
draft: false
importance: medium
---

Kiro added three models in Preview for Kiro Enterprise organizations during the week of November 23, 2026. All have a 1M-token context window, and inference runs only in the US.

## Models

| Date | Model | Credit multiplier |
|---|---|---|
| Nov 23 | Claude Fable 5.2 | 6x |
| Nov 25 | GPT 6.2 Astra | 7.2x (14.4x above 272K tokens) |
| Nov 27 | GPT 6 Luna | 0.2x (0.4x above 272K tokens) |

- **Claude Fable 5.2:** designed for hard technical work, such as large, loosely defined problems across repositories, testing its own work and coordinating subagents on long runs. Organizations with access enable it through model governance. Users may need to restart the IDE or CLI, run `kirocrew restart` for Crew, or refresh Kiro Web. All Fable 5.2 traffic is retained for up to 30 days, unless law requires otherwise, for automated offline abuse detection, and flagged traffic may get human review by AWS.
- **GPT 6.2 Astra:** OpenAI's frontier model for complex multistep work, such as implementing and testing changes in existing codebases. Access is limited during Preview.
- **GPT 6 Luna:** access is also limited during Preview.

## Other Enterprise changes

- Kiro is now in scope of the AWS SOC 2 Type II report (November 25).
- CLI 3.6.0 (November 23) adds `SubagentStop` hooks, saved full hook output and custom instructions for `/compact` summaries.
