---
title: "Kiro Crew 0.16.0 adds per-bot Souls, Do Not Disturb and Approve for me, with several breaking changes"
description: "Each bot can have its own Soul, notifications can be held, and Kiro Agent can approve routine actions. Overnight auto-updates, stricter shell auto-approve patterns and default private-network browser access change on upgrade."
pubDate: 2026-12-17
category: kiro
type: news
tags: [Kiro, Kiro Crew, Approve for me, Release]
source: https://kiro.dev/changelog/crew/0-16/
draft: false
importance: medium
---

Kiro released Crew 0.16.0 on December 17, 2026.

**New**

- Per-Bot Soul: each Bot can have its own Soul that sets how it talks, overriding the reply style in Settings (the reply language still applies).
- Do Not Disturb: holds notifications on every device for a set time or until turned off. Critical notifications, approvals and failed or question-asking chats still come through. A separate option quiets routine turns in chats opened by Bots and scheduled jobs.
- Approve for me: in dashboard chats on the bundled Kiro Agent engine, Kiro Agent can approve routine actions itself and asks when unsure. Crew's deny rules apply first, and the setting resets to off after a gateway restart.
- Work account sign-in through identity providers such as Okta and Entra ID, shown only when sign-in can return to a browser on the same computer and hidden on gateways restricted to Company SSO.
- Local apps using the Crew API can keep their own conversations, follow events and cancel their own turns. They can see tool approvals but not answer them.

**Breaking changes and upgrade notes**

- Ready updates install overnight on `cli.sh` installs and the desktop app; turn off Update overnight in Settings > About. An existing `auto_update: false` no longer disables it.
- Shell auto-approve patterns approve only the commands they name, so broad patterns may prompt more.
- Script cron jobs: `ctx.call_tool` calls stop when deny rules or governance policy would block them, so unattended jobs may fail.
- Installed apps are read-only to agents.
- Pages in Kiro's Chromium can reach private-network addresses by default; disable under Settings > Security > Browser. Loopback and cloud metadata addresses stay blocked.
- `memory.lesson_origin_gate` defaults to `enforce`: lessons learned only from turns no person sent are stored as findings, not standing rules.
- Proxies with unsupported schemes such as SOCKS now fail instead of connecting directly.
- Kiro Cloud Sessions profiles are removed, and some settings moved.
