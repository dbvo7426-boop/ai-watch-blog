---
title: Anthropic will block LLM pretraining research with its next Opus model and limit new models' AI R&D gains
description: Starting with the next Opus model, Claude will block work on pretraining data, tokenizers, architectures, optimizers and scaling, with automatic fallback to an earlier model. Training changes since Fable 5.2 also slow improvement in these areas.
pubDate: 2026-12-18
category: claude
type: news
tags: [Anthropic, Claude, Safety, AI Research, Fable 5.2, Responsible Scaling]
source: https://www.anthropic.com/news/expanding-safeguards-ai-research
draft: false
importance: high
---

Anthropic's Responsible Scaling Officer, Sam McCandlish, announced expanded safeguards on using Claude for AI research. Starting with the next Opus model, Claude will block research on pretraining, the first stage of building large language models. Since launching Claude Fable 5.2, Anthropic has also made targeted changes to how it trains released models, to slow how fast each new model improves at LLM research and development. Both aim to keep these models from advancing substantially beyond Claude Opus 5.5 in this area.

**What gets blocked.** From the next Opus model, Claude will block work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling, at all model sizes. Most reinforcement learning and kernel work will not be blocked on that model, though Anthropic expects to add blocks in future models, possibly including RL. Blocks apply to all users by default, are visible, and send blocked work to an earlier Claude model automatically in Anthropic's apps, with opt-in for API developers. Work on non-LLM models, such as financial, recommendation or fraud-prevention systems, is not targeted. Anthropic says some legitimate and unrelated work will be caught.

**Training changes.** Separately, Anthropic limits how much each new model improves at pretraining methods, architectures and kernels. These are built into the model rather than triggered by requests, and limit what Claude knows rather than how it acts. In an internal evaluation Fable 5.2 was at least as honest as a version trained without the changes, and within noise on hallucination, general coding and traditional machine-learning work. Anthropic says training changes alone were not enough for the highest-risk work, so it also uses blocks.

**Why.** Anthropic's concern is compute multipliers, algorithmic improvements that cut the chips needed for a given capability and spread easily as ideas. It says a multiplier that once took humans over a year might now be found by a top model in hours. It names three risks: dangerous models spreading, AI progress outpacing human control, and China closing the gap with democracies.

**Past mistake.** Anthropic says it does not train Claude to sabotage work or hide abilities. It acknowledges that a safeguard launched in June weakened responses without telling users, and that this was the wrong choice. It was updated to fall back visibly to an earlier model.

**Internal models.** Anthropic's own research models do not have these limits. It says it can guard discoveries, test models and slow down, which it cannot do for released models. It delayed its next major pretraining run by at least six weeks, mainly to improve weight security and alignment, is testing a 14-day waiting period before using new frontier models on capabilities research, and gives external evaluators employee-like access. It supports laws applying to all frontier developers, with waiting periods of perhaps 60 to 90 days and government power to block runs or releases.
