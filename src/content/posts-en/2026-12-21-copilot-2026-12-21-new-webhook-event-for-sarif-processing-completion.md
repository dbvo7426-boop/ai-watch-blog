---
title: "Code scanning webhook for completed SARIF uploads"
description: "A new code_scanning_analysis webhook notifies your integration when GitHub finishes processing a SARIF upload, so you no longer need to poll the API."
pubDate: 2026-12-21
category: copilot
type: news
tags: [Code Scanning, Webhooks, SARIF, Application Security, Public Preview]
source: https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/
draft: false
importance: low
---

GitHub announced on December 21, 2026 a new `code_scanning_analysis` webhook for code scanning. It tells your integration when GitHub has finished processing a SARIF upload, so you don't have to poll the API.

## What the event sends

The webhook sends a `completed` event whether processing succeeds or fails, so an integration can wait for it instead of acting on individual alerts before the upload is done.

- On success, the payload includes an API URL for the analyses from that upload. The resulting alerts are also available through the API.
- On failure, the payload includes sanitized error messages.
- For uploads from GitHub Actions, the payload includes workflow run details so you can match the upload to the run that produced it.

## Availability

It is in public preview on GitHub.com. To start, set up a webhook and subscribe to `code_scanning_analysis`. Availability on GitHub Enterprise Server is not stated in the announcement.
