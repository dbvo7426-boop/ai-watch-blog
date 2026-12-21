---
title: Claude Platform release notes for Dec 14-18 cover the Rust SDK beta, Sign in with Claude, Plugins API GA and a TLS certificate change
description: Anthropic's API release notes add a Rust SDK in public beta, Sign in with Claude in beta, MCP tool images, OpenTelemetry export out of beta, and a move to P-384 certificate keys.
pubDate: 2026-12-18
category: claude
type: news
tags: [Anthropic, Claude API, SDK, MCP, OpenTelemetry, TLS]
source: https://platform.claude.com/docs/en/release-notes/overview
draft: false
importance: medium
---

Anthropic's Claude Platform release notes for December 14 to 18, 2026 list these changes. None announces a new model or a model retirement.

**December 18**

- MCP tool images (beta): with the `mcp-client-2026-11-21` beta header, Claude receives images returned by MCP tools, shown in the `mcp_tool_result` block.
- TLS certificates for the Claude API, Console and claude.ai are moving to P-384 keys. Clients using TLS 1.2 without P-384 should enable TLS 1.3 (recommended) or P-384, and the Claude API will require TLS 1.3 in the future. Check certificate pins if you use them.
- Git-synced updates to organization-owned plugins can wait for their content scan while members keep their current version. Plugins API code that treats the newest version as the served version needs updating.

**December 17.** Approved companies can offer Enterprise Frontier Safeguards (beta) to their eligible customers.

**December 16**

- Rust SDK in public beta (`cargo add anthropic`), with typed requests, streaming, structured outputs, retries, pagination and OpenTelemetry. Minor releases can include breaking changes until 1.0.
- Sign in with Claude (beta): users can sign in from your connector, app or website with their Claude account. You can test with up to 10 test users, then publish for review.
- OpenTelemetry export is out of beta and no longer needs the `telemetry-destinations-2026-08-11` header.
- API tracing now covers advisor tool model calls and compactions in Managed Agents sessions, so queries reading compaction usage from the compaction span need updating.
- The Usage and Cost Analytics API (beta) can break down usage and cost by tag, such as a cost code, for eligible Enterprise organizations.

**December 14-15**

- The Plugins API is out of beta and no longer needs the `ce-plugins-2026-09-01` header. `content_scan.reason` values now use underscores, such as `credential_exposure`.
- API tracing is available on Claude Models on Google Cloud and covers the OpenAI-compatible `POST /v1/chat/completions` endpoint; requests the API sends to MCP servers now have spans.
- The API is rejecting more calls from Managed Agents cloud sandboxes with `limited` network access, such as calls using another organization's key or token, in stages.
- The latest Terraform provider release has breaking changes: some arguments and attributes are now objects, and setting one as a string stops `terraform plan`.
