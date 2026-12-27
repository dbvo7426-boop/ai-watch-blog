---
title: "Perplexity Search API adds image and video search endpoints, and the Orchestrator API gains Seedance 2.6"
description: "POST /v1/search/images and /v1/search/videos return up to 10 ranked hits per query at the price of one Search request. Seedance 2.6 costs $0.2528 per second at 720p. Gemini models get a flex tier at 0.5x token rates."
pubDate: 2026-12-23
category: perplexity
type: news
tags: [Perplexity, Search API, Orchestrator API, Seedance, API]
source: https://docs.perplexity.ai/docs/resources/changelog
draft: false
importance: medium
---

Perplexity's API changelog for December 23 lists several changes.

**Image and video search**

- Two new Search API endpoints, `POST /v1/search/images` and `POST /v1/search/videos`, return ranked results rather than generated answers.
- Each returns up to 10 hits per query, bills as one standard Search request and allows 5 requests per second.
- The Python and TypeScript SDKs have no methods for them yet, so they must be called as plain HTTP.

**Models and limits**

- `bytedance/seedance-2-6` is available for video generation on the Orchestrator API. It requires usage Tier 1 or higher and costs $0.2528 per second at 720p and $0.622 per second at 1080p. `bytedance/seedance-2-5` is unchanged.
- Setting `service_tier` to `flex` on Google Gemini models bills at 0.5x the listed token rates. Flex requests can be slower and can return HTTP 429 when the model is overloaded. The `priority` tier does not apply to Gemini.
- `perplexity/deepseek-v4.1-flash` and `perplexity/glm-5.3-flash` no longer use the 1M-tokens-per-minute and 5M-tokens-per-hour caps. They use the tier's limits, starting at 5M tokens per minute and 300M per hour at Tier 0. On the Agent API this applies to `perplexity/glm-5.3-flash`.
- `perplexity/deepseek-v4.1-flash-1214` on the Orchestrator API now has a 1,048,576-token context window, up from 262,144.
- `thinking.display` on `POST /orchestrator/v1/messages` now accepts `updates` alongside `summarized` and `omitted`. Other values return HTTP 400.
