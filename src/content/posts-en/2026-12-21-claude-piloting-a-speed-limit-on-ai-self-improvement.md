---
title: "Anthropic reports results of a 14-day pilot delaying use of a new model for capabilities research"
description: "Anthropic's internal pilot paused use of a new frontier model for capabilities research for 14 days. About 0.3% of its compute went to such work, versus about 12% for the previous model, a reduction of roughly 98%."
pubDate: 2026-12-21
category: claude
type: news
tags: [Anthropic, Safety, Recursive Self-Improvement, Policy]
source: https://www.anthropic.com/news/piloting-a-speed-limit
draft: false
importance: medium
---

Anthropic published preliminary results of a pilot it announced on November 30: a 14-day waiting period before a new frontier model can be used for capabilities research, meaning work that advances future models. Safety work stayed allowed. The aim is to slow recursive self-improvement, the loop in which AI speeds up its own development.

**How it ran**
- The model, called Model 8 internally, finished training on December 3, and the waiting period counted from that date. The internal policy took effect December 4.
- Paused work included compute-multiplier research, speeding up training, building capabilities-focused environments and datasets, and directing other models to do such work.
- Staff attested they would not use the model for paused work. A small internal team ruled on unclear cases and answered over 95% of questions within 24 hours. AI agents checked tasks against the policy and searched for violations.
- In most early evaluations Model 8 was no more capable overall than Model 7. It was slightly better at machine learning research and substantially better at writing kernels.

**Preliminary results**
- About 0.3% of Model 8's compute went to capabilities work (95% CI: 0.1% to 1.1%).
- About 12% of Model 7's compute went to such work in its first 14 days (95% CI: 11% to 14%). Anthropic puts the reduction at roughly 98%.
- Violations were generally minor and unintentional, such as one team briefly using the model on a training-environment simulator.

**What is not disclosed.** Only a redacted version of the internal policy is linked. Anthropic does not detail the later testing that led it to treat Model 8 as advancing the frontier, or the compartment-based rules, which it says are still being worked out. A preliminary check found no Model 8 results in training data that should have been excluded, but it may have missed some. The standard for which models trigger a waiting period is described as an open question, and it is unclear whether the planned red-teaming of the policy has happened.
