---
title: "Google releases Gemini Decision 2, a decision model that scores options in one step"
description: "The non-generative model returns probability scores for many questions over one shared multimodal input, with 256K context, 120-170 ms latency and $0.10 per million input tokens with no output charge."
pubDate: 2026-12-15
category: gemini
type: news
tags: [Google, Gemini, Gemini Decision 2, Decisions API, Pricing, Google AI Studio]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
importance: high
---

Google DeepMind released Gemini Decision 2, a decision model rather than a generative one. It takes an input (text, images, audio, video or PDFs) plus fixed questions and returns a probability score for each option in a single step instead of writing text. Teams can ask hundreds of yes/no, multiple-choice or rubric-scoring questions against one shared input. Google says teams inside and outside Google have scored more than 30 billion decisions through the Decisions API since its launch the previous month. The post is by Felix Yu and Sarah McCarthy.

**Capabilities**

- Native multimodal input: text, image, audio, video and PDF
- Up to 256K tokens of context in one request
- Question types: yes/no, multiple choice and rubric scoring
- Agentic uses: tool-selection judgment, routing queries to faster models or escalating to deeper reasoning, and checking screen state before clicking
- Reranking candidate documents or products in one request

Google says the largest gains over Gemini Decision 1 are in multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding and native multimodal tasks.

**Performance**

- Artificial Analysis Decision Index: 79, tying for first and up 13 points
- End-to-end API latency of 120-170 ms, faster than Decision 1
- The post names AA-Omniscience-Decision and MMLU-Pro as benchmarks with higher scores, but the figures are in an image only

**Pricing**

- $0.10 per million input tokens, the same as Decision 1
- No output-token or variable thinking-token charges; shared input is billed once per request however many questions are asked
- A free tier in Google AI Studio for prototyping

**Availability**

- Google AI Studio through the Gemini Decisions API, model ID `gemini-decision-2`
- Gemini for business on Google Cloud, described in the body as public preview
- Third-party frameworks including OpenRouter, LangChain, Vercel AI SDK, LiteLLM, Pydantic AI, Pipecat, LiveKit and OpenCode, plus the google-genai SDKs
- Existing users should update model code to `gemini-decision-2` and follow the calibration migration guide

YouTube uses the Decisions API to evaluate content quality signals for recommendations, and Google Shopping uses it to prefer reliable, competitively priced offers. Early adopters cite document triage, audio call scoring without separate speech-to-text, and visual severity grading.
