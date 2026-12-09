---
title: Google launches Nano Banana 3 with object-level control and editable layers
description: The new image model isolates objects, splits images into layers, controls color by hex code, outputs transparent backgrounds and SVG, and rolls out globally across Google products and partner tools.
pubDate: 2026-12-08
category: gemini
type: news
tags: [Google, Nano Banana 3, Gemini, Image Generation, SynthID, Google Flow]
source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
draft: false
importance: high
---

Google DeepMind announced Nano Banana 3, an image model aimed at precise creative control over generated and edited images.

**New capabilities**

- Object isolation: it finds object boundaries from a tap, a doodle or a text prompt, so you can edit one object while the rest of the scene stays unchanged.
- Layer splitting: a flat image is separated into layers such as background, objects and text, and the model fills in what was hidden behind each piece.
- Color and font control: objects can be recolored with a specific hex code, and text restyled by naming a font.
- Transparent backgrounds: for stickers, icons and assets, or for extracting subjects from existing images.
- Editable SVG output (API and Google Flow): live editable text and scene-aware effects. Shadows adjust dynamically, labels conform to curved surfaces, and reflections respond to elements such as water.

**Improvements**

- Multi-turn consistency: it follows evolving requests across steps while keeping the composition stable.
- Subject consistency: characters and products stay recognizable across scenes.
- Text: legible rendering, plus translation of copy inside existing visuals.
- Resolution: native 1K and 2K output, with upscaling to 4K and 8K.
- Brand and style: multiple reference images keep a design system consistent.
- Real-world knowledge: it draws on Gemini's knowledge and web search for specific subjects.
- Aspect ratios: images can be adapted to different ratios.

**Partners**

Integrations are rolling out in Adobe, Figma Weave, Comfy and Unreal Engine. Google is also working with Zaha Hadid Architects and Temi Coker, and promises more examples in the coming months.

**Content verification**

Every image created or edited with Nano Banana 3 carries an imperceptible SynthID watermark and C2PA Content Credentials. Origin can be checked in the Gemini app, Google Search and Gemini in Chrome, or by uploading to SynthID Detector.

**Availability (rolling out globally from launch day)**

- Everyone: the Gemini app, Google Search and Gemini Notebook. Google AI Pro, Ultra and AI Pro for Education subscribers also get Google Pics and Google Docs, Slides and Drive. Some products are limited to users 18 and older.
- Creatives: Google Flow, with extra tools for AI Pro and Ultra subscribers, plus Adobe, Comfy, Figma Weave and others.
- Builders: Google Antigravity, the Gemini API paid tier, and Google AI Studio (with a paid API key, or as an AI Pro or Ultra subscriber).
- Enterprises: Gemini for business via API is rolling out to the agent. Google Pics and Workspace apps are available for select Business and Enterprise subscriptions, and the model is also in Google Ads.

Pricing, API rates, usage limits and benchmark scores were not disclosed.
