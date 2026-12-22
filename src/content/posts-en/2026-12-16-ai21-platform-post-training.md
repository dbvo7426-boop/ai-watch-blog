---
title: "AI21 announces the AI21 Platform for post-training specialized models"
description: "The AI21 Platform packages the company's post-training stack: customer-specific evaluations, checkpoint tracking with a reward-hacking check, joint tuning of the agent harness and model weights, and delivery of weights and recipe. Access is through direct engagement; pricing is undisclosed."
pubDate: 2026-12-16
category: ai21
type: news
tags: [AI21, Post-training, Fine-tuning, Enterprise]
source: https://www.ai21.com/blog/ai21-post-training-platform/
draft: false
importance: medium
---

AI21 announced the AI21 Platform on December 16, 2026, describing it as a post-training platform built from the stack its research lab developed for customer models. The post names Alice, Deel, Gong and NVIDIA as past customers. Customer teams work in the platform alongside AI21's Forward-Deployed Researchers.

**Capabilities**

- Evaluations built from the customer's own tasks and data. Code evaluators check deterministic requirements; LLM judges must match domain experts' labels and meet a quality threshold before scores count. Training starts only after the customer approves the suite.
- Each checkpoint reports pass@k, failure reasons, per-task results and regressions, and a reward-hacking check flags runs where reward rises while real quality falls.
- AI21 tunes the agent harness together with model weights, using continued pretraining, SFT, DPO and reinforcement learning (GRPO, OPD).
- A playground compares trained model outputs with a frontier model side by side.
- Datasets, evals, harness configs, recipes and checkpoints are versioned; spend, GPU hours and runs are tracked per round.
- After launch, production traffic becomes new eval tasks and platform agents propose new training rounds for customer approval.

**Delivery and access**

- AI21 commits to delivering production-ready specialized AI in weeks. The handoff includes final model weights, the optimized harness config, the eval suite and results, and the training recipe. Models can be served by AI21 or deployed in the customer's environment.
- Offered through direct engagement via the contact-sales page; no self-serve access is described and pricing is not stated.
