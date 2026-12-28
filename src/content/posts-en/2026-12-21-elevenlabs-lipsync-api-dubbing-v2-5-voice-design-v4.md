---
title: "ElevenLabs brings Eleven Lipsync to its API, makes Dubbing v2.5 the default and adds Voice Design v4"
description: "The Lipsync API matches mouth movements to a video's own or replacement audio, for up to 60 minutes at 1080p. Dubbing requests without a model ID now use v2.5, which also dubs singing. Voice Design v4 is available by API."
pubDate: 2026-12-21
category: elevenlabs
type: news
tags: [ElevenLabs, Lipsync, Dubbing, Voice Design, API]
source: https://elevenlabs.io/docs/changelog
draft: false
importance: medium
---

ElevenLabs' December 21 changelog covers three main updates to its video and voice tools.

## Eleven Lipsync API

`eleven_lipsync_v1` changes only the mouth and lower face of people in a video, to match the video's own audio or a replacement track such as a dub.

- **Limits:** Up to 60 minutes at 1080p or below, or 15 minutes at higher resolutions up to 4K. Each input can be up to 3 GiB.
- **Concurrency:** 2 jobs at once by default, 5 on Enterprise.
- **Billing:** By source video duration, with 4K output at 1.5 times the standard rate. Failed jobs are not charged.
- **Retention:** Jobs can be fetched for 48 hours after they finish by default.
- **Not available for:** Zero retention workspaces, HIPAA use, or EU and India data residency.

Lipsync is also an option for paid video dubs, and on paid plans in Image and Video.

## Dubbing v2.5 becomes the default

- It is open to every workspace and dubs singing in the same pass as speech, without separating stems first.
- **Check your integration:** Requests to create a dubbing project without `model_id` now use v2.5. Version 2 can still be selected.
- Language responses now return the effective `voice_settings` instead of `null`.
- On plans other than Enterprise, source audio is checked for licensed copyrighted music, and a match stops the dub.

ElevenLabs first announced v2.5 on December 15.

## Voice Design v4

`eleven_ttv_v4` can design and remix voices through the API, and the voices work with every text-to-speech model. It does not accept `loudness`, so describe loudness in the prompt. The remix endpoint still defaults to v3.
