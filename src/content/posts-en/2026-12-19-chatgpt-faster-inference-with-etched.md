---
title: "OpenAI models wrote an inference kernel for Etched's new chip, reaching 97% of roofline in 28 hours"
description: "In a joint effort with Etched, OpenAI models developed and tuned inference kernels for an architecture absent from their training data, raising Kimi K3 prefill throughput 14.2% and DeepSeek-V3.1 decode speed by up to 116%."
pubDate: 2026-12-19
category: chatgpt
type: news
tags: [OpenAI, Etched, Inference, Kernels, Hardware]
source: https://openai.com/index/faster-inference-with-etched
draft: false
importance: medium
---

OpenAI and Etched showed that OpenAI's models can develop and optimize inference software for new silicon in hours, a task that normally needs deep hardware knowledge and slow kernel engineering. Etched's architecture and programming environment were not in the models' training data. The models worked from documentation of Etched's programming model and architecture.

**Results**
- **Kimi-K3 Gated MLA kernel:** the models produced a numerically accurate kernel and optimized it to 97% of roofline in 28 hours. Roofline is the performance ceiling set by the hardware's compute and memory-bandwidth limits. Cosine similarity was above 0.999.
- **Kimi-K3-2.8T prefill:** starting from an implementation already tuned by expert kernel engineers and AI agents, the models raised prefill throughput per chip by 14.2% in 30 hours, with cosine similarity above 0.999.
- **DeepSeek-V3.1 671B decode:** speed improved at three concurrency levels, by 27% at C=1, 49% at C=16 and 116% at C=256, each with KL divergence at or below 0.015.
- **Kimi KDA Decode kernel:** at concurrency 8, performance rose 21.25% over the engineer-optimized baseline.

OpenAI says the work shows the models applying optimization techniques to hardware outside their training data, using measured feedback to learn which changes help. It presents this as early evidence that models can generalize across heterogeneous compute platforms, and says they can build software for newly supported models much faster than engineers alone, in hours or days rather than weeks or months.

**What is not disclosed.** The post does not give absolute throughput figures, the baseline hardware or model versions beyond those named, or any commercial terms. OpenAI says it plans to keep working with Etched on its first-generation system as the company scales into mass production.
