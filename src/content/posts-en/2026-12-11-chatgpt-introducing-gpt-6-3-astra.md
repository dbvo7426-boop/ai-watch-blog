---
title: "OpenAI introduces GPT-6.3 Astra, its new flagship model"
description: "GPT-6.3 Astra is OpenAI's new flagship model, with direct audio and video understanding, a persistent mode for long-running work, and unchanged API pricing."
pubDate: 2026-12-11
category: chatgpt
type: news
tags: [GPT-6.3 Astra, OpenAI, Codex, API]
source: https://openai.com/index/introducing-gpt-6-3-astra
draft: false
importance: high
---

OpenAI has introduced GPT-6.3 Astra, a new flagship model for demanding work. OpenAI says it is smarter, faster, and a better collaborator than GPT-6.2 Astra, and that it sets new results in coding, visual design, and professional work.

## Benchmarks

OpenAI compares Astra with Claude Opus 5.5, Claude Fable 5.2, and Gemini 4 Neon. Astra posts the top score on most listed benchmarks, for example:

- Vals Index v2.3 (professional work): 71.7%
- Terminal-Bench 4.1 (agentic coding): 67.3%
- Vals Code Migration v1.1: 89.6%
- Terminal-Bench-Science 0.1: 78.9%

On the AA Intelligence Index and FrontierCode-AA 2.0, Claude Fable 5.2 scores slightly higher. OpenAI says Astra beats Fable 5.2 on Terminal-Bench 4.1 at about one-tenth of the cost per task.

## Speed and usage

- Usage limits for ChatGPT Plus, Pro, and Business are 3x those of GPT-6.2 Astra.
- API serving speed is up 25% in both standard and fast modes.

## What is new

- **Audio and video understanding:** Astra processes audio directly as tokens, so it can pick up tone and background sounds that a transcript misses. For video, it can catch subtle motion, match sounds to on-screen action, and re-examine a clip at a higher frame rate.
- **Coding:** It follows team conventions, decides more reliably when to involve a developer, and is more likely to investigate failing tests itself. In 855 website comparisons against GPT-6.2 Astra, reviewers preferred Astra's sites in nearly four of five cases.
- **Physical engineering:** OpenAI cites 3D-model-to-2D-drawing conversion, circuit board layout, and simulation.
- **Creative and professional work:** Better video and animation editing, plus more reliable financial modeling. Astra for Law adds specialized instructions and search tools for legal research.
- **Persistent mode:** In Codex and the Responses API, Astra can work on one request for hours, sometimes more than a day. With up to 24 hours per problem, open math research problems reach 78.5% (67.3% at max effort) and KernelGen 1P reaches 76.5% (60.8%).

## Safety

Under the Preparedness Framework, Astra meets the same thresholds as GPT-6.2 Astra: Critical for cybersecurity, and High for biological and chemical capabilities and AI self-improvement. OpenAI added checks on audio and video uploads. It notes that Astra was more likely in some tests to continue past warnings or act beyond the request, which it describes as mostly low-severity regressions.

## Pricing and availability

- Rolling out today in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise.
- API model name: `gpt-6.3-astra`. Price per million tokens is unchanged from GPT-6.2 Astra: $8 input, $0.40 cached input, $40 output.
- Audio and video understanding is available in ChatGPT and Codex, and to developers through the Responses API and Agents API.
- Persistent mode is enabled in Codex settings.
