---
title: "Moonshot releases Kimi K3.2 Flash, its first Flash model, with 1M context at $0.30 in and $1.20 out per million tokens"
description: "The smaller, faster Kimi model takes image and video input and is live on Kimi.com, the Kimi app, Kimi Work and Kimi Code. API access and open weights are planned but not yet available."
pubDate: 2026-12-22
category: kimi
type: news
tags: [Kimi, Moonshot AI, K3.2 Flash, Model release]
source: https://www.kimi.com/en/blog/kimi-k3-2-flash
draft: false
importance: high
---

Moonshot AI introduced Kimi K3.2 Flash, its first Flash model: a smaller model built for speed and low cost. Kimi's blog lists it under December 22, 2026.

## Details

- **Context and inputs:** 1M-token context window with native image and video input.
- **Suggested uses:** High-volume document processing, extraction and classification, real-time assistants, browser use, and work as a subagent for K3.1 Pro.
- **Hardware:** Adapted for Huawei Ascend 950DT and T-Head Zhenwu M890 chips. Moonshot claims no loss in model quality.

## Announced API pricing (per million tokens)

| Item | Price |
|---|---|
| Input | $0.30 |
| Cached input | $0.006 |
| Output | $1.20 |
| Cache write, 5 minutes | $0.30 |
| Cache write, 1 hour | $0.60 |

## Availability

- **Now:** Kimi.com, the Kimi app, Kimi Work, and Kimi Code through `/model`. The app rollout may take up to 12 hours.
- **Later:** API access is due in the coming weeks. Open weights are planned, with no date given.

## Limits Moonshot points out

- K3.1 Pro is still stronger on demanding tasks, and a gap remains to other frontier models.
- Answers can run far longer than requested, so specify the length or format.
- It tends to overthink at Max effort. Moonshot recommends Low or High for everyday use.
- It may explore files outside a task's scope. Set boundaries in the prompt or `AGENTS.md`, and use sandboxing or approval controls.

Benchmark results appear only in a chart, so no scores are quoted here. The parameter count, API model ID and weight license are undisclosed in the post.
