---
title: "GitHub to reject OAuth redirect URIs with fragments from February 1, 2027"
description: "OAuth authorization requests whose redirect URI contains a URL fragment will be rejected for OAuth apps and GitHub Apps on github.com."
pubDate: 2026-11-30
category: copilot
type: news
tags: [GitHub, OAuth, GitHub Apps, Security, Deprecation]
source: https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/
draft: false
importance: medium
---

GitHub announced that starting February 1, 2027, it will reject OAuth authorization requests that use a redirect URI containing a URL fragment (the part after `#`). Developers should remove any fragment from their callback URL before that date.

**Why**

Fragments are not part of the OAuth 2.0 specification (RFC 6749, section 3.1.2.3), and they can be used to intercept an authorization code or token during a redirect.

**Who is affected**

Apps whose GitHub App or OAuth app callback URL contains a `#` fragment. The change applies to github.com on the Free, Team and Enterprise Cloud plans. It does not apply to GitHub Enterprise Server.

**Before enforcement**

Developers will see a warning in their app settings, and users signing in through an affected app will see a caution message.

Check the callback URLs of your registered apps now. GitHub Docs describe the user authorization callback URL for GitHub Apps and redirect URLs for OAuth apps.
