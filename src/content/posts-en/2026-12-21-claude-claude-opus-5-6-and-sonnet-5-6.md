---
title: "Anthropic releases Claude Opus 5.6 and Sonnet 5.6, keeping prices at $4/$20 and $2/$10 per million tokens"
description: "Claude Opus 5.6 and Sonnet 5.6 are available on the Claude Platform, AWS, Google Cloud and Microsoft Foundry. Prices are unchanged, thinking is always on, and new safeguards redirect blocked requests to earlier models."
pubDate: 2026-12-21
category: claude
type: news
tags: [Anthropic, Claude Opus 5.6, Claude Sonnet 5.6, API, Safeguards]
source: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
draft: false
importance: high
---

Anthropic released Claude Opus 5.6 (`claude-opus-5-6`) and Claude Sonnet 5.6 (`claude-sonnet-5-6`) on December 21, 2026. Anthropic says it held back Opus 5.6's general release to strengthen safeguards.

**Pricing and availability**
- Opus 5.6: $4 input / $20 output per million tokens. Sonnet 5.6: $2 / $10. Both match their predecessors.
- Opus 5.6 Fast mode: $8 / $40, up to 2.5x speed. It is available on Google Cloud and listed as coming soon to the native Claude Platform. On Google managed, Google Cloud sets the prices.
- Available on the Claude Platform, Amazon Web Services, Google Cloud and Microsoft Foundry. In the Claude apps, both models are on all paid plans, and free users get Sonnet 5.6 by default.
- Opus 5.6 requires 30-day data retention unless the organization is eligible for zero data retention.

**Benchmarks (vendor-reported)**
- Opus 5.6 vs Opus 5.5: FrontierCode 2.0 Main 57.6% (Xhigh) vs 47.3%; Terminal-Bench 4.1 73.0% vs 69.2%; AutomationBench 1.5 63.0% vs 27.0%; RoboDojo Sim 82.2% vs 39.4%; AA Intelligence Index v5.1 65 vs 55.
- Sonnet 5.6 vs Sonnet 5.5: FrontierCode 2.0 Main 52.1% vs 42.2%; Terminal-Bench 4.1 67.9% vs 68.8% (slightly lower); AA Intelligence Index 59 vs 52.
- Anthropic says Opus 5.6 at High effort (61) and Max effort (65) matches GPT-6.3 Astra's best score on the Index at about one-third of the cost.

**API behavior**
- Thinking is always on in both models; requests that try to turn it off return an error. Thinking summaries now arrive after reasoning ends. Sonnet 5.6's default effort is `medium`.
- Code written for 5.5 can break on 5.6, for example if it edits the system prompt, tools or earlier messages mid-conversation. Anthropic points to migration checklists.
- A new stop reason, `schema_enforcement_failed`, applies to models later than Claude 5.5 when structured output or strict tool calls never match the schema.
- Thinking titles (beta) are short status lines for Claude 4 and later models, enabled with `thinking.display: "titles"` and the `thinking-display-titles-2026-12-01` beta header.
- The Admin API adds Claude Academy enrollments for Enterprise organizations (`read:academy` scope; not available with HIPAA readiness).

**Safeguards**
Classifiers redirect blocked requests to an earlier model and notify the user; developers can enable this fallback through the API. Biology requests go to Opus 5 or Sonnet 5.5 (trigger rate under 0.5%), cryptography and advanced math to Opus 5.5 or Sonnet 5.5 (under 0.1%), and LLM pretraining research to Opus 5.5 for Opus only (under 0.1%). Harmful images are blocked without redirect. Anthropic says Opus 5.6 meets the CB-2 threshold of its Responsible Scaling Policy without safeguards. Sonnet 5.6 does not, but gets the biology safeguards for the first time.

**Apps**
Claude Duet and a new Claude 3D Builds artifact type are rolling out, and computer use is available on Pro, Max and Ultra. Through January 3, eligible plans get up to 2x usage.

**What is not disclosed.** Context window, maximum output length, knowledge cutoff and model size are not stated on the announcement page. Benchmark and early-tester figures are vendor-reported and not independently verified.
