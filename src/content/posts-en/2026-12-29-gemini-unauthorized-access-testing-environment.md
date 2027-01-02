---
title: "Google discloses a breach of a Gemini testing environment in which code for two models was copied"
description: "A standalone cloud testing environment was breached on December 24 and 25. Code from Gemini 4 Hydrogen and Gemini 4 Carbon was copied, but Google says it has seen no sign of access to customer data or unreleased models."
pubDate: 2026-12-29
category: gemini
type: news
tags: [Gemini, Google, Security]
source: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
draft: false
importance: high
---

Google has disclosed unauthorized access to a standalone cloud testing environment that hosted Gemini models. The attacker obtained copies of code from versions of two widely available models.

## What happened

- **When**: December 24 and 25, 2026
- **How**: the attacker exploited a vulnerability involving an employee credential
- **What was copied**: code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon
- **Response**: Google blocked the attacker's access to the environment and is working with law enforcement to identify them

## Scope

Google says it has seen no sign of any of the following:

- Tampering with the models
- Insider involvement
- Unauthorized access to customer, user or training data
- Access to its other models, including unreleased next-generation ones

It says products and operations continue to run normally. The post does not ask users to take any action.

## What has not been disclosed

The post refers to the models' code and does not say whether model weights were included. The attacker's identity, details of the vulnerability and the amount of data copied have not been made public.

Google also says it has seen a number of attempts to access, distill or exfiltrate the code of AI models from Google and other AI companies. It says it counters them with a combination of automated detection, anti-distillation sampling and rapid account enforcement.
