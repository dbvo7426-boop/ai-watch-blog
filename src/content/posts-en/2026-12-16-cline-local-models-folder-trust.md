---
title: "Cline v4.1.29 adds a Local Models tab and a trusted-folder prompt; CLI gets cline local"
description: "Cline's extension, CLI v3.0.77, Desktop v0.0.52 and SDK v0.2.3 releases on December 16 add local model management for Ollama and LM Studio and a prompt before loading untrusted folders. Compaction and prompt caching fixes ship alongside."
pubDate: 2026-12-16
category: cline
type: news
tags: [Cline, Local models, Ollama, LM Studio, CLI]
source: https://github.com/cline/cline/releases
draft: false
importance: medium
---

Cline published a set of releases on December 16, 2026, per its GitHub releases page.

**Local models**

- Extension v4.1.29 adds a Local Models tab and an onboarding option for local models.
- Desktop v0.0.52 adds a Local Models page with per-model context sliders, custom downloads and runtime settings, plus a local-model option in onboarding.
- CLI v3.0.77 adds a `cline local` command.
- SDK v0.2.3 moves local model management (Ollama and LM Studio) into the SDK.

**Folder trust**

- Untrusted folders now prompt before loading. In the CLI, non-interactive runs in an untrusted folder exit unless `CLINE_TRUST_WORKSPACE=1` is set.
- SDK v0.2.3 adds a trusted-folder allow list.

**Other changes**

- Skills now expose descriptions and relative paths, and compaction keeps tool output.
- Anthropic and Bedrock prompt caching now carries through tool loops.
- The model catalog was refreshed, and Desktop clears the thinking level when switching to a model without reasoning support.
- v4.1.30, the latest release, tidies the notice about the end of Cline credits and ClinePass.
