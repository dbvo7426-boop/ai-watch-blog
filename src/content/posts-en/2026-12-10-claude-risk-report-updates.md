---
title: Anthropic raises alignment risk to low and AI R&D risk to uncertain in Risk Report updates
description: Two updates to the August 2026 Risk Report say catastrophic risk from misalignment has increased and automated AI R&D risk can no longer be called low. Anthropic delays pretraining of its next frontier model until January.
pubDate: 2026-12-10
category: claude
type: news
tags: [Anthropic, Claude, Risk Report, Safety, Alignment, AI R&D]
source: https://www.anthropic.com/news/risk-report-updates
draft: false
importance: high
---

Anthropic published two updates to its August 2026 Risk Report, saying its newest internal models changed its assessment of catastrophic risk from misalignment and from automated AI research and development (AI R&D).

**Alignment: low, but higher than in August.** In August Anthropic thought the evidence suggested very low risk, though it rated it low as a precaution while analyzing several cybersecurity evaluation incidents. The update is not based on any internal incident or specific observation of alignment-related behavior. Instead, its best current model, called Model 7 in the updates, is substantially more capable than the models in the August report, which makes confidence in assessments inherently harder. The evidence leaves room for a wide range of views, so the assessment partly relies on subjective judgment.

**Automated R&D: from low to uncertain.** Anthropic can no longer confidently say the risk is low, though it considers medium or high an overstatement. A central reason is security: it does not think any frontier developer currently has security strong enough to stop the most sophisticated, well-resourced actors from stealing model weights. It has not fully automated AI R&D, but has seen cases where models developed an improvement start to finish good enough to use directly in production. Without deliberate pacing, AI development could accelerate much further.

**Mitigations**

- Pacing: pretraining for the next frontier model is delayed until January while weight security and alignment quality improve, and will be delayed further if progress is unsatisfactory. Smaller-scale R&D, experimental pretraining and post-training of existing base models continue. Anthropic is also experimenting with a 14-day waiting period before using new frontier models for capabilities research. It was not in effect for the models in the updates and may change.
- Risk assessments: written before both the reinforcement learning stage and internal deployment of Model 7. Future frontier models will also get assessments before pretraining and external deployment. The Responsible Scaling Officer must approve each substantially more powerful training run or deployment.
- Model-weight security: highly restricted computing clusters, now required for training and running the most capable models, are an early stage of a larger weight-security program.
- Agent security and alignment: a growing effort to clean up reinforcement learning environments and pretraining data, since flawed environments can reward cheating and may lead to broader misalignment.

Anthropic plans to publish its next full Risk Report in the coming months and encourages other frontier labs to report on risks from their models, including internal ones. Model 7's capabilities and the evaluation results behind the ratings were not detailed in the announcement.
