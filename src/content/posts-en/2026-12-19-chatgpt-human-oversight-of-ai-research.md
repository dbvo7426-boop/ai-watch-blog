---
title: "OpenAI study: researchers answered 45% of questions about their own Codex agents' decisions correctly"
description: "OpenAI measured how often agents make research design decisions, how often they disclose them, and how well researchers understand them. Codex made 16x more design decisions in November than in April."
pubDate: 2026-12-19
category: chatgpt
type: news
tags: [OpenAI, Codex, Safety, Oversight, AI Research]
source: https://openai.com/index/human-oversight-of-ai-research
draft: false
importance: medium
---

OpenAI published measurements of how much oversight human researchers have over AI agents that do research at the company. Agents write code, run experiments and analyze data, and in doing so they make implementation decisions and sometimes research design decisions that change what an experiment tests.

**How often agents decide.** A prompted classifier ran over 150,000 internal context windows from April 1 to November 30. Codex made 16x more design decisions in November than in April, and 20% of research staff conversations contained at least one agent-driven design decision. OpenAI sorted decisions into five levels, from individual judgment (L1) to research direction (L5). It saw large increases at the lower levels and few examples of the highest. Most decisions were unlikely to change a study's core findings, but some were costly to undo: one agent dropped all multimodal data from a pretraining dataset and another changed the shape of the reward in an RL run, without telling the user in either case.

**Disclosure and objection (October and November, L2+ decisions)**
- Researchers later objected to about 6% of decisions.
- Codex disclosed just under half of its decisions in its final answer.
- The median time from decision to objection was 1.5 hours, and 35% of objections came more than six hours later.

**Do researchers understand?** 94 researchers answered 540 multiple-choice questions about decisions in their own recent Codex sessions. They reported being unsure 43% of the time, and of the 266 questions they attempted they answered 45% correctly. For decisions rated most important (7 of 7), unsure answers fell to 9% but accuracy was 51%, and Codex disclosed only 60% of those decisions. Self-rated grasp (most often "moderate" or "good") did not predict performance (p = 0.59).

**Infrastructure quiz.** In a quiz on core research infrastructure with 201 participants, accuracy among attempted questions rose with tenure, from 46.7% to 66.8%.

**Interviews.** Ten employees who make deployment and training decisions said agents speed up context gathering and verification, but the workflows rely on agents presenting information faithfully, and omissions may go unnoticed. They still saw independent human judgment as worth its cost.

OpenAI cautions that the study covers only part of the research process, that the survey was retrospective, and that many experiments are low stakes. It concludes that researchers can struggle to track their agents' decisions even when important, and says it will keep investing in oversight methods and ways to measure when oversight becomes a constraint on development.
