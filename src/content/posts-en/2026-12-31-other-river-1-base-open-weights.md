---
title: "River AI releases River-1-Base, a 2.66-trillion-parameter open-weight foundation model"
description: "Only 52.8 billion parameters are active per token, and it supports a 1M-token context. River says a team of four built it in about 60 days with training costs of around $7.5 million. It has no instruction tuning and is not a chat model."
pubDate: 2026-12-31
category: other
type: news
tags: [River AI, Open Weights, MoE]
source: https://river.ai/river-1-base
draft: false
importance: medium
---

US-based River AI has published the weights of River-1-Base, a 2.66-trillion-parameter foundation model, on Hugging Face. It was trained with a focus on code, scientific text and long documents.

## Key facts

- **Architecture**: a mixture-of-experts design that uses only 16 of the 1,536 experts in each layer for a given token. About one-fiftieth of the model, or 52.8 billion parameters, is active at a time
- **Context length**: 1M tokens
- **Training data**: 15.42 trillion tokens
- **Hardware**: 2,304 NVIDIA GB300 GPUs
- **Team**: four people over about 60 days
- **Cost**: roughly 1.38 million GPU-hours, which River estimates at about $7.5 million assuming $5.45 per hour

River says the model outperforms others trained with 2 to 10 times more compute. That claim rests on the company's private evaluation set, which measures how accurately a model predicts the continuation of text and code. It does not show how well the model performs in conversation or practical tasks.

## Before using it

- **Not for chat**: this is a base model without instruction tuning, so it continues the text or code it is given. It does not support tool calling, image input or reasoning
- **Needs large-scale hardware**: the weight files total about 5.3 TB
- **License**: the company's own River Open Model License allows copying, modification and redistribution. AI models created or improved with it must include River in their name if released externally. An acceptable use policy also applies

## How to try it

Vercel made the model available on AI Gateway on January 1. The model name is `river/river-1-base`, and it is 50% off through January 8.
