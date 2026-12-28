---
title: "Google DeepMind details a security oversight agent, now rolling out in Antigravity and the Gemini app"
description: "The system checks an AI agent's actions before they run, combining rule-based code with selective AI reasoning. Google reports nearly 3x fewer successful prompt injection attacks in third-party testing."
pubDate: 2026-12-21
category: gemini
type: news
tags: [Google DeepMind, Gemini, Antigravity, Security, Prompt injection, AI agents]
source: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
draft: false
importance: medium
---

Google DeepMind shared an early assessment and a technical white paper on its built-in security oversight agent, which inspects what an autonomous AI agent is about to do and is designed to block or pause risky actions.

**How it works**

- Most decisions are made in code. AI is invoked only for targeted tasks when needed, instead of leaving every decision to one AI monitor.
- Routine work passes silently, and detected threats are designed to be blocked automatically.
- High-stakes moves, such as sending data to an unfamiliar site or deleting unsaved work, are designed to pause for approval or stop.
- It can call Google tools such as Open Source Insights to help block known malicious code, and track where files and data came from within a session.

**Results reported by Google**

- Attacks targeting the system directly got through 4x less often than with a purely AI-based monitor.
- In Gray Swan AI evaluations of an agent using Gemini 3.8 Flash, adding it to existing safeguards cut successful prompt injection attacks by nearly 3x.
- In tests based on Google's automated red-teaming research, it halved successful attacks against an agent.
- Nearly 99% of actions in Google's live internal workflows pass without interruption.

**Availability**

It already covers tens of millions of internal developer actions at Google. An initial rollout has begun for individuals in Google Antigravity's Auto mode, starting with key actions such as running commands and accessing web links, and for code execution in the Gemini app.

Google says no single safeguard stops every attack and that expansion will be gradual. A schedule for wider or enterprise availability is undisclosed. This article is based on the blog post, not the white paper.
