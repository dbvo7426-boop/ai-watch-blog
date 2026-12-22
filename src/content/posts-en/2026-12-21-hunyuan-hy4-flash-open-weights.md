---
title: "Tencent Releases Hy4 flash, an Open-Weight 220B MoE With 1M-Token Context"
description: "Tencent's Hy team published Hy4 flash as open weights: a 220B-parameter mixture-of-experts model with about 12B active parameters, text and image input, and a 1M-token context. Benchmarks are Tencent-reported."
pubDate: 2026-12-21
category: hunyuan
type: news
tags: [Hunyuan, Tencent, Hy4, Open Weights, MoE]
source: https://github.com/Tencent-Hunyuan/Hy4-flash
draft: false
importance: medium
---

Tencent's Hy team released Hy4 flash, described as its most cost-effective Hy model to date, as open weights on Hugging Face, ModelScope and AtomGit. The repository shows an update on December 21, 2026; the pages give no explicit release date.

## Details

- **Size:** About 220B total parameters, including 64B Engram parameters, with roughly 12B active per token (11.3B text, 0.43B vision).
- **Inputs and context:** Text and image input, text output, up to 1,048,576 tokens of context.
- **Architecture:** 42 layers with hybrid sparse and sliding-window attention; LatentMoE routing of 16 of 512 routed experts plus one shared expert; N-gram (Engram) embeddings; a vision encoder adapted from SigLIP2; and a built-in 0.85B speculative-decoding drafter, DFly2.
- **Variants:** Hy4 flash, Hy4 flash-FP8 and the pretrained Hy4 flash-base; a GGUF build is also available.
- **Reasoning:** `reasoning_effort` accepts "high" (default, thinking on) or "no_think".
- **Serving:** Official vLLM and SGLang images with an OpenAI-compatible API.
- **License:** Tencent Hy License.
- **Tencent-reported results:** On the internal WorkIndex agent benchmark it scores 42.1 versus 39.7 for Hy4 preview, at about 1/13 of Hy4 preview's cost per task. In a blind test of 259 tasks with 85 internal users, satisfaction was 2.79/4 versus 2.81/4 for Claude Haiku 5.5, at about RMB 0.26 per task. KV cache is claimed at 1/24 of Hy3 and 1/6 of Hy4, with decoding above 150 tokens/s using megakernels, 4-bit quantization and DFly2.

## Notes

All figures are Tencent's own and unverified independently. The license is not an OSI open-source license, so check its terms before commercial use.
