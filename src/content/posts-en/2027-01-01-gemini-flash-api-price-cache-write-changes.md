---
title: "Gemini API Flash prices double as discounts end, and Gemini 4 cache writes become paid on January 12"
description: "Introductory pricing for Gemini 3.8 Flash and others ended on December 31, taking input from $0.75 to $1.50 per million tokens. From January 12, cache writes on all Gemini 4 models will cost 1.25 times the input rate."
pubDate: 2027-01-01
category: gemini
type: news
tags: [Gemini, Gemini API, Pricing, Developers]
source: https://ai.google.dev/gemini-api/docs/pricing
draft: false
importance: medium
---

Introductory pricing for Flash models on the Gemini API ended on December 31, 2026, and regular pricing took effect on January 1, 2027. Caching charges for Gemini 4 will also change on January 12.

## From January 1: regular pricing for Flash models

The standard rates for Gemini 3.8 Flash and Gemini 3.6 Flash are below. The same change was announced for Gemini 3.7 Flash when it launched in August.

| Per million tokens | Through December 31 | From January 1 |
|---|---|---|
| Input | $0.75 | $1.50 |
| Output | $3.75 | $7.50 |
| Cached input | $0.075 | $0.15 |

The speech models Gemini 3.8 Flash TTS and Gemini 3.8 Flash-Lite TTS have doubled as well. Audio output per million tokens goes from $9 to $18 for 3.8 Flash TTS and from $6 to $12 for 3.8 Flash-Lite TTS.

## From January 12: paid cache writes on Gemini 4

Prompt caching, which lowers the cost of sending the same opening content repeatedly, will work differently on all Gemini 4 models.

- **Writes**: free of surcharge today. After the change, tokens written to the cache cost 1.25 times the input rate
- **Reads**: still discounted by 95%
- **Lifetime**: cached content stays eligible for the discount for at least 5 minutes
- **Not affected**: Gemini 3 and earlier models, and the Batch API

## What to check

Caching is on by default, so write charges will apply from January 12 unless you act. Workloads that reuse the same context, such as chats and agents, keep the benefit of the 95% discount. Workloads that send different content once each time will cost more.

To stop writes, set `cache_control` on the request with `mode` set to `off`. You can add it ahead of time, and it takes effect on January 12. On the Interactions API the setting does not carry over between turns, so it has to be sent every time. Batch API requests that include it return an error.
