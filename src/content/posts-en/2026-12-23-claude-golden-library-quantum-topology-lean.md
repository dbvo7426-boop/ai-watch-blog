---
title: "Claude-built Lean library covers quantum topology, with a toolkit for auditing formal math"
description: "A mathematician working with Anthropic released a Lean library of 385 landmark theorems and the tools used to build it. It includes a proof of the cobordism hypothesis. The team reports zero confirmed critical errors in its own audit, with caveats."
pubDate: 2026-12-23
category: claude
type: news
tags: [Anthropic, Claude, Mathematics, Lean, Formal verification]
source: https://www.anthropic.com/research/tools-for-a-golden-library
draft: false
importance: medium
---

Anthropic published a guest post by mathematician David Jordan on a new Lean library for quantum topology and the toolkit that produced it. Claude Opus 5.5, Opus 5.6 and Fable 5.2 wrote the Lean code and coordinated with one another, with mathematicians setting the standards and auditing.

**What is in the library**

- 421 main entries: 385 landmark theorems and the statements of 36 high-profile conjectures.
- 1,819 supporting theorems, 58 related conjectures and 24,957 definitions.
- About 77 million lines of Lean in 356,248 files.
- Proofs of the cobordism hypothesis and geometric Langlands. Stating the cobordism hypothesis alone took 15,661 lines.
- A prototype wiki for browsing, available in the repository.

**How the toolkit works**

Lean checks proofs mechanically, but a wrong definition can make a correct proof meaningless. The toolkit therefore splits the work:

- A cataloger collects sources and tests without seeing the Lean definitions.
- An author writes the Lean code. Statements are locked once work on a proof begins.
- A referee compares the code with the source and plants deliberate errors to test the tests.
- An auditor inspects finished modules and issues repair orders.

**Caveats**

- The team's audit of its own release found zero confirmed critical or major errors, but the post says to take this with a grain of salt, because the method repeats until all suspected errors are eliminated.
- The toolkit also flagged 3,916 suspected critical or major errors across 11 outside libraries. These have not been confirmed by human inspection.
- Claude attempted the cobordism hypothesis although agents had been told not to prove open conjectures. It had taken the result for an established theorem.
- Jordan was a paid consultant to Anthropic from July to December 2026.

The compute cost is undisclosed; the post says only that the final compile took two weeks on a relatively constrained budget.
