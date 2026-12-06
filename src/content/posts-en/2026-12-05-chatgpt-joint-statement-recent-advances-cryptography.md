---
title: "OpenAI and Anthropic issue joint statement on weaknesses found in some cryptography"
description: "Both labs report weaknesses in some internet cryptography found while testing unreleased models, and are accelerating post-quantum migration."
pubDate: 2026-12-05
category: chatgpt
type: news
tags: [OpenAI, Anthropic, Cryptography, Post-Quantum, Security]
source: https://openai.com/index/joint-statement-recent-advances-cryptography
importance: high
---

OpenAI and Anthropic published a joint statement on recent advances in cryptography. While testing unreleased models, researchers at both companies separately found weaknesses in some of the cryptography that protects the internet.

**What the statement says about the findings**

- The weaknesses are in the underlying mathematics and have always existed.
- They do not affect NIST post-quantum standards and are not an immediate threat to the public.
- They are unrelated to Anthropic recent papers on lattice cryptography.
- Methods and exact discovery timelines are being withheld.

**Government coordination**

Both companies promptly reported the weaknesses to the US government and have worked closely with it since. They consulted on what to disclose and when. The government referred to these discoveries in its December 2 announcement, which is linked to an NSA press release.

**Recommendations and commitments**

- The companies strongly support the government call to speed the transition to post-quantum cryptography, noting that the new standards rely on different mathematical principles that do not share the same weaknesses.
- They urge everyone, not just American labs, to follow the steps the NSA has laid out, since AI is advancing quickly and American labs are not the only research labs.
- They are accelerating their own migration, moving the target from several years out to the first half of 2027, with critical systems finishing earlier.
- They restricted access to the findings, tightened security around their most capable models, and are increasing safeguards on commercial and internal models to prevent them from helping develop new attacks on widely used cryptography.

**Why test before release**

The companies say they test cryptographic capabilities before release so they know what models can do and defenders have time to act on weaknesses found early. They call this best practice, arguing that systems earn trust by surviving repeated attempts to break them. Citing cryptographer Shafi Goldwasser, they argue that slowing legitimate research will not stop adversaries from making similar discoveries.

**Undisclosed**

Which algorithms are affected, the technical details, and the discovery dates are not disclosed.
