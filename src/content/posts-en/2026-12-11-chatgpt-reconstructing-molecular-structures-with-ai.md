---
title: OpenAI and Ligo Biosciences release CryoAnalysisBench, where GPT-6.2 Astra matches experts on some cryo-EM tasks
description: The 100-task benchmark tests AI agents on cryo-EM map reconstruction and atomic model building. GPT-6.2 Astra reached expert-level resolution on some datasets without specialized software.
pubDate: 2026-12-10
category: chatgpt
type: news
tags: [OpenAI, GPT-6.2 Astra, CryoAnalysisBench, Cryo-EM, Life Sciences, Codex]
source: https://openai.com/index/reconstructing-molecular-structures-with-ai
draft: false
importance: medium
---

OpenAI and Ligo Biosciences introduced CryoAnalysisBench, a benchmark for testing how AI agents handle cryo-electron microscopy (cryo-EM) analysis, which underpins structure-based drug discovery. Analyzing cryo-EM data can take weeks of computation and expert judgment.

**The benchmark.** It has 100 tasks: 50 on map reconstruction, 30 on model building from a density map, 10 covering the full workflow from raw movies to an atomic model, and 10 on local resolution improvement. Complexes range from 40 kDa to 3.4 MDa, plus a whole adenovirus particle, and include membrane proteins, ribosomes and amyloid fibrils. Each agent runs in an isolated container with no internet access, and outputs are graded against expert-produced structures.

**What GPT-6.2 Astra did.** In the standard Codex harness, Astra reconstructed density maps from raw microscope movies and built atomic models from supplied maps and protein sequences. Without specialized software such as RELION or Coot, it wrote its own code for motion correction, particle picking and classification, and refinement, processing thousands of raw movies. On some datasets it finished in a few hours.

**Results**

- On three standard specimens, corrected half-map resolutions were within 0.1 A of the deposited ones: 1.50 A for apoferritin, 1.76 A for beta-galactosidase and 2.03 A for the 20S proteasome.
- Harder targets: 3.17 A for the 150 kDa influenza hemagglutinin trimer and 3.09 A for the 110 kDa nitrite reductase.
- Model building: in over 80% of complexes the backbone closely matched the deposited structure (C-alpha lDDT of at least 0.85). For the huntingtin-HAP40 and SPT-ORM1 models, Astra's structures had fewer steric clashes and better MolProbity scores than the deposited ones.
- Map reconstruction took about half as long on average when no specialized tools were available, since Astra wrote GPU-native analysis software.

**Caveats.** OpenAI says Astra has mainly shown expert-level performance on easier complexes. In some less successful cases, early decisions hurt the rest of the analysis, so better evaluation and revisiting of intermediate results is needed for reliability. The company frames the results as agents approaching practical utility in cryo-EM, not replacing experts. Full benchmark scores across all 100 tasks were not disclosed in the post.
