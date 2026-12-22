---
title: "Claude Opus 5.6 and Claude Sonnet 5.6 are generally available in GitHub Copilot"
description: "Anthropic's newest Opus and Sonnet models are now generally available in GitHub Copilot. Opus 5.6 requires data retention by default and is off by default for most organizations."
pubDate: 2026-12-21
category: copilot
type: news
tags: [GitHub Copilot, Claude Opus 5.6, Claude Sonnet 5.6, Anthropic, GA]
source: https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/
draft: false
importance: high
---

Claude Opus 5.6 and Claude Sonnet 5.6, Anthropic's newest Opus and Sonnet models, are now generally available in GitHub Copilot.

## Early testing results

- **Opus 5.6** targets agentic coding, long-running tasks, and complex knowledge work. It solved more terminal and multistep coding tasks than Opus 5.5 using fewer steps, and in Visual Studio Code it matched Opus 5.5 while using significantly fewer tokens.
- **Sonnet 5.6** targets everyday coding, agentic work, and knowledge work. It solved significantly more terminal and multistep coding tasks than Sonnet 5.5, and on several of them it outperformed Opus 5.5 with fewer steps.

## Availability

- **Opus 5.6:** Copilot Pro+, Max, Business, and Enterprise.
- **Sonnet 5.6:** Copilot Pro, Pro+, Max, Business, and Enterprise.
- **Where to select them:** the model picker in Visual Studio Code, Visual Studio, Copilot CLI, Copilot cloud agent, the GitHub Copilot app, github.com, GitHub Mobile (iOS and Android), JetBrains IDEs, Xcode, and Eclipse.
- **Rollout:** gradual, so some users may not see them yet.
- **Pricing:** both are billed at provider list price under usage-based billing. See the Copilot models and pricing documentation for rates.

## Data retention and admin controls

- **Opus 5.6 requires data retention by default** so that Anthropic can run safety classifiers that detect harmful use. This includes prompts and outputs. GitHub says the data is not used to train Anthropic's models. Zero data retention (ZDR) is available to eligible enterprise customers.
- **ZDR-enrolled enterprises:** Opus 5.6 follows the normal default model enablement policy.
- **All other organizations:** Opus 5.6 is off by default. An administrator must review the data retention notice and enable the Opus 5.6 policy in Copilot settings.
- **Requesting ZDR:** contact your GitHub account team. GitHub Support cannot determine eligibility or enable access. After approval, a Business or Enterprise administrator must still enable the policy.
- **Sonnet 5.6:** follows normal default enablement. It is enabled automatically unless an administrator has turned off the global default or disabled this model.

Feedback can be shared in the GitHub Community Copilot discussions.
