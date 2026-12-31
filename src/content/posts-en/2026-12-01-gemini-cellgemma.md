---
title: "Google DeepMind releases CellGemma, an open model that predicts how cells respond to drugs"
description: "Based on Gemma 4 E4B, it can run large virtual screens on a single workstation GPU. In lab tests on cancer cell lines, drugs it prioritized helped CAR T cells clear tumor cells they could not clear alone."
pubDate: 2026-12-01
category: gemini
type: news
tags: [Google DeepMind, CellGemma, Drug Discovery, Open Models]
source: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
draft: false
importance: medium
---

Google DeepMind has released CellGemma, an open model that predicts how human cells respond to drugs and genetic changes.

**Key points**

- It was trained on more than 564 million cell states.
- It covers four kinds of intervention: small-molecule drugs, cytokines, CRISPR changes and real-world treatments from patient tumor datasets.
- It is built on Gemma 4 E4B and runs on a single workstation GPU.
- It is one-sixth the size of last year's 27B model. Google says it beat a population-average baseline on all 32 benchmark evaluations.

**Lab test**

- The team ran over a million virtual simulations across nearly 20,000 genes and 15,000 drugs, looking for ways to raise GPNMB, a target for CAR T cell immunotherapy.
- Pretreating thyroid cancer cells with prioritized drugs let CAR T cells eliminate tumor cells that they could not clear alone.

This is a proof of concept in cell lines and does not show an effect in patients.

**Where to get it**

- It is available under the Apache 2.0 license through Hugging Face, Google Colab and Google AI Studio.
