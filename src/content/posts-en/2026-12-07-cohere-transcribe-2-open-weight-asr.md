---
title: "Cohere releases Transcribe 2 and Transcribe 2 Nano, open-weight speech recognition under Apache 2.0"
description: "Transcribe 2 (2B parameters) and Transcribe 2 Nano (450M) support 14 languages with word-level timestamps and language detection. Cohere reports 4.39% average WER on the English Open ASR Leaderboard, the lowest among open models."
pubDate: 2026-12-07
category: cohere
type: news
tags: [Cohere, Transcribe, ASR, Open weights]
source: https://cohere.com/blog/transcribe-2
draft: false
importance: medium
---

Cohere released two open-weight automatic speech recognition models on December 7, 2026.

**Models**

- Transcribe 2: 2B parameters.
- Transcribe 2 Nano: 450M parameters, aimed at edge and on-device use.
- Both are Conformer-based encoder-decoder models trained from scratch.
- Features: word-level timestamps, automatic language detection, and configurable verbatim and clean transcription modes.
- 14 languages: English, French, German, Italian, Spanish, Portuguese, Greek, Dutch, Polish, Mandarin Chinese, Japanese, Korean, Vietnamese and Arabic.

**Benchmarks (reported by Cohere)**

- Open ASR Leaderboard (English, 7-dataset average): 4.39% WER for Transcribe 2, the lowest among open models; 5.22% for Nano.
- FLEURS (14 languages): 2.99% average WER for Transcribe 2, over 40% lower than Whisper large-v3 and NVIDIA Nemotron 3.5 Transcribe.
- CHiME-6: 13.26% WER.

**Throughput**

- Batch offline: Transcribe 2 exceeds 8,700x real time and Nano exceeds 20,000x.
- vLLM on a single H100: 4,310x for Transcribe 2 and 8,120x for Nano.

**License and availability**

- Apache 2.0, with weights on Hugging Face.
- Also available through the Cohere API, Model Vault, OpenRouter, and North and Compass. OpenRouter pricing is $0.000025 per second of audio for Transcribe 2 and $0.00000833 for Nano.
