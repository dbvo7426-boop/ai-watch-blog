---
title: "Secret scanning: custom pattern dry runs via REST API, plus a Lightfield detector"
description: "Start, monitor and cancel custom pattern dry runs through the REST API. Secret scanning also detects Lightfield API keys and excludes non-secret Google Cloud SDK keys."
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, Secret scanning, REST API, Security]
source: https://blog.github.com/changelog/2026-12-08-manage-custom-pattern-dry-runs-via-rest-api/
draft: false
importance: low
---

GitHub made two secret scanning updates on December 8, 2026: REST API control of custom pattern dry runs, and expanded detector coverage.

## Dry runs via REST API

- **Batch size:** one request can dry run up to 100 unpublished custom patterns. If any pattern fails validation, the whole batch does not start.
- **Repository scope:** organization dry runs scan all eligible repositories or up to 10 you select. Enterprise dry runs require 1 to 10 selected eligible repositories. All selected repositories must have secret scanning enabled.
- **Endpoints (generally available):** `POST .../secret-scanning/custom-patterns/dry-runs` starts a run, `GET .../dry-runs/{dry_run_id}` returns status and per-pattern match counts, and `DELETE .../dry-runs/{dry_run_id}` requests cancellation of an active run.
- **Results:** per-pattern results include status, match counts and whether the result limit was reached. Pattern list endpoints now include the latest dry-run metadata and support a `dry_run_status` filter.
- **Notifications:** the user who started a run gets a completion email. For webhooks, subscribe to the `secret_scanning_custom_pattern` event and handle the `bulk_dry_run_completed` action.
- **Access:** repository administrators, organization owners and organization security managers manage dry runs at their scope. Enterprise endpoints are for enterprise owners or enterprise security managers who can also manage secret scanning in the owning organizations, and require a classic personal access token with the `admin:enterprise` scope; fine-grained tokens and GitHub Apps are not supported.
- **Requirements:** custom patterns need organization-owned repositories on GitHub Team or GitHub Enterprise with GitHub Secret Protection enabled. Publishing a custom pattern is still done in the UI.

## Detector changes

- **New detector:** Lightfield API keys (`lightfield_api_key`) are now detected.
- **Fewer false positives:** the Google API key detector (`google_api_key`) now excludes non-secret API keys published in Google Cloud SDK tooling.
- **Availability:** free for public repositories. For organization-owned private and internal repositories, GitHub Secret Protection is required.
