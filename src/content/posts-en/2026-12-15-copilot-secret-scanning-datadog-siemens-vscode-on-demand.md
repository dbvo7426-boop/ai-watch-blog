---
title: "Secret scanning updates: Datadog and Siemens detectors, on-demand scanning in VS Code Chat"
description: "Secret scanning adds Datadog v2 application key and Siemens code token detectors, and on-demand secret scanning expands to VS Code Chat in public preview."
pubDate: 2026-12-15
category: copilot
type: news
tags: [Secret Scanning, GitHub Copilot, VS Code, Security]
source: https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/
draft: false
importance: medium
---

GitHub announced two secret scanning updates on December 15, 2026.

## New detectors: Datadog and Siemens

Secret scanning now alerts you when it finds these secret types:

- Datadog v2 application keys (`datadog_app_key`)
- Siemens code tokens (`siemens_code_token`)

Partner alerts notify the secret's issuer when a secret is found in a public repository. User alerts notify the repository's users. The detectors are free for public repositories. For organization-owned private and internal repositories, they require GitHub Secret Protection. (Source: [Datadog and Siemens announcement](https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/).)

## On-demand secret scanning in VS Code Chat

On-demand secret scanning now works in VS Code Chat's Copilot harness sessions, joining Copilot CLI, the Copilot app, and supported Copilot SDK integrations. It is a public preview in VS Code 1.149. Running `/security-review` uses GitHub's secret detection model to find credentials without a recognizable format, such as passwords.

- **Enable:** turn on the `chat.copilot.securityReview.secretDetection.enabled` setting. It applies to new and resumed sessions, and your organization must allow preview features.
- **Timeline:** it stays opt-in until January 29, 2027. On that date it becomes generally available and runs by default during `security-review` requests in the listed surfaces. SDK integrations must meet the authentication requirements from the earlier on-demand announcement.
- **Scope:** it scans the changes under review, not repository history, and does not run on unrelated chat requests.

## Cost

Scans use Secret Protection AI Credits. Estimated per scan, for one to five files of up to 1 MiB each:

- On-demand `security-review` (VS Code Chat, Copilot CLI, Copilot app, Copilot SDK): 2–10 credits (about $0.02–$0.10 USD).
- Copilot code review at Balanced or Max effort: 2–10 credits (about $0.02–$0.10 USD).
- Copilot code review at Lite effort: no secret scanning, so no credits. Other code review charges still apply.

Consumption depends on content volume and file count, not on the number of secrets found, and actual usage can fall outside these ranges.
