---
title: Google releases Gemini Transcribe 1 and Transcribe Live 1 speech-to-text models
description: Two new Gemini Audio models cover batch and real-time transcription, with custom vocabulary of up to 1,000 terms, language identification, and 88 to 93 languages.
pubDate: 2026-12-10
category: gemini
type: news
tags: [Google, Gemini, Gemini Transcribe, Speech Recognition, Gemini API]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
draft: false
importance: high
---

Google released two transcription models, the first Gemini Audio models to use a new naming system. They succeed Gemini 3.5 Transcribe Live and Gemini 3.5 Transcribe.

**The models**

- Gemini Transcribe Live 1: real-time streaming, including cascaded voice agents and live phone calls (8kHz telephony). Supports 88 languages.
- Gemini Transcribe 1: batch transcription of pre-recorded audio. Supports 93 languages.

**Capabilities**

- Higher accuracy for both streaming and pre-recorded audio.
- Custom vocabulary of up to 1,000 terms for both models, to improve recognition of specialized words.
- Language identification: both models return language tags for the spoken audio, so downstream systems can skip manual language selection.
- Live 1 handles short, noisy spoken replies and alphanumeric content such as account codes better.
- Transcribe 1 handles recordings up to 8 hours long, with word-level timestamps.
- Transcribe 1 separates up to 8 speakers in recordings under 15 minutes.
- Transcribe 1 processes pre-recorded audio about 30% faster than Gemini 3.5 Transcribe.

**Benchmarks (as reported by Google)**

- Voice Arena, streaming: Live 1 ranks first on word error rate (WER) and entity accuracy. For pre-recorded audio it ranks third, and it has the top WER and entity accuracy across all seven evaluated accents.
- Artificial Analysis: Live 1 has a 2.6% streaming WER (third overall). Transcribe 1 has a 2.2% non-streaming WER, down from 2.6%; the baseline for that comparison is not named.
- Simple Voice Queries, 12 locales: Live 1 leads competitors and beats Gemini 3.5 Transcribe Live, staying close to its clean-speech accuracy under real-world noise.
- FLEURS, 25 major languages: both models show consistently low error rates, with 19 of the 25 below 5% WER/CER.

**Availability**

- Developers: available now through the Gemini API and Google AI Studio.
- Enterprises: generally available in Gemini for business, through the API and the console. The console URL references the model ID gemini-transcribe-live-1.
- Consumers: available now in the Gemini app and on YouTube, where automatic captions cover all videos including Shorts. Rollout to Chrome and Google Antigravity is in progress.
- Partners: the real-time voice platforms Pipecat, Agora, LiveKit and Stream are integrating Live 1.

Pricing is undisclosed in the announcement.
