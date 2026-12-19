---
title: "Download GitHub Enterprise Server licenses with the REST API"
description: "Enterprise owners can now download the latest metered GitHub Enterprise Server license through the REST API."
pubDate: 2026-12-16
category: copilot
type: news
tags: [GitHub Enterprise Server, REST API, Licensing, GA]
source: https://blog.github.com/changelog/2026-12-16-ghes-metered-license-apis-ga/
draft: false
importance: low
---

GitHub Enterprise owners can now download the latest metered GitHub Enterprise Server license through the REST API. This automates license retrieval without visiting the website or providing a license reference.

## Who can use it

Enterprise owners, billing managers, and users with the custom enterprise `billing-read` or `billing-write` permission, on github.com and ghe.com.

## Limits

The API only downloads an existing license file. It does not create or renew a license. See the documentation on downloading a GitHub Enterprise Server license and the REST API licensing endpoints.
