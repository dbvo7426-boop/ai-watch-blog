---
title: "GitHub.com notifications become more predictable from December 1, 2026"
description: "A week-long migration changes how subscriptions, team mentions and notification reasons work on GitHub.com. No action is required."
pubDate: 2026-11-24
category: copilot
type: news
tags: [GitHub, Notifications, GitHub.com]
source: https://blog.github.com/changelog/2026-11-24-more-predictable-notifications-on-github-com/
draft: false
importance: medium
---

GitHub announced that it will migrate notifications on GitHub.com over one week starting December 1, 2026, to make subscription behavior more predictable. No action is required, and the changes do not apply to GitHub Enterprise Server.

**What changes**

- **Routine activity no longer resubscribes you.** After you manually unsubscribe, actions such as commenting, submitting reviews, changing thread state or merge queue activity leave you unsubscribed. Being mentioned, assigned or asked to review still resubscribes you.
- **Team mentions follow current membership.** Removing a team mention or leaving the team stops future notifications from that mention. Joining a team enables notifications for future activity on threads that already mentioned it.
- **Removing a mention does not end other notifications.** You stay subscribed if another reason, such as a comment or an assignment, still applies.
- **The Subscriptions page shows only manual subscriptions.** Notifications caused by authorship, comments, assignments, mentions or review requests are managed in the notification inbox.
- **Notification reasons follow a fixed priority:** mention, team mention, assign, review requested, comment, manual, author, state change, subscribed. For issues, assign ranks highest. Filters or automations that depend on reasons may need review.
- **Email headers list all applicable reasons**, such as "mention" and "subscribed".
- **Security advisory team mentions show "team mention"** instead of "commented".

**What stays the same**

Notification settings, watched repositories, custom thread subscriptions and notifications already delivered are unchanged.

If you rely on notification filters or email rules keyed to reasons, check them during the rollout week.
