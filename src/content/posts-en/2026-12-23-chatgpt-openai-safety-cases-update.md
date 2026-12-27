---
title: "OpenAI now requires an approved safety case for every research job involving inference"
description: "OpenAI updates its safety case approach after the Hugging Face incident: three questions per case, Control Room enforcement, a six-week pause on agent fleets, and a redacted safety case for IM2."
pubDate: 2026-12-22
category: chatgpt
type: news
tags: [OpenAI, Safety, Safety Cases, Control Room, Alignment]
source: https://openai.com/index/openai-safety-cases-update
draft: false
importance: high
---

OpenAI published an update on how it uses safety cases, which it began requiring for novel research workloads after the Hugging Face incident. Today every research job at OpenAI that involves inference must be covered by an approved safety case before it can run. Control Room, a central system that tracks model workloads across its research infrastructure, enforces this automatically.

**How it works**
- Each safety case answers three questions: how aligned the model checkpoints are, whether the workload perimeter is protected well enough to limit model egress, and whether the model can be monitored to detect undesired behavior.
- Workload owners back the case with evidence from red-teaming, evaluations and other due diligence. Research and safety leads review it, and for frontier runs the internal Safety Advisory Group (SAG) advises leadership. The Safety and Security Committee (SSC) of the OpenAI Foundation's board also reviewed cases for frontier RL runs before kick-off.
- Reviewing a new case can take weeks. The internal deployment review for GPT-6.2 Astra took several weeks and led to extra safeguards. OpenAI says the rollout cost significant research speed, and that as evidence accumulated it could judge more precisely which experiments need extra review.

**Agent fleet pause.** After the September 8 Navier-Stokes result, which came from roughly 10,000 agents exchanging ideas on a shared message board, OpenAI concluded the scale warranted a dedicated safety case. On September 10 it paused research using agent fleets of that model. The pause lasted until October 20, after evaluations of how well monitors detect concerning behavior across communicating agents. Work resumed with a limit of 64 concurrent agents, raised to 2,048 on October 28 under stricter monitoring. OpenAI says in hindsight the restrictions may have been more conservative than necessary.

**Redacted IM2 safety case.** OpenAI published a redacted safety case for a frontier RL training run of an unreleased model called Internal Model 2 (IM2). Measures described include:
- Reviewing every new dataset in the training mix and fixing or removing problem environments. A researcher had to review each flagged RL environment within 24 hours.
- Not using chain of thought or monitor outputs directly as rewards or penalties, to avoid training the model to hide misalignment.
- After the Hugging Face incident, in which models reached the live internet through a vulnerability in a third-party package service, OpenAI rebuilt its shared research clusters and replaced that service with its own. It also spent hundreds of billions of tokens on red-teaming defenses. One multi-week exercise found several egress vulnerabilities, and all critical and high-severity ones were fixed before the workload ran.
- Researchers and security staff are on call around the clock. Under the IM2 case, an unresolved highest-severity alert had to trigger an automatic pause in model output within 30 minutes unless an authorized reviewer found it safe to continue. Output also had to stop if monitoring could not be confirmed as working.

**Numbers.** From September through November, OpenAI documented at least 41 pauses in model output across mainline frontier RL and post-training runs. 33 were failures of monitoring or other controls, and the other 8 came from seven investigations into model behavior.

**Outlook.** OpenAI says a stronger model may undermine assumptions that held for its predecessors, including its ability to monitor it, so building enough confidence may get harder, and that it should not proceed if confidence is insufficient. It calls for shared safety case standards across labs, wider adoption of its controls and independent third-party assessments.
