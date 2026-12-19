---
title: "GitHub Enterprise Server 3.23 is now generally available"
description: "GHES 3.23 adds AI secret detection for air-gapped environments, wider malicious package detection, Dependabot cooldown, and expiring OAuth tokens."
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Enterprise Server, Security, GA]
source: https://blog.github.com/changelog/2026-12-15-github-enterprise-server-3-23-ga/
draft: false
importance: medium
---

GitHub Enterprise Server (GHES) 3.23 is generally available. Highlights from the announcement:

- **Project filters:** GitHub Projects filters can combine conditions with `OR`, explicit `AND`, and parentheses.
- **AI secret detection (public preview):** Enterprises with GitHub Secret Protection can detect unstructured secrets inside their own network, including air-gapped environments. A fine-tuned model runs on the appliance's CPU, with no GPU, hosted LLM, or outbound connection.
- **Malicious package detection:** Beyond npm, the GitHub Advisory Database now identifies known malicious packages in PyPI, Maven, RubyGems, NuGet, Go, Rust, and Composer, using malware advisories from OpenSSF's malicious-packages repository.
- **Dependabot cooldown:** By default, Dependabot waits at least three days after a version is published before opening a version update pull request. Security update pull requests open immediately.
- **Actions cache protection:** Workflows triggered by untrusted events such as `pull_request_target`, `issue_comment`, and `workflow_run` from fork pull requests get read-only cache access when running from the default branch. Trusted workflows keep read-write access.
- **OAuth token expiration (public preview):** Access tokens can expire after eight hours, with refresh tokens used to get new ones. This is opt-in for existing OAuth apps and the default for new apps. Developers can request expiring tokens with `scope=offline_access`. Before requiring expiration, all clients must support refresh tokens.
- **Redis placement:** The Redis primary can move from a shared node to a dedicated node. This does not add a disk to an existing node or use an external Redis service.

See the 3.23 release notes and download page for details. Upgrade problems should go to GitHub support.
