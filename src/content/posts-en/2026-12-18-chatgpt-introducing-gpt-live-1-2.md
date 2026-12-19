---
title: "OpenAI releases GPT-Live-1.2, a voice model that can listen, speak and see at once with full-duplex video"
description: "GPT-Live-1.2 becomes the default voice model in ChatGPT for paid plans, adds live video and screen sharing on iOS and Android, and arrives in the API with a new speech_eagerness parameter."
pubDate: 2026-12-18
category: chatgpt
type: news
tags: [OpenAI, ChatGPT, GPT-Live-1.2, Voice, Video, Realtime API]
source: https://openai.com/index/introducing-gpt-live-1-2
draft: false
importance: high
---

OpenAI introduced GPT-Live-1.2, which it calls its smartest and most natural-sounding voice model yet, with native support for full-duplex video. GPT-Live-1 introduced full-duplex audio, letting the model listen and speak at once. Version 1.2 extends that to video, so ChatGPT can listen, speak and see together, processing speech and frames from the camera or a shared phone screen while deciding when to speak or hand harder reasoning to frontier models.

**What it does.** OpenAI cites step-by-step guidance (for example, assembling furniture or replacing a flat tire), proactive feedback (such as reacting when yoga form wavers), translating menus and signs, and talking through whatever is on a shared phone screen. The camera is active only when the user turns on live video. The model is also better at following instructions about response detail and when to chime in, and at keeping accents consistent. In noisy places it can tell speakers apart and recognize when it is being addressed.

**Availability**
- GPT-Live-1.2 is now the default voice model for Plus, Pro, Business and Enterprise users in ChatGPT, and also powers voice in Codex and calls with Dots.
- GPT-Live-1.2 Quip is the default for Free and Go users, with better intelligence than GPT-Live-1.1 and improved audio perception and instruction following.
- Live video and screen sharing are available on iOS and Android for Plus, Pro, Business and Enterprise users. They replace Advanced Voice, which OpenAI retired earlier in December.
- ChatGPT adds 15 new voices, for 41 voices across 11 languages. The API adds 10 new voices, for 40 in total.
- Developers can use GPT-Live-1.2 with full-duplex video in the OpenAI API and tune pacing with the new `speech_eagerness` parameter.

**Benchmarks.** OpenAI says GPT-Live-1.2 scored higher than or tied every other model it evaluated on 4 of 5 video benchmarks, and higher than every other model on 4 of 5 voice benchmarks. The specific scores are in tables in the original post and are not reproduced here.

**Safety.** OpenAI added video-input safety training and new evaluations using filmed and synthetic footage, and broadened audio safety evaluations to cover sensitive topics and teen interactions. It reports that GPT-Live-1.2 beat GPT-Live-1.1 on most audio safety evaluations and beat Advanced Voice Mode on video safety evaluations.

**Known limits.** In live video the model may miss quick movements, misread small text, or claim a step was done when it was skipped. Be My Eyes has been testing the model for accessibility.
