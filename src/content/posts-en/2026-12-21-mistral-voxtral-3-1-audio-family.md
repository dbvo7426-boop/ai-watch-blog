---
title: "Mistral releases the Voxtral 3.1 audio family in Public Preview"
description: "Voxtral 3.1 brings three transcription models and a text-to-speech model to the Mistral API and AI Studio. Transcription covers up to 54 languages and TTS covers 39 languages with 43 preset voices. Benchmark numbers and license are not stated."
pubDate: 2026-12-21
category: mistral
type: news
tags: [Mistral, Voxtral, Speech-to-Text, TTS]
source: https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family
draft: false
importance: high
---

Mistral listed the Voxtral 3.1 audio model family in its release notes as a Public Preview, available through the Mistral API and AI Studio. The earlier Voxtral 3 family was released on October 20, 2026.

**Models and pricing**

- Voxtral Mini Transcribe 3.1 (`voxtral-mini-transcribe-3-1`): offline transcription and diarization in 54 languages, $0.0035 per minute.
- Voxtral Mini Transcribe Realtime 3.1 (`voxtral-mini-transcribe-realtime-3-1`): streaming transcription with end-of-turn detection and on-demand flush, in 46 languages and dialects, $0.008 per minute. The page states sub-500ms latency.
- Voxtral Small Transcribe 3.1 (`voxtral-small-transcribe-3-1`): the flagship offline transcription and diarization model, 54 languages, $0.004 per minute.
- Voxtral Mini TTS 3.1 (`voxtral-mini-tts-3-1`): text-to-speech in 39 languages and 50+ dialects with 43 preset voices, voice cloning and realtime streaming, $13 per million characters.

**Speech-to-text features**

- Language forcing among 2 to 5 candidate languages, and Cantonese (yue) support.
- Speaker references for offline transcription on the Mini and Small models.
- Audio files up to 2 GB via the API (1 GB in AI Studio).
- Realtime flush control (`input_audio.flush_now` / `transcription.flush_done`).

**Text-to-speech features**

- Expanded to 39 languages with explicit language forcing, plus `voice_locale` for localizing professionally cloned voices.
- 7 new preset voices (43 total) and pause tags (`[pause]`, `[pause=long]`).
- Expressiveness control from 1.0 to 4.0 and `phoneme_hints` in realtime sessions.
- Reference clips for voice cloning are limited to 30 seconds.

The page only describes Voxtral Small Transcribe 3.1 as having "SOTA accuracy". No benchmark numbers or license are given (undisclosed).
