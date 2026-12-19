---
title: "Copilot usage metrics API adds app versions and corrects VS Code agent counts"
description: "Per-user Copilot usage metrics now include the last known Copilot app version, and VS Code agent edits are no longer double counted from December 11."
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub Copilot, Usage Metrics, REST API, VS Code]
source: https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/
draft: false
importance: low
---

GitHub made two changes to Copilot usage metrics on December 17, 2026.

## Copilot app version in per-user reports

A new field, `totals_by_copilot_app.last_known_app_version`, reports the latest app version seen for each user that day. It includes `app_version` and a `sampled_at` UTC timestamp. It can help you track rollouts, find users on older versions, and check versions when troubleshooting.

- Included in enterprise and organization per-user 1-day reports and in the daily records of 28-day per-user reports. Aggregate reports don't include it.
- The field is null or omitted if no app version was seen that day. Data isn't backfilled.
- Visible to enterprise owners, enterprise billing managers, organization owners, and users with a custom role granting `View Copilot Metrics`. The Copilot usage metrics policy must be enabled.

## VS Code agent counts corrected

GitHub fixed a bug that counted Copilot agent activity in VS Code twice. Developers' actual usage and billing are unaffected; only the metrics calculation changed.

- Before the fix, each agent edit was counted under both `agent_edit` and `chat_panel_agent_mode`, and some edits were also counted as prompts.
- Starting with reports for December 11, 2026, each edit is counted once, under `agent_edit`. Values such as `loc_added_sum`, `loc_deleted_sum` and `user_initiated_interaction_count` under `chat_panel_agent_mode`, and the overall totals, decrease.
- The cause: in mid-September 2026 VS Code moved agent mode to the Copilot SDK, so edits were reported through both the SDK and the existing edit telemetry. Counts now come from the SDK only, matching JetBrains IDEs and Visual Studio.
- Earlier data is not corrected. Reports from mid-September through December 10 still include the double count, so 28-day, weekly and monthly totals will mix corrected and uncorrected counts until those days age out.
