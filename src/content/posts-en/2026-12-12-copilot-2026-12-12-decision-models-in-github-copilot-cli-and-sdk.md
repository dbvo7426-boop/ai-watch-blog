---
title: "Decision models arrive in public preview for the Copilot SDK and CLI"
description: "Decision models answer structured yes-no, multiple-choice, and scoring questions with a probability for each answer, programmatically across the Copilot SDK and all clients."
pubDate: 2026-12-12
category: copilot
type: news
tags: [GitHub Copilot, Copilot SDK, Copilot CLI, public preview]
source: https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
draft: false
importance: medium
---

GitHub Copilot now offers decision models in public preview, usable programmatically across the Copilot SDK and all clients.

## What they do

Decision models suit classification and routing tasks without a full chat turn, such as checking whether an issue needs escalation, choosing a tool or workflow, or scoring an output. They answer structured yes-no, multiple-choice, and scoring questions, returning a probability for each answer in a single pass.

## How to use them

- **Copilot SDK:** the `decisions.ask` RPC asks up to 32 structured questions over shared context in one request. `models.list` lists the available decision models, including `gpt-6-luna-decisions` and `microsoft-decision-1-1`.
- **Headless CLI:** `copilot -p` with the `--decision` option runs boolean or multiple-choice decisions. Piped standard input serves as the shared context, and output is concise text or JSONL, suited to scripts, skills, and workflows.

## Availability

Public preview on all GitHub Copilot plans, for programmatic and headless use only. Decision models do not appear in interactive model pickers. See the Copilot SDK documentation on GitHub for details.
