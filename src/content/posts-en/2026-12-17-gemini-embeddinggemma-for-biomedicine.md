---
title: Google releases EmbeddingGemma for Biomedicine, an open multimodal embedding model for health AI
description: Built on the Gemma 4 architecture, it maps medical images, clinical text and single-cell gene expression into one embedding space, with 270M and 440M parameter variants and an 8,192-token context.
pubDate: 2026-12-17
category: gemini
type: news
tags: [Google, Gemma, EmbeddingGemma, Healthcare, Embeddings, Open Model]
source: https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/
draft: false
importance: medium
---

Google released EmbeddingGemma for Biomedicine, an open, lightweight multimodal embedding model for health AI developers. It maps medical images, clinical text and single-cell gene expression profiles into a shared embedding space.

**Specs**

- Built on the Gemma 4 architecture. The text-only encoder has 270 million parameters and the text-plus-image setup has 440 million, both projecting to 768 dimensions. A 740-million-parameter unified checkpoint also includes a 300-million-parameter audio encoder.
- 8,192-token context window. Weight memory is about 550 MB for text-only and 880 MB for text and images; compressed on-device versions start under 200 MB via LiteRT-LM.
- Matryoshka Representation Learning allows truncating embeddings to 512 or 256 dimensions, cutting vector index storage by up to 3x.

**Results reported by Google**

- Outperforms baselines on 32 of 33 primary biomedical benchmarks.
- Beats MedSigLIP on 26 of 27 imaging and clinical text tasks, although MedSigLIP is nearly twice its active image-and-text size.
- Leads all six single-cell linear-probe benchmarks against scFoundation and Geneformer.
- Improved MedGemma 2 26B A4B on all 10 clinical and multimodal RAG benchmarks tested. On a synthetic longitudinal health-record QA benchmark, MedGemma 2 reached 95.0% with the top five retrieved records, against a 97.4% upper bound.

**Access.** Weights are on Hugging Face, Model Garden and Kaggle, with on-device models on LiteRT Community. It works with Transformers, Sentence Transformers, LiteRT-LM, vLLM, SGLang, MLX, llama.cpp and Ollama. It is released under the HAI-DEF Terms of Use; the post does not name a standard open-source license. Google provides interactive Hugging Face demos (chest X-ray classification, similar case search, guideline search, digital pathology) and says they are illustrative only.
