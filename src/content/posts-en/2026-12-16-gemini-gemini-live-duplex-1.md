---
title: "Google launches Gemini Live 1 and Gemini Live Duplex 1, its first full-duplex voice model"
description: "Two real-time audio and video models built on Gemini 4 Live: Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index, and Live 1 lifts Tau-Bench 3.0 Voice from 79.2% to 88.0%."
pubDate: 2026-12-16
category: gemini
type: news
tags: [Google, Gemini, Gemini Live, Voice AI, Full-Duplex, Gemini API]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
importance: high
---

Google announced two real-time audio and video conversation models that share a foundation derived from Gemini 4 Live. Both have more expressive voices and better real-time video and screen understanding, but they target different roles.

**The models**

- Gemini Live Duplex 1 is Google's first full-duplex model, able to see, listen and talk at once. It listens actively, interjects and reacts to what the user shows it, and keeps watching the video feed while speaking. It is primarily optimized for English and supports 2,000+ voices.
- Gemini Live 1 is a production-grade dialogue model for voice agents at global scale. It supports 70+ languages and 2,000+ voices, with stronger multilingual task completion and smoother narration during multi-step tool calls.

**Capabilities**

- Duplex 1 lets users think aloud, pause mid-sentence or interject without the model stopping, and it can interrupt the user when needed. It processes audio, live video and its own speech as one continuous stream.
- Duplex 1 supports async tool calling and Google Search grounding; Live 1 narrates while executing function calls.
- Google says voice quality on both approaches that of its text-to-speech models.
- Live 1 powers the Gemini Live update in the Gemini app, which can handle tasks asynchronously.

**Benchmarks (reported by Google)**

- Artificial Analysis Speech-to-Speech Index: Duplex 1 first overall, Live 1 third
- Full-Duplex-Bench v1.5: Duplex 1 leads with an 88.4% average
- Tau-Bench 3.0 Voice: Live 1 reaches 88.0%, up from 79.2% for the previous model
- Hume Real World VoiceEQ: both lead the leaderboard; scores were not given
- Google also introduced LiveAV-Bench for real-time audio-visual models, covering turn-taking, interruption handling, visual Q&A and visual hallucination. Results appear only in charts.

**Availability and pricing**

- Duplex 1: Google AI Studio and the Live Interactions API, model ID `gemini-live-duplex-1`, over WebRTC or WebSocket
- Live 1: Google AI Studio and the Gemini API, model ID `gemini-live-1`, and rolling out to Gemini Live on mobile
- Agora, Fishjam, LiveKit, Pipecat, Stream Agents and Vercel integrate the Gemini Live API
- Implicit context caching on both models carries a 95% discount on cached input tokens. Per-token rates were not listed in the post.

Every audio stream carries an imperceptible SynthID watermark, and safety evaluations were adapted for continuous audio-visual interaction, with details in the model cards.
