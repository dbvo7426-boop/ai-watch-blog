---
title: "AWS details Bedrock Managed Agents for OpenAI, a preview that runs the Codex harness"
description: "The preview lets teams run long-lived agents on OpenAI models with AWS operating the Codex harness. Inference and session state stay on Bedrock while commands run in an environment you control. BMA itself has no separate charge."
pubDate: 2026-12-28
category: chatgpt
type: news
tags: [OpenAI, AWS, Amazon Bedrock, Codex]
source: https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/
draft: false
importance: medium
---

AWS has introduced a preview of Amazon Bedrock Managed Agents for OpenAI (BMA) on its blog, a service for building and running agents that use OpenAI models.

**How it works**

- AWS runs the Codex harness, the agent loop behind OpenAI's Codex products, on Amazon Bedrock.
- It handles the loop itself, stored conversations, compaction of long histories and optional parallel subagents.
- Inference and session state stay on Bedrock. Commands and local tools run on Bedrock AgentCore runtime or a self-hosted machine; an agent can also run with no execution environment.
- Access uses AWS IAM rather than an OpenAI API key, and the API follows OpenAI's Agents API.

**Availability and pricing**

- The documentation lists four Regions: N. Virginia, Ohio, Oregon and Mumbai.
- BMA has no separate charge during the preview. Model inference and the AWS resources an agent uses are billed at standard rates.

**Worth noting**

- Agents and sessions are never deleted automatically, so you need to remove them yourself.
- As a preview, the service is subject to change.
