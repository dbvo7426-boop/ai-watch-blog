---
title: "Stability AI launches Signature Models to train Stable Audio 3 on your own sound"
description: "Users can train Stable Audio 3 on their own audio in minutes to hours, blend up to 14 models in one generation, and use the feature on StableAudio.com or through a new Signature Models API."
pubDate: 2026-12-17
category: stablediffusion
type: news
tags: [Stability AI, Stable Audio 3, Signature Models, Audio Generation, API]
source: https://stability.ai/news-updates/introducing-stable-audio-signature-models
importance: medium
---

Stability AI introduced Signature Models, which adapt Stable Audio 3 to a particular style by training on a user's own audio. The tuned model can then generate new music and sound effects in that style, and the process needs no model-training background.

**How it works**

1. Upload audio files: a consistent set that matches the target style.
2. Choose a checkpoint: training saves several snapshots, and users listen to them and keep the best one, since the final checkpoint is not always the best.
3. Generate: pick the Signature Model when generating, and optionally blend several.

**Features**

- Model blending: up to 14 Signature Models can be combined in one generation, with a strength bar for each model's influence. Blend settings can be saved as "Blends".
- Training time ranges from a few minutes to several hours depending on how much audio is used.

**Requirements**

- Rights to all uploaded audio, whether owned or licensed
- One consistent sound per collection; separate styles should get separate models
- At least 5-10 files is recommended, though larger libraries are supported

**Availability**

- StableAudio.com: train and use models on the web app's Generate page through the Model dropdown
- Signature Models API: developers can add custom training and generation to their own products, so their users can train on their own catalogs. Commercial API customers can train on thousands of tracks, and enterprise questions go to the Stability team.

Stability AI says uploaded audio is not used to train its models unless the user gives express permission. Pricing was not disclosed, and the post links to a training best-practices guide and an API implementation guide.
