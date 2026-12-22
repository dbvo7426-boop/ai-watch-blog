---
title: "Google adds decision-model support to the A2UI Agent SDK with an experimental Python extension"
description: "The a2ui-agent-experimental package lets a decision model choose whether to show UI, which component and layout, while the LLM writes only the content. Google reports 93.8% pass rate with 12x fewer input tokens."
pubDate: 2026-12-21
category: gemini
type: news
tags: [Google, A2UI, Gemini Decision 2, Agents, Developers]
source: https://developers.googleblog.com/using-decision-models-with-a2ui/
draft: false
importance: low
---

The Google Developers Blog describes a new experimental extension to the Python A2UI Agent SDK. A2UI is an open protocol that lets AI agents show native UI instead of only text. With the new `a2ui-agent-experimental` package, a decision model makes the choices behind a screen (whether to show UI, which component, layout, optional parts and slot values) and the LLM writes only the content.

- **Models named:** `gemini-decision-2` (released December 15; up to 262k tokens per request; images, audio, video and PDFs; median batch latency 317 ms in the benchmark) and Jev from TypeSafe (up to 64k tokens, text only, median 113 ms). A separate LLM handles content and fallback.
- **Strategies:** `DecisionCascadeRouter` decides whether a screen is needed and which template fits (default threshold 0.7); `DecisionFormat` fills registered templates and binds data; `ProseSurfaceUpgrader` adds a card beside a text reply; decision predicates validate form fields server-side (threshold 0.5).
- **Reported result:** on 16 structured screens, `DecisionFormat` passed 93.8% of runs, matching A2UI Express, with 12x fewer input tokens.
- **Availability:** the package is on PyPI and marked experimental. Samples (Typeahead, Card Dealer) are in the A2UI Labs GitHub repository, with guides and a quickstart on a2ui.org.
