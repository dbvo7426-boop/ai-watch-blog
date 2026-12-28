---
title: "Tencent releases Hy4.1 flash as open weights, with stronger computer use and office work than Hy4 flash"
description: "The 220B-parameter MoE keeps about 12B active parameters, text and image input and a 1M-token context. Tencent reports 74.9% on OSWorld 2.1, up 6.8 points from Hy4 flash. An INT4 version is also available."
pubDate: 2026-12-24
category: hunyuan
type: news
tags: [Hunyuan, Tencent, Hy4.1, Open Weights, MoE]
source: https://github.com/Tencent-Hunyuan/Hy4.1-flash
draft: false
importance: medium
---

Tencent's Hy team released Hy4.1 flash and Hy4.1 flash-INT4 as open weights on Hugging Face, ModelScope and AtomGit. The repository's commits are dated December 24, 2026; the pages give no explicit release date. It follows Hy4 flash, whose repository was updated on December 21.

## What improved over Hy4 flash

- **Computer use:** 74.9% task success on OSWorld 2.1, up 6.8 points.
- **Office work:** Tencent says it is significantly stronger at editing slides, working with documents and handling spreadsheets.
- **Frontend development:** Tencent says it is much better at turning a single prompt into a working frontend.

## Specs

- **Size:** 220B total parameters, including 64B Engram parameters, with about 12B active per token.
- **Inputs and context:** Text and image input, text output, up to 1,048,576 tokens.
- **Architecture:** 42 layers, sparse and sliding-window attention interleaved at 1:3, and 16 of 512 routed experts plus one shared expert per token.
- **Drafter:** A built-in 0.85B speculative-decoding model, DFly2.1.
- **Reasoning modes:** "high" (default) or "no_think".
- **Serving:** Official vLLM and SGLang images. The published examples use a tensor-parallel size of 8.

## License and caveats

The model uses the Tencent Hy License 1.0. Offering it to third parties as a hosted model service requires a separate written license if worldwide revenue exceeds US$50 million in any 12-month period, or if it is used in a product or service with more than 100 million monthly active users.

The benchmark figures are Tencent's own. Official minimum hardware requirements are undisclosed.
