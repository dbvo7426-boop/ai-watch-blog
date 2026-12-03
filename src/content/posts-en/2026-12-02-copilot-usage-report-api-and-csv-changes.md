---
title: "GitHub billing usage reports and APIs change: token counts, user IDs and a 24-month limit"
description: "The AI usage REST API adds per-model token counts, usage reports gain a user_id column, and the billing usage report API is limited to 24 months from January 1, 2027."
pubDate: 2026-12-02
category: copilot
type: news
tags: [GitHub Copilot, Billing, REST API, Usage Reports, AI Credits]
source: https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/
draft: false
importance: medium
---

GitHub announced three related changes to billing usage data on December 2, 2026.

## Per-model token breakdown in the AI usage REST API

The AI credit usage endpoints now return token counts for the enterprise, organization, and user levels:

- `GET /enterprises/{enterprise}/settings/billing/ai_credit/usage`
- `GET /organizations/{org}/settings/billing/ai_credit/usage`
- `GET /users/{username}/settings/billing/ai_credit/usage`

The new fields are raw counts, with no pricing or discount adjustments: `tokenInput`, `tokenOutput`, `tokenImageInput`, `tokenImageOutput`, `tokenCacheRead`, and `tokenCacheWrite` (the last excludes extended cache creation). Definitions match the AI usage report, and the existing time period, user, and model filters still apply. Permissions are unchanged; admins on Copilot Business and Copilot Enterprise and users on Copilot for individuals can access the counts.

Token counts generally start with usage on December 1, 2026. Early access customers may have partial earlier data. For periods before capture started, the token fields return `0`; download the AI usage report from the billing settings for earlier detail.

## New user_id column in usage reports

A `user_id` column now sits next to `username`. It holds the ID of the account that generated the usage, including bot accounts, and is empty for usage not tied to an account. It can be used to identify usage from deleted accounts, follow usage across username changes, and match rows to audit log events.

- Every column after `username` moved one position to the right, so scripts that read by position should read by header name instead.
- Usage from different deleted accounts now appears on separate rows rather than one combined row.
- Amounts are calculated the same way, but per-row rounding may make totals differ slightly in the last decimal places.
- Affected: the detailed usage, AI usage, and premium request usage reports, and exports created through the REST API, for all Enterprise Cloud account types and standalone Team organizations. The summarized usage report is unchanged.

## Billing usage report API limited to 24 months

Starting January 1, 2027, the Get billing usage report REST API endpoints return only the past 24 months of data, matching the retention of other billing usage report endpoints such as the AI credit and premium request usage reports. This applies to users and organizations on all plans and to Enterprise Cloud enterprises, including those with data residency. Export any older data before January 1, 2027.
