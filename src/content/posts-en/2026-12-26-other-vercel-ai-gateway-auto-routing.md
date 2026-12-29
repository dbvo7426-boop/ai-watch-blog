---
title: "Vercel AI Gateway adds Auto Routing to pick a model by task difficulty"
description: "Setting the model to vercel/auto rates each request across four difficulty tiers and routes it on capability and cost. The public beta has no routing surcharge; you pay token rates for the served model and the decision call."
pubDate: 2026-12-26
category: other
type: news
tags: [Vercel, AI Gateway, Model Routing]
source: https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway
draft: false
importance: medium
---

Vercel has released Auto Routing for AI Gateway in public beta. It chooses a model for each request automatically.

**How it works**

- A decision model, vercel/decision, rates a request as Light, Standard, Advanced or Frontier. It never answers the prompt itself.
- Within a tier, models are ranked by capability first and estimated cache-adjusted price second.
- The lineup is curated from benchmark scores and updates automatically as new models launch.

**Switching mid-conversation**

- While a prompt cache is warm, the conversation stays on the same model and provider. It moves to a more capable model only when the benefit outweighs the cost of losing the cache.
- Users can steer it in plain language, for example by asking for the smartest model.
- Response metadata and logs show which model answered.

**Pricing and limits**

- There is no routing surcharge. You pay standard token rates for the served model and, when it runs, the decision call.
- Bring Your Own Key is not currently supported.
