---
title: "Google releases Gemini Helium, a fast model for coding, subagents and high-volume work"
description: "Gemini Helium matches Gemini Hydrogen's top intelligence score with over 40% fewer output tokens, costs $1.50 per million input and $7.50 per million output tokens, and has a 1 million-token context window."
pubDate: 2026-12-18
category: gemini
type: news
tags: [Google, Gemini, Gemini Helium, Coding, Agents, Pricing]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
importance: high
---

Google introduced Gemini Helium, which it describes as best-in-class intelligence with speed and efficiency for high-volume workloads, parallel subagents and complex everyday tasks.

**Positioning**

- Coding: scoped edits, bug fixes, backend pull requests, UI iteration and codebase investigations, with more targeted changes instead of rewriting surrounding code
- Agentic work: debugging, SQL and API work, and batching tool calls in parallel
- Subagents: research, file lookups and implementation while a larger model such as Gemini Neon plans the harder work
- The default model for the new Gemini agent in the Gemini app
- A minimal thinking level returns for API developers, aimed at latency-sensitive routing and high-volume workloads

**Reported performance (Google's figures)**

- At its default thinking setting it matches Gemini Hydrogen's top intelligence score using over 40% fewer output tokens.
- In live internal coding tests, estimated costs are 20-30% lower at medium thinking and turns finish up to 2x faster at xhigh.
- Arena Code Arena (WebDev): 1,755 versus 1,699 for Hydrogen
- SWE-sweep: 9.1% versus 5.3% (mini-SWE harness, xhigh); 18.9% versus 13.5% (Antigravity CLI harness, parallel subagents)
- Artificial Analysis Intelligence Index v5.1: 55 at xhigh, up from 50
- HLE-Diamond: 64.7% versus 58.8%; Agents' Last Exam: 74.3% versus 67.3%
- GraphWalks (256k-1M tokens): 86.8% versus 58.5%
- Arena Agent Arena Index (xhigh): 1,284 versus 1,265, with 43% less median time and 17% lower median cost per task ($1.25 versus $2.42)
- TrustyWebBench v1.8 (secure code generation): 7.5% versus 1.5%; Zapier AutomationBench v1.5: 52.0%
- Internal developer behavior: unrequested actions cut by more than half, repeat file reads down 54%, cancellations or reverts down 40%

**Safety (Google's figures)**

Successful attacks on Gray Swan's biological red-teaming evaluation fell roughly threefold versus Hydrogen. On Indirect Prompt Injection Benchmark 2.0, 1.3% of attacks succeeded versus 3.7%. Refusals on benign graduate-level science queries were 3.9% versus 6.3%.

**Pricing and context**

$1.50 per million input tokens, $7.50 per million output tokens and a 1 million-token context window.

**Availability**

- Developers: Gemini API, Google AI Studio and Google Antigravity
- Enterprises: Gemini for business (API and agent) and select Google Workspace features for eligible business subscriptions
- Consumers: the Gemini app (free users reach it through auto model selection when it fits the prompt), AI Mode in Google Search for Google AI Pro and Ultra subscribers, and select Workspace features for Pro and Ultra
