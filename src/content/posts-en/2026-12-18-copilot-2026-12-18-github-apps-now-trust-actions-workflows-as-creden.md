---
title: "GitHub Apps now trust Actions workflows as credentials"
description: "In public preview, GitHub Apps support workload federation so a workflow's OIDC token can replace a stored private key to obtain short-lived installation tokens."
pubDate: 2026-12-18
category: copilot
type: news
tags: [GitHub Apps, GitHub Actions, OIDC, Workload Federation, Public Preview]
source: https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/
draft: false
importance: medium
---

GitHub announced on December 18, 2026 a public preview of workload federation for GitHub Apps. A trusted GitHub Actions workflow can use its OpenID Connect (OIDC) token as a federated credential to authenticate as an app, which reduces the need to store and rotate app private keys in Actions secrets.

## How it works

Previously, workflows using a GitHub App had to store and rotate the app's private key. Now the workflow's OIDC token is exchanged at runtime for a short-lived installation access token.

1. An organization owner or app manager creates a workload federation policy on the GitHub App, specifying the repository, workflow file, branch, and event types.
2. The workflow uses `actions/create-github-app-token` v3.5.0 or later, provides the app's `client-id`, omits `private-key`, and grants `id-token: write`.
3. When a run matches a policy, the action issues an installation access token through its `token` output, limited to the permissions and repositories granted to the app installation.
4. After migrating all workflows, remove the static secret from Actions secrets.

Each app can have up to 10 policies, and each policy trusts one workflow file in one repository on one branch.

## Limits of the preview

- Only private GitHub Apps installable on their owning organization are supported, and only workflows in that same organization.
- GitHub Actions is the only issuer for now. More flexible policy configurations and additional trusted issuers are planned.
