---
title: "Kiro moves Claude Fable 5.2, Grok 4.7, GPT 6 Luna and GPT 6.2 Astra from Experimental to Active"
description: "Fable 5.2, GPT 6 Luna and GPT 6.2 Astra are limited to Kiro Enterprise, while Grok 4.7 is open to Pro, Pro+, Pro Max and Power. The Experimental label and the indemnity exception no longer apply."
pubDate: 2026-12-14
category: kiro
type: news
tags: [Kiro, Models, Claude Fable 5.2, Grok 4.7, GPT 6]
source: https://kiro.dev/changelog/models/fable-5-2-grok-4-7-gpt-6-active/
draft: false
importance: low
---

Kiro moved four models from Experimental to Active on December 14, 2026, giving them full support for production work.

**Access**

- Claude Fable 5.2, GPT 6 Luna and GPT 6.2 Astra: Kiro Enterprise organizations only, with limited access, so some organizations may not see them.
- Grok 4.7: Pro, Pro+, Pro Max and Power customers.

**What changed**

- The Experimental label no longer applies.
- The Kiro Excluded Models indemnity exception no longer applies to these models.
- Regions, surfaces, context windows, credit multipliers and inference scopes are unchanged.

To load the latest model list, restart the IDE or CLI, run `kirocrew restart` for Crew, or refresh Kiro Web.

Separately, on December 11 Kiro made Grok 4.7, GPT 6 Luna and GPT 6.2 Astra available to Enterprise organizations with an EU profile in `eu-central-1` (Frankfurt). Each is opt-in via model governance, and EU-profile requests use global cross-region inference, so they may be processed outside the EU.
