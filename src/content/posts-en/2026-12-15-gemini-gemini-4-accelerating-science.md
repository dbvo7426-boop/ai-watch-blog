---
title: "Google DeepMind shares results of Gemini 4 in quantum physics, protein and enzyme work"
description: "Case studies in Google Antigravity report higher AlphaFold 3 accuracy on CASP17 targets, 800+ lab-tested enzymes and up to 54% faster open-source simulation software. A free-access pilot has onboarded 10,000+ researchers."
pubDate: 2026-12-15
category: gemini
type: news
tags: [Google DeepMind, Gemini 4, Antigravity, AlphaFold, Science, Enzyme Engineering]
source: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/
importance: medium
---

Google DeepMind's science team published case studies of scientists using Gemini models in Google Antigravity, its agent platform.

**Quantum physics**

Stanford physicist Patrick Hayden, a visiting DeepMind researcher, used Gemini to identify a family of 3D quantum memory models that resist both thermal noise and small imperfections. The proof was formally verified in Lean 4 and is shared as a preprint that has not been peer reviewed. The work indicates that "passive 3D quantum memory" is mathematically possible.

**Protein structure prediction (CASP17)**

Gemini agents generated custom evolutionary sequence inputs for AlphaFold on hard CASP17 targets.

- Across 15 targets with newly released experimental structures, average TM-score with AlphaFold 3 rose from 0.66 to 0.84.
- Targets with near-experimental predictions (TM-score of 0.90 or higher) doubled from 5 to 10.
- For a 17-subunit ring that baseline AlphaFold 3 predicted poorly, Gemini built a closed, clash-free ring from a high-confidence 4-subunit segment.

**Enzyme engineering**

Researchers designed and lab-tested more than 800 enzymes across three reactions.

- Model esterase: all 30 targeted-edit designs stayed active and the best was 1.6x faster. Gemini also produced a de novo serine esterase described as the fastest known of its kind.
- DEHP-degrading enzyme: 92% of multi-mutation variants stayed active, soluble protein yield rose up to 2.6x and measurement noise fell six-fold.
- Bacterial Rubisco (R. rubrum): about a third of roughly 300 designs converted CO2 faster than the natural enzyme, up to 1.37x. Google says this is early work and a crop-yield breakthrough would need much more research.

**Open-source simulation software**

Gemini helped speed up 9 of the 10 most-cited open-source simulation engines, with 63 pull requests merged across eight package families and more in review.

- Representative workflows took 54% less time on average, and individual cases up to 96% less.
- Standard xTB workflows took 44% less time on average, which Google says could turn a two-week conformer search into about one week.
- Google estimates that if all the work is merged and adopted, it would equal billions of extra CPU core-hours per year, roughly a mid-sized national supercomputer running full-time.

**Access for researchers**

In October 2026, alongside the Gemini 4 launch, Google opened a pilot giving researchers free access to the latest Gemini models at the highest usage tier in Antigravity. It received about 50,000 applications and has onboarded more than 10,000 academic and nonprofit researchers in over 100 countries and regions and more than 1,800 institutions. Researchers can join the waitlist through a form linked in the post.
