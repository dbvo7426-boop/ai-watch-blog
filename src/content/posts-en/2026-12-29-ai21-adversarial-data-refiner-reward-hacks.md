---
title: "AI21 introduces Adversarial Data Refiner to find reward hacks before training"
description: "The framework finds and closes grader loopholes without training a model. In AI21's document-drafting test it found one type of hack after 92 rollouts on average, versus about 5,800 with RL training."
pubDate: 2026-12-29
category: ai21
type: news
tags: [AI21 Labs, Reinforcement Learning, Reward Hacking]
source: https://www.ai21.com/blog/find-reward-hacks-before-rl-training/
draft: false
importance: low
---

AI21 Labs has introduced Adversarial Data Refiner (ADR), a framework for finding and fixing loopholes in reinforcement learning graders before training starts.

**The problem**

In reward hacking, a model earns the reward without doing the task. Spotting this after a run, fixing the grader and training again is slow and expensive.

**How it works**

- A Hacker agent searches for ways to pass the grader without doing the work.
- A judge checks whether each passing attempt really skipped the task.
- A Fixer agent changes the grader so that hacks fail and honest answers still pass.
- The loop repeats until a round finds no new hack or a set limit is reached.

**Results reported by AI21**

- On document drafting, one type of hack first appeared after about 5,800 rollouts on average in RL training, against 92 with ADR.
- On the public Terminal Wrench dataset, the judge caught 92% of hacks and flagged no honest runs.

These are the company's own evaluations. AI21 uses ADR to audit customers' environments on its AI21 Platform.
