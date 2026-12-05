---
title: "SHA-256 Git repositories are now in public preview on GitHub"
description: "Repositories can be created with SHA-256 instead of SHA-1 on github.com and GitHub Enterprise Cloud with data residency."
pubDate: 2026-12-03
category: copilot
type: news
tags: [GitHub, Git, SHA-256, Repositories, Public Preview]
source: https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/
draft: false
importance: medium
---

Support for Git repositories that use SHA-256 is now in public preview on github.com and GitHub Enterprise Cloud with data residency.

**Background**

Git has traditionally used SHA-1, which has known weaknesses. SHA-256 repositories have been available since Git 2.30 (December 2020) and are slated to become the default for new repositories in Git 3.0.

**How it works**

- When creating a repository, choose SHA-1 or SHA-256 in the web interface or through the GitHub API.
- The choice cannot be changed later, and existing repositories stay on SHA-1.
- Git automatically uses the repository's hash algorithm when you clone it.
- SHA-256 object IDs are 64 hexadecimal characters, compared with 40 for SHA-1.

**Before you switch**

- Use Git 2.30 or later.
- Confirm that other Git implementations, such as libgit2, support SHA-256.
- Update tooling to handle both ID lengths.
- The REST API can report a repository's hash algorithm.

Feedback goes to the SHA-256 repositories community discussion.
