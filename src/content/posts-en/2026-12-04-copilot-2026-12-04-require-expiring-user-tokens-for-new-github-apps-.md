---
title: "New GitHub Apps and OAuth apps will require expiring user tokens from January 5, 2027"
description: "Newly registered apps lose the option to opt out of user token expiration; access tokens last eight hours and use refresh tokens."
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Apps, OAuth, Security, Access Tokens]
source: https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/
importance: medium
---

Starting January 5, 2027, newly registered GitHub Apps and OAuth apps support only expiring user access tokens. Tokens issued before that date are not affected.

**Background**

Expiring tokens were already the default for new apps, but developers could opt out during registration and issue user tokens that never expire. A non-expiring token stays valid until revoked, so a leaked token could be used indefinitely. Requiring expiration limits that exposure for every new app.

**What changes for new apps**

- The option to opt out of user token expiration is removed from registration.
- User access tokens expire after eight hours.
- The app uses the refresh token it receives to obtain a new access token without asking the user to sign in again.

**Existing apps**

The changelog does not describe changes to apps registered before January 5, 2027; it says only that tokens already issued are unaffected and that the change applies to newly registered apps.

**What developers should do**

If you are building a new app, confirm that your app or authentication SDK supports the refresh token flow before you register it.

**Scope**

The change applies to GitHub.com and GHE.com from January 5, 2027. See Refreshing user access tokens (GitHub Apps authentication) and the Expiring access tokens section of Authorizing OAuth apps in GitHub Docs.
