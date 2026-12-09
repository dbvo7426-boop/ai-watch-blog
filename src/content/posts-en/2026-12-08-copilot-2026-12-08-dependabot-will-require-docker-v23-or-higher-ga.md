---
title: "Dependabot self-hosted runners will require Docker 23+"
description: "From February 1, 2027, Dependabot updates on self-hosted runners that use Docker need Docker Engine 23.0.0 or higher; older versions will fail."
pubDate: 2026-12-08
category: copilot
type: news
tags: [GitHub, Dependabot, Docker, Self-hosted runners]
source: https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/
draft: false
importance: medium
---

Starting February 1, 2027, Dependabot updates on self-hosted runners that use Docker will require Docker Engine 23.0.0 or higher, which was released in February 2023.

## Details

- **Impact:** Dependabot jobs on older Docker versions will fail once the requirement takes effect.
- **Air-gapped instances:** if you manually pull Dependabot images, the machine doing so must also run Docker 23.0.0 or higher.
- **Action needed:** check the Docker Engine version on your runners and upgrade if necessary.
- **Actions Runner Controller:** if you use `dind` mode, check your `docker:dind` image version. The chart's default unpinned tag already meets the requirement.

GitHub links to its self-hosted runner requirements and the GitHub Enterprise Server runner requirements for more detail.
