---
title: "Google launches Gemini 4 Live and Gemini 4 Live Translate with lower latency"
description: "The new audio models cut time to first audio by over 3x and translation start time by nearly half, add 2,000+ preset voices and proactive video, and roll out across Google products."
pubDate: 2026-12-02
category: gemini
type: news
tags: [Google, Gemini 4, Gemini Live, Live Translate, Voice AI, Gemini Live API]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
draft: false
importance: high
---

Google announced Gemini 4 Live and Gemini 4 Live Translate, real-time audio models that build on Gemini 3.8 Live and Gemini 3.5 Live Translate with lower latency and more natural interaction.

**Gemini 4 Live**

- Initial latency drops to 0.39 seconds, from over a second previously, which Google describes as more than 3x faster than Gemini 3.8 Live.
- Developers can set a thinking level. At high thinking, the model scores 79.6% on Tau Voice v2, up from 65.1% for Gemini 3.8 Live. During multi-step tool calls it acknowledges the user right away and continues the conversation while the work runs in parallel.
- Proactive video lets the model watch a live camera or screen feed and speak up when the scene changes. It is a toggle in Google AI Studio and in preview in the Gemini Live API. Aira is testing a prototype with trusted testers. Google says Gemini 4 Live leads reported scores of streaming-capable systems on the OmniInteract and ProactiveVideoQA benchmarks.
- Custom voice replication is available to Tier 3 projects in the Gemini API, with verbal consent verification and safety guardrails.

**Gemini 4 Live Translate**

- Wait before translation begins falls from over three seconds to under two, across more than 70 languages, with higher overall accuracy. Google's benchmarks used 1,500 speech segments across 12 language pairs.
- Improved echo handling stops the model from re-translating its own speaker audio, helping hands-free use on phones and eyewear.

**Voices**

More than 2,000 preset voices are available for both models in AI Studio and the Gemini Live API. The Gemini app adds voices with local accents from the U.S., U.K., India, Indonesia, South Korea and Brazil.

**Where it appears**

- Gemini app and Gemini Live: Gemini 4 Live available now. Search Live: multimodal output with glanceable visual responses, rolling out globally over the coming weeks.
- Antigravity: native voice mode in the desktop app and CLI; high-impact actions still require a click.
- Google's new intelligent eyewear with Gemini built in launches December 10. Live Translate there starts in the U.S. and Korea.
- Google Translate on Android and iOS worldwide: live translation with any headphones. Google Meet: for eligible Google AI subscribers now, eligible Workspace customers coming soon.
- Developers: preview in Antigravity, AI Studio and the Gemini Live API; Gemini for business via API is coming soon. LiveKit, Agora and Stream are named as telephony and voice platform partners.

Every audio stream carries an imperceptible SynthID watermark. API pricing was not disclosed.
