---
title: "Claude API adds Resumable Messages in beta so long responses can continue where they stopped"
description: "A response cut off by max_tokens, the server timeout or pause_turn can return a resumption token. The December 22 release notes also change Enterprise cost reports and extend the Claude Tag API."
pubDate: 2026-12-22
category: claude
type: news
tags: [Anthropic, Claude API, Resumable Messages, Claude Enterprise, Claude Tag]
source: https://platform.claude.com/docs/en/release-notes/overview
draft: false
importance: medium
---

Anthropic's Claude Platform release notes for December 22 launch Resumable Messages in beta and list changes for Claude Enterprise.

**Resumable Messages (beta)**

- When a response stops at `max_tokens`, at the server timeout or with `pause_turn`, the API can return a resumption token. The client sends the complete blocks back with the token, and Claude continues from where it stopped.
- One turn can span several resuming requests.
- Requests need the `resumption-2026-10-08` beta header and `"resumption": {"type": "enabled"}`.
- The SDKs can resume automatically, up to a limit you set, and return the output as one response. Each request is billed.
- The feature is meant for long responses. A short response might not get a token.

The documentation lists support across the latest models, with some differences by cloud platform.

**Claude Enterprise cost and usage reports**

- `model`, `product` and `context_window` can now be null for data from November 1, 2026 (UTC), so integrations need to accept null.
- Some costs now appear during the month instead of after it closes. Anthropic says they are not new charges.
- November and December 2026 totals can be higher than in saved reports. Anthropic advises requesting both months again and replacing the saved rows.

**Claude Tag API (beta, Claude Enterprise)**

The API can now manage a Claude Tag Bundle's service credentials and its allowed or blocked domains. It requires the `experimental-claude-tag-2026-10-21` beta header. Existing Enterprise Admin API keys with the `write:claude_tag` scope can make these changes.

A general availability date for Resumable Messages is undisclosed.
