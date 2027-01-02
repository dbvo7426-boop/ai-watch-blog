---
title: "SpaceXSI, formerly xAI, launches Grok 5 in beta with API pricing cut in half"
description: "The new flagship targets coding, engineering and knowledge work. The beta is by application, with API pricing of $1 per million input tokens and $3 per million output. It places near the top on CodeBench in the company's own table but trails Claude Opus 5.6 and GPT-6.3 Astra on the overall index."
pubDate: 2026-12-31
category: grok
type: news
tags: [Grok, Grok 5, xAI, Beta, API]
source: https://x.ai/news/grok-5
draft: false
importance: high
---

SpaceX Super Intelligence (SpaceXSI, formerly xAI), the developer of Grok, has released its new flagship model, Grok 5, in beta. It is aimed mainly at coding, engineering and professional knowledge work.

## Access and pricing

- **Who can use it**: the beta is by application. The API documentation describes it as limited to selected enterprise teams during the beta
- **API model name**: `grok-5-beta`
- **Input and output**: text and image input, text output
- **Context**: 576,000 tokens, input and output combined. A 1M-token context is planned after the beta at three times the standard price
- **Reasoning effort**: low, medium, high and max, with medium as the default

| Per million tokens | List price | During the beta |
|---|---|---|
| Input | $2.00 | $1.00 |
| Cached input | $0.20 | $0.10 |
| Output | $6.00 | $3.00 |

Once a prompt reaches 256,000 tokens, double rates apply to the whole request.

## Performance

These are selected rows from the comparison table SpaceXSI published. All figures are as reported by the company.

| Benchmark | Grok 5 Beta | Grok 4.7 | Claude Opus 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
|---|---|---|---|---|---|
| AA Intelligence Index v5.1.1 | 60 | 34 | 65 | 61 | 59 |
| CodeBench 4.1 | 67.5% | 48.6% | 63.9% | 67.7% | 65.4% |
| Terminal-Bench 4.1 | 67.7% | 25.3% | 73.7% | 66.2% | 65.2% |
| TeslaBench | 85.3% | 68.9% | 82.7% | 82.0% | 81.0% |
| HLE-Diamond | 60.2% | 23.2% | 75.9% | 73.9% | 71.3% |

The gains over Grok 4.7 are large, and its TeslaBench score is the highest in the table, though that benchmark is built around the work of Tesla's own engineers. On HLE-Diamond, which tests hard reasoning questions, it falls short of the latest models from other companies.

On cost, the company says a CodeBench 4.1 task averaged $4.27 with Grok 5 Beta and $15.62 with Claude Opus 5.6.

## Design and safety

- **Scale**: a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens
- **Training**: 11 days on 220,000 NVIDIA GPUs
- **Safety**: pre-release testing covered biological risk, cybersecurity, child safety and self-harm, with independent external evaluators for some high-risk domains. More detail is promised in an upcoming model card

No end date for the beta or general availability date has been announced. The API documentation still recommends Grok 4.7 for teams without beta access.
