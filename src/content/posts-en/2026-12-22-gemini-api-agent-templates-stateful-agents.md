---
title: "Gemini API adds persistent agents and templates, and retires base_environment on January 15"
description: "Managed agents can now own a sandbox that persists across interactions, and versioned templates cover multi-user use. Developers using base_environment need to migrate before it is removed."
pubDate: 2026-12-22
category: gemini
type: news
tags: [Gemini API, Agents, Developers]
source: https://ai.google.dev/gemini-api/docs/changelog
draft: false
importance: medium
---

Google has added new ways to set up managed agents in the Gemini API and set a removal date for the older method.

**What is new**

- **Agents with persistent environments**: creating an agent with `environment` gives it its own sandbox, reused automatically across interactions. Deleting the agent deletes the environment.
- **Agent templates**: versioned blueprints for agents.
- **Updates**: existing agents can be changed with `PATCH`.

All of these are on `v1beta`.

**What is going away**

- `Agent.base_environment` is deprecated and scheduled for removal on January 15, 2027.
- Existing calls keep working until then, but the field cannot be combined with `environment` or `template` in the same create call.

**Choosing a migration path**

- Persistent agents with a single user can switch to `environment`.
- Google says multi-user or multi-tenant agents should move to Agent templates, so that each user gets an isolated environment.
