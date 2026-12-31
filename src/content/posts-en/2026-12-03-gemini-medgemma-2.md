---
title: "Google releases MedGemma 2, an open health model that can run entirely offline"
description: "Built on Gemma 4, it helps developers create clinician-supervised tools that query records, compute clinical scores and cite guidelines. It comes in a 26B version and an E4B version for phones and laptops."
pubDate: 2026-12-03
category: gemini
type: news
tags: [Google, MedGemma 2, Gemma 4, Healthcare, Open Models]
source: https://blog.google/innovation-and-ai/technology/health/medgemma-2/
draft: false
importance: medium
---

Google has released MedGemma 2, an open model for health AI developers. It is meant for tools used under clinician oversight.

**What it supports**

- **Patient records**: querying and reasoning over health records through the FHIR standard.
- **Calculations**: generating code to evaluate clinical scores based on guidelines.
- **Citations**: searching literature such as PubMed or a hospital's own protocols and citing the passages used.
- It can also recognize when information is missing and call the right tool.

**Versions**

- **26B (MoE)**: activates only 4B parameters during inference, for servers and local hosting, with imaging support.
- **E4B**: designed for phones, tablets and laptops, and can run entirely offline.

**Where to get it**

- It is available through Hugging Face, Ollama, llama.cpp, MLX and others, and can be deployed on Google Cloud.

Google says developers remain responsible for adapting and validating tools for their own clinical settings.
