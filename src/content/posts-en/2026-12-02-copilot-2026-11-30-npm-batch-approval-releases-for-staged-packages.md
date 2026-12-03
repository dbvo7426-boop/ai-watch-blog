---
title: "npm adds batch approval for staged package releases"
description: "Staged Publishing Plans can bundle one staged version per package and release them all with a single 2FA approval."
pubDate: 2026-11-30
category: copilot
type: news
tags: [npm, Supply Chain Security, Staged Publishing, 2FA, Monorepo]
source: https://blog.github.com/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/
draft: false
importance: medium
---

GitHub announced that npm's Staged Publishing Plans now let package maintainers bundle multiple staged versions, up to one version per package, into a single batch. The batch is released with one two-factor authentication (2FA) approval, tied to the exact packages and versions shown at approval time.

**Why it matters**

- Previously, each release needed its own 2FA challenge, so a monorepo release with many packages required one per package and version.
- Packages could also publish before their dependencies, which could break installs in the middle of a release.

**Direction**

GitHub says the feature moves staged publishing closer to being a mandatory fallback for monorepo publishers who use access tokens granted bypass-2FA. No date for any such requirement was disclosed.

Details are in the npm documentation on staged publishing, and discussion happens in the GitHub Community npm category.
