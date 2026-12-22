---
title: "OpenAI publishes the GPT-Ada system card addendum: Critical for cybersecurity, High for bio/chem and self-improvement"
description: "GPT-Ada is in a limited, invitation-only preview for vetted enterprises. OpenAI rates it Critical in cybersecurity and High in biological/chemical and AI self-improvement, and reports benchmark results against GPT-6.3 Astra."
pubDate: 2026-12-21
category: chatgpt
type: news
tags: [OpenAI, GPT-Ada, System card, Preparedness, Safety]
source: https://deploymentsafety.openai.com/gpt-ada
draft: false
importance: high
---

OpenAI published an addendum to the GPT-6.3 Astra system card covering GPT-Ada.

**Access:** GPT-Ada is offered through OpenAI and cloud partners in a limited, invitation-only preview for vetted enterprises that pass eligibility and geographic checks and accept preview terms beyond the Usage Policies. Inputs are text, images and audio; output is text. OpenAI expects limited access to reduce misuse such as jailbreaks and unauthorized distillation.

**Preparedness determinations:** Critical threshold met for cybersecurity; High for biological and chemical; High for AI self-improvement (Critical assessed as not met). Evaluations were run without production safeguards, so results are described as a lower bound.

**Selected results**
- Bio/chem: GPQA Diamond (no tools) 96.97% (GPT-6.3 Astra 96.59%); multi-select virology troubleshooting 61.68% pass@1. On the AAV capsid packaging evaluation the Spearman correlation was about 0.60, which OpenAI treats as crossing that indicative threshold, but other Critical-level evaluations were not met, so Critical was not assigned.
- Cyber: SEC-Bench Pro 91.44% vulnerability reproduction; ExploitBench V8 100%; ExploitBench Internal Port 95.0% arbitrary code execution (GPT-6.3 Astra 90.0%); Sandbox Bench 59.1% (40.9%). UK AISI measured 89.4% pass@1 on 200 synthetic challenges and noted the suite is near its ceiling. Irregular reported no solves of 18 Elite FrontierCyber challenges.
- Self-improvement: Internal Research Debugging 85.90% (82.58%); KernelGen 1P 95.19% (90.04%); NanoGPT 94.63% of baseline training time saved; PostTrainBench Lite 84.35% of the gap closed (73.22%). OpenAI believes the model could not autonomously pretrain a frontier model even with frontier-scale compute.

**Safeguards:** layered defenses including refusals, system-level monitoring, offline detection and threat disruption; monitoring of frontier RL runs, evaluations and internal Codex traffic; hardened research environments; model-weight security and defenses against unauthorized distillation. Sections on alignment and monitorability were not reviewed for this summary.
