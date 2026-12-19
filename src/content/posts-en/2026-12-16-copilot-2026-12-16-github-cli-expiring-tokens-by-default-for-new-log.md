---
title: "GitHub CLI now issues expiring tokens by default for new sign-ins"
description: "Starting with GitHub CLI 2.108, gh auth login through the browser device flow requests short-lived OAuth tokens that the CLI refreshes automatically."
pubDate: 2026-12-16
category: copilot
type: news
tags: [GitHub CLI, OAuth, Security, Tokens]
source: https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/
draft: false
importance: medium
---

Starting with GitHub CLI 2.108, signing in with `gh auth login` through the browser-based OAuth device flow requests short-lived, expiring OAuth access tokens by default. The CLI refreshes them automatically, so you stay signed in while limiting how long a leaked token stays usable. Expiring tokens were an opt-in feature from October 2026. The actual token lifetime is undisclosed in the announcement.

## What to do

- **Existing credentials** do not change automatically. GitHub recommends running `gh auth logout` and then `gh auth login`. The `--expiring` flag is no longer needed.
- **Git over HTTPS:** run `gh auth setup-git` so GitHub CLI acts as your credential helper and can refresh tokens for Git. Git 2.46 or later is recommended so credential-caching helpers don't store expiring tokens.
- **Scripts and extensions:** call `gh auth token` when you need the token instead of caching it. The CLI can refresh its own copy, but not one your script saved.

## Availability and scope

- Available on github.com, ghe.com, and GitHub Enterprise Server 3.23 and later. Earlier GHES versions fall back to a non-expiring token.
- Applies only to new OAuth sign-ins. Tokens you supply yourself are unaffected.
- To opt out, use `gh auth login --no-expiring` or set `expiring_credentials` to `disabled` in the CLI configuration. The `--expiring` flag is deprecated.

For feedback and troubleshooting, see the pinned expiring tokens issue in the cli/cli repository.
