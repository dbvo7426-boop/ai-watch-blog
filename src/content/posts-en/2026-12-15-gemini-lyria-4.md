---
title: Google DeepMind launches Lyria 4, a music model built for editing and co-production
description: Lyria 4 plans songs as timestamped outlines, makes 45-second to five-minute tracks at 48kHz, and supports audio references, section edits and lyric translation. It is live in Flow Music, the Gemini API and AI Studio.
pubDate: 2026-12-15
category: gemini
type: news
tags: [Google, DeepMind, Lyria 4, Music Generation, Gemini API, SynthID]
source: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
draft: false
importance: high
---

Google calls Lyria 4 its best music model yet, designed as a studio collaborator for editing and iterating on songs rather than only generating clips.

**Features**

- Song planning: before generating audio, the model builds a timestamped outline with sections, BPM, instrumentation, styling and lyrics, and individual sections can be revised after listening.
- Length and quality: tracks run from 45 seconds to five minutes at 48kHz.
- Audio references: a single stem such as a drum loop or vocal take, a hummed melody, or a 5 to 20 second style clip can anchor a track; a voice recording can set the vocal style.
- Editing: rewrite a specific window, swap or re-orchestrate stems while keeping vocals, make covers that keep the vocals, and change a track's genre.
- Lyric translation: choruses or whole songs can be translated into English, Spanish, French, Italian, Portuguese and Japanese while keeping vocal timbre and cadence.

**Availability**

- Google Flow Music: available now as a collaborative studio with a DAW export workflow.
- Gemini API and Google AI Studio: available now with instrumental uploads; vocal uploads are listed as coming soon.
- Gemini for business: private preview through the API.
- Gemini app: early preview for eligible Google AI Ultra subscribers, with audio uploads; editing and wider access are expected in the coming months.
- YouTube Dream Track: rolling out in Shorts, with Studio to follow.

Pricing is not stated. Vocal, humming and voice-recording uploads vary by product and region, and on the Gemini API prompts referencing certain artists or songs are blocked.

**Safety and limits.** Every generated or edited track carries an imperceptible SynthID watermark, checkable through audio verification in the Gemini app or the SynthID detection portal. Outputs are filtered against existing content, and a named artist is treated as broad inspiration rather than something to copy. Google says very short tweaks in dense mixes, fine-grained mixing, complex time-signature changes and lyric pronunciation in some languages are still being improved.
