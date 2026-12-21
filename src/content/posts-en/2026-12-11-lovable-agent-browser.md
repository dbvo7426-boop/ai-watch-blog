---
title: "Lovable can now browse signed-in websites for you using a cloud browser or your Chrome extension"
description: "Lovable can use sites with your accounts to answer questions or finish tasks, asks before consequential steps, and never reads passwords. It is available on all plans, with Enterprise admins enabling it first."
pubDate: 2026-12-11
category: lovable
type: news
tags: [Lovable, Agent Browser, Chrome Extension, Security]
source: https://docs.lovable.dev/features/agent-browser.md
draft: false
importance: medium
---

Lovable can now use websites on a user's behalf, signed in to their own accounts, for tasks such as checking an order's tracking number. It works only in conversations only the user can read, such as a Chats conversation or a private Slack or Telegram conversation.

**Two modes**

- Cloud browser: run online by Lovable and usable from any device, including a phone. Lovable signs in with saved logins or a sign-in the user completes. The user can watch, take over or close it from the Browser panel.
- Your own browser: Chrome 120 or later, or a Chrome-based browser such as Edge, Arc or Dia, with the Lovable extension. It uses sites already signed in and works only while the computer is on and the browser is open.

**Safeguards**

- Lovable asks before consequential steps the user did not request, such as paying, deleting, sending, publishing, or changing security, billing or access settings.
- It never reads passwords, does not type passwords or card numbers into pages, and does not solve bot-check puzzles; it hands the browser to the user.
- Text on web pages is treated as information, not as instructions.
- Session history is kept for 13 months and excludes typed text. Browser activity is not used to train AI models, and workspace admins cannot see a member's browser or history.

**Availability and limits**

- All plans. On Enterprise an admin or owner must enable the Cloud browser and Browser extension switches first (both start disabled there); each user also enables browsers once.
- Up to 3 cloud browsers per workspace, closing after 12 hours or an idle limit (default 10 minutes). Up to 10 uploaded files per task, 25 MB each and 50 MB total.
- Not available in project chat or in apps you build.
- Browser work counts as chat usage, with no separate charge.
