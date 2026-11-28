---
title: "Perplexity adds Multiagent to Computer, teammates on mobile, a Chrome extension and three new APIs"
description: "The November 24 changelog covers a Multiagent effort level with up to 16 agents on different frontier models, voice teammates on mobile and CarPlay, a Chromium extension, and the Orchestrator, Context and Monitor APIs."
pubDate: 2026-11-24
category: perplexity
type: news
tags: [Perplexity, Computer, Multiagent, Chrome extension, API]
source: https://www.perplexity.ai/changelog/multiagent-teammates-on-mobile-and-chrome-extension
draft: false
importance: high
---

Perplexity's changelog entry dated November 24, 2026 lists 16 updates across Computer, Teammates, apps, models and APIs. The main ones are below.

## Multiagent in Computer and Teammates

- A new effort level above Ultra. A lead agent splits a large task across up to 16 agents running on different frontier models. They share findings, check each other's work and return one combined deliverable.
- Available to Perplexity Max and Enterprise Max subscribers on web, iOS, Android and Mac. Enterprise admins can set Multiagent as a role's maximum effort level.
- An agent panel shows what each agent is working on during a run.

## Teammates, Cloud Desktop and Chrome

- **Mobile and voice:** teammates can be called from iOS, Android and CarPlay, or managed in the Mac app. Users can assign work, check progress and change priorities mid-task. Available on Perplexity Max, and in beta for some Enterprise members.
- **Cloud Desktop:** users can watch Computer and teammates work live and use "Take control" for sign-ins or two-factor codes. Logins can be saved to an encrypted vault with approval.
- **Chrome extension:** works in Chrome, Edge, Brave and other Chromium browsers, using sites the user is already signed in to. Site permissions are under Settings, Browser use.
- **Brain skills:** Brain creates and refines personal skills from past Computer sessions. They are on by default for eligible US Max subscribers and can be edited, deleted or switched off.

## Models and connectors

- New models: GPT-6.2 Astra and GPT-6.2 Sol (OpenAI), Gemini 4 Carbon and Gemini 4 Neon (Google), and Claude Fable 5.2 (Anthropic). In Computer, GPT-6.2 Sol powers the default Light effort and GPT-6.2 Astra powers High.
- A TradingView connector in Computer covers market data and Pine Script writing and backtesting.
- Citations to financial figures now open the source filing at the highlighted line item.

## APIs

- **Orchestrator API:** one API for 45+ proprietary and open-weight models, with unified billing, OpenAI and Anthropic SDK compatibility, and automatic failover. Task-based routing (`perplexity/auto`) is in preview.
- **Context API:** extracts content from up to 10 URLs per request at $1 per 1,000 successful URLs, with optional yes/no scoring per page.
- **Monitor API:** tracks topics or up to 10 URLs on a schedule, starting at $1 per 1,000 scheduled runs or fetched URLs.
- **Agent API connectors:** GitHub, Slack, Google Drive, Datadog, Linear, Notion and remote MCP servers.
- **Decider v1.3:** open-weight models `pplx-decider-v1.3` and `pplx-decider-flash-v1.3` under the Apache license, on Hugging Face and OpenRouter.

Pricing for Multiagent itself and usage limits are undisclosed in the entry.
