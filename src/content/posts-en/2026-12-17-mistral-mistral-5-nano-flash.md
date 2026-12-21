---
title: "Mistral releases Mistral 5 Nano and Flash open-weight MoE models in preview"
description: "Nano has 95B total and 7B active parameters; Flash has 422B total and 24B active. Weights are on Hugging Face under a modified MIT license, with API pricing from $0.105 per million input tokens. Context window is undisclosed."
pubDate: 2026-12-17
category: mistral
type: news
tags: [Mistral 5, Open weights, MoE, NVIDIA, Pricing]
source: https://mistral.ai/news/mistral-5/
draft: false
importance: high
---

Mistral published Mistral 5 Nano and Mistral 5 Flash in preview. Both are mixture-of-experts models tagged as text-to-text, multimodal, agentic, reasoning and coding. Mistral built them with NVIDIA on the DSX AI Factory Platform as part of the Nemotron Coalition: pretraining was a joint effort of the Mistral and Nemotron teams, and Mistral handled post-training.

**Models**

- Mistral 5 Nano: 95B total parameters, 7B active. Runs on a single NVIDIA Hopper GPU or via API.
- Mistral 5 Flash: 422B total parameters, 24B active.
- Context window: not stated.

**API pricing (per million tokens)**

| Model | Input | Cached input | Output |
|---|---|---|---|
| Flash | $0.21 | $0.025 | $0.60 |
| Nano | $0.105 | $0.0125 | $0.30 |

**Availability and license**

- Weights on Hugging Face; API on the Mistral platform and OpenRouter; Mistral Vibe for all paid users.
- License: Mistral Ecosystem Open-Weight 5, described as a modified MIT license. Use is free unless you make significant money from the models (model hosters or large companies). Testing and benchmarking are permitted.

**Vendor-reported results**

- Artificial Analysis Intelligence Index: Flash scores 40.4; Nano is about 35.6 (read from a chart). Mistral says the two hold 2 of the top 5 open-weight spots.
- Internal coding eval on 200 held-out PRs: Flash solves 77%, versus 60% for Mistral Large 4 and 6% for Devstral 2. Nano outperforms Large 4 and runs over 15x faster.
- Surge AI blind coding win rates: Flash beats Kimi K3.1 (68%) and DeepSeek V4.1 Flash 1214 (64%).
- Cyber Index: Flash is highest among open models; Nano ties Kimi K3.1, which is 28 times larger.
- Mistral says both models refuse more malicious cyber requests than other frontier open-weight models. Red-teaming and penetration-testing access is limited to vetted partners via a KYC-gated Cyber Program.

These are Mistral's own figures; independent verification is not included in the post.
