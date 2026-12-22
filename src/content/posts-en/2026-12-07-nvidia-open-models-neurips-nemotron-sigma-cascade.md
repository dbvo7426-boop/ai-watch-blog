---
title: "NVIDIA highlights open models at NeurIPS: Nemotron-Labs-Sigma, Nemotron-Cascade, GR00T 2 and STRATA"
description: "NVIDIA's NeurIPS post covers an 8B parallel text model, a best-paper-award reasoning family, Alpamayo 2 Edge, GR00T 2 and a climate model. Licenses are not specified; GR00T 2 is to be released soon."
pubDate: 2026-12-07
category: nvidia
type: news
tags: [NVIDIA, Nemotron, NeurIPS, Cosmos, GR00T 2, STRATA]
source: https://blogs.nvidia.com/blog/neurips-open-models-research/
draft: false
importance: medium
---

NVIDIA published a roundup of open models and research ahead of NeurIPS (December 6-12 in Sydney, with satellite events in Atlanta and Paris).

**Agents**

- Nemotron-Labs-Sigma: an 8B text model that writes blocks of text in parallel instead of one token at a time, running over 16 tokens per pass on math reasoning and coding. Released openly on Hugging Face, with over 40,000 downloads in its first two weeks.
- Nemotron-Cascade: an open reasoning family that won a NeurIPS best paper award. The 14B model reportedly beats its teacher DeepSeek-R1-0528 on coding benchmarks and reached silver-medal performance at the 2025 International Olympiad in Informatics. Models and training data are on Hugging Face.
- NeMo User Sim: an open-source framework for testing agents with simulated users, built on Nemotron-Personas.

**Physical AI**

- Cosmos world foundation models, plus PhyProbe and WorldTrace research tools for physical-law checking and scene consistency.
- Alpamayo 2 Edge: a 2B vision-language-action model ranking first on INSIGHT-Bench, VSI-Bench and VLNVerse.
- GR00T 2: an open world action model ranking first on RoboDojo, RoboCasa365 and G1 Factory; to join the open releases soon.
- Halos SAFE tools for autonomous-driving safety analysis.

**Climate**

- STRATA: an open model built with Lawrence Berkeley and Pacific Northwest National Laboratories, producing stable 24-hour global simulations at about 5 km resolution with about 50x less energy than the simulation it imitates. Code, weights and three datasets are public.

Alpamayo, Halos SAFE and Cosmos are on Hugging Face. License terms are not specified.
