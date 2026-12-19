---
title: "npm to end direct publishing with bypass-2FA tokens on February 28, 2027"
description: "npm will automatically expire all bypass-2FA granular access tokens with direct-publishing access on February 28, 2027. Trusted publishing and staged publishing remain."
pubDate: 2026-12-14
category: copilot
type: news
tags: [npm, supply chain security, 2FA, trusted publishing]
source: https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/
draft: false
importance: high
---

npm is targeting **February 28, 2027** to end direct publishing with granular access tokens (GATs) that bypass two-factor authentication (2FA). On that date, npm will automatically expire all bypass-2FA GATs that have direct-publishing access.

## Options for affected workflows

- **Trusted publishing:** switch to it to keep publishing directly from CI.
- **Staged publishing with a new bypass-2FA GAT:** the workflow uses a new token, and a maintainer approves each release with 2FA.
- **Direct publishing with 2FA:** this remains available.

## What to do

Maintainers who publish from CI with bypass-2FA tokens should pick one of the options above before the deadline, because the tokens will expire automatically. A GitHub Community discussion outlines the npm migration roadmap, including planned improvements to staged and trusted publishing, and offers a place to share migration blockers. Details such as how to generate replacement tokens are not covered in the announcement.
