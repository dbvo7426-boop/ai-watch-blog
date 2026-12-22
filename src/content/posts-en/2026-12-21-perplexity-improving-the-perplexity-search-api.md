---
title: "Perplexity updates its Search API: pplx fast at $1 per 1,000 requests, new location and snapshot parameters"
description: "Perplexity reports about 130 ms median latency and a 73.3% average across 12 benchmark groups for pplx fast, with the price unchanged. New parameters are latitude, longitude and snapshot_as_of. Figures are Perplexity's own."
pubDate: 2026-12-21
category: perplexity
type: news
tags: [Perplexity, Search API, Latency, Benchmarks]
source: https://www.perplexity.ai/hub/blog/improving-perplexity-search-api
draft: false
importance: high
---

Perplexity published an update to its Search API, calling it its fastest and most accurate web search API yet. The update covers the fast tier, pplx fast, priced at $1 per 1,000 requests, the same as before. All figures below are Perplexity's own.

**Developer-facing changes**

- New request parameters: `latitude` and `longitude` for local queries, and `snapshot_as_of`, a timestamp that limits results to pages stored at or before that date (cutoffs up to 365 days back, backed by 9.06 billion historical snapshots in the Time Machine index).
- Search operators such as `site:`, exact quotes and filters are parsed natively without an LLM rewrite step; filtered p99 latency fell 3x.
- Recency-sensitive queries are routed to a fresh-index ranker. New pages enter the live index in minutes instead of days.
- The Search API also powers the Agent, Decisions and Monitor APIs. Documentation: docs.perplexity.ai/docs/search/overview.

**Quality (vendor-reported)**

- pplx fast averaged 73.3% across 12 benchmark groups, versus 68.4% for Exa Auto, 67.2% for Exa Lite, 63.3% for Parallel Advanced and 61.8% for Parallel Fast.
- Public benchmarks: WANDR 77.5%, FrontierFinance 41.3%, FinSearchComp 73.5%. Third-party: AA-Omniscience 74.8% (Parallel Advanced 74.4%) and Vals Web Search Index 58.2% (Parallel Fast 57.5%).
- Perplexity excluded BrowseComp and DeepSearchQA because of benchmark leakage.

**Latency**

- December 11-17 evaluation: 130 ms median and 160 ms at p95, versus 1,150 ms and 2,720 ms for Exa Auto.
- Production, November 26-December 7: about 110 ms median and 170 ms at p95.
- After migrating to Photon, 99th-percentile latency fell below 250 ms at 1,000 queries per second, from over 800 ms.

**Index and infrastructure**

- The live index grew 12.7x without a price increase. The URL database holds 1.3 trillion URLs; the archive holds 300 billion documents and the served index (Photon) 100 billion.
- Ranking ends with a 250M-parameter FP8 neural reranker; evidence snippets are 70% shorter.
- Python was removed from the live request path and replaced with Rust services. Vector search moved to local NVMe SSDs, cutting vector RAM use 4.6x at the cost of 32% longer index builds.
- Perplexity says weekly merged pull requests in the Search API repository grew 3.5x, with more than half proposed by agents.
