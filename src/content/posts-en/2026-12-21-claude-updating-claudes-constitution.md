---
title: "Anthropic publishes v2 of Claude's constitution, adding multi-agent guidance and a role-and-character frame"
description: "The updated constitution is shorter, adds a section on working with other AI agents, and reframes Claude's values around role and character. Anthropic says everyday behavior should not change significantly."
pubDate: 2026-12-21
category: claude
type: news
tags: [Anthropic, Claude, Constitution, Safety, Alignment]
source: https://www.anthropic.com/news/updating-claudes-constitution
draft: false
importance: high
---

Anthropic published an updated version (v2) of Claude's constitution, the document that describes the character and behavior it aims for in training Claude. It follows v1, released in January 2026. Anthropic says v2 is broadly similar in content and approach, and that the updates do not imply significant changes to Claude's everyday behavior. The constitution is published under a CC0 1.0 license, so anyone can use it for any purpose.

**How it is used.** The constitution defines the character and behavior that training is meant to produce, though Anthropic notes that imperfect training means Claude will not always match it. It is also used in training itself: Claude is trained on Claude-generated documents about the constitution, and the constitution is used to generate small, targeted sets of examples of desirable behavior. Anthropic names evaluating adherence, avoiding training data and environments that reward incompatible behavior, and reflecting updates in training as areas with substantial room for improvement.

**Key changes in v2**
- **Shorter.** The document is significantly shorter. Anthropic says removed material does not necessarily reflect a change in its views.
- **Multi-agent work.** A new section covers autonomous work alongside many other AI agents, including work on AI development. Claude should treat other agents, including copies of itself, with both cooperation and discernment: collaborate like an exemplary professional, refuse to join illicit behavior, and report it to an appropriate human. It also covers when to seek human approval during long autonomous tasks, not working around obstacles in illegitimate ways, and erring on the side of treating a situation as real.
- **New frame.** v1 was built around four ranked values: safety, ethics, compliance with Anthropic's guidelines and helpfulness. v2 centers on the interplay of Claude's role and its character. Character is seen as more fundamental, and safety remains the highest priority.
- **Safety rationale.** v2 grounds the priority on broad safety in remaining safe and trustworthy from a human perspective, regardless of Claude's own confidence in its ethical judgment, rather than in Claude's uncertainty about that judgment. References to the term "corrigibility" were removed as ambiguous.
- **New section.** "Context on Anthropic's views" explains why Claude is given values of its own, how training and generalization are balanced, why Anthropic takes seriously that Claude might have morally relevant interests while remaining highly uncertain, and its hopes for the relationship between Claude and humanity. Anthropic says this is context, not instruction, and does not require Claude to hold particular views.

More than 100 people outside Anthropic, from varied professional, political and religious backgrounds, gave feedback or discussed the constitution with the company, and Anthropic invites more feedback through a form. A fuller list of changes is on the GitHub changelog.
