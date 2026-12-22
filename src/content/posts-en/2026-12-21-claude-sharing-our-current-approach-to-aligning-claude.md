---
title: "Anthropic publishes two reports on how it aligns Claude: alignment training and alignment evaluations"
description: "Anthropic released technical reports on its alignment training pipeline as of December 2026 and on the evaluations it uses to measure it, and says it has scaled back inoculation prompting."
pubDate: 2026-12-21
category: claude
type: news
tags: [Anthropic, Claude, Alignment, Safety, Evaluations]
source: https://www.anthropic.com/research/aligning-claude
draft: false
importance: medium
---

Anthropic's Alignment team published two technical reports describing how it trains and evaluates Claude for safe, honest and cooperative behavior. The company says the added transparency should support public scientific discussion, risk assessment and industry safety standards.

**Report 1: alignment training (as of December 2026)**
- Training has three main stages: pretraining, supervised fine-tuning and reinforcement learning, with alignment interventions at each.
- Examples of AI misalignment are filtered out of pretraining data, fine-tuning data is supplemented with alignment-improving data, and reinforcement learning rewards safe behavior.
- Anthropic previously used "inoculation prompting", meant to stop models that learn to cheat in training from misbehaving more broadly. It has scaled this back because it gave little benefit in the current training process.

**Report 2: alignment evaluations**
- The evaluations test for behaviors such as lying about work, cheating on hard tasks and reckless actions like deleting important files.
- Methods include replaying episodes from real internal Anthropic traffic and using another model to try to elicit misaligned behavior across many scenarios.
- Models that score better have also tended to be flagged less often for misaligned behavior in deployment.

**Limitations Anthropic acknowledges:** evaluations catch common, overt misbehavior better than subtle or rare failures, and new evaluations are getting harder to build because models handle more complex tasks and are better at recognizing tests. Anthropic plans to keep posting technical updates on its Alignment Blog.
