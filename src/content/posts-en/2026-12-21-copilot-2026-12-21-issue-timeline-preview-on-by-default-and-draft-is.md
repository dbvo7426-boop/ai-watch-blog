---
title: "Issue timeline preview on by default and draft issue status"
description: "The focused issue timeline preview becomes the default on github.com for all plans, and issue statuses gain a draft state with a merge status field on repository boards."
pubDate: 2026-12-21
category: copilot
type: news
tags: [GitHub Issues, Issue Timeline, Draft Issues, Repository Boards, Public Preview]
source: https://blog.github.com/changelog/2026-12-21-issue-timeline-preview-on-by-default-and-draft-issue-status/
draft: false
importance: low
---

GitHub announced on December 21, 2026 that the focused issue timeline public preview is now on by default on github.com for all plans, rolling out to all users over the following week. It also improved the issue statuses and repository boards public preview.

## Focused issue timeline

- The timeline loads more comments and key updates up front, making it easier to find mentions from other issues and pull requests. The full issue history stays in the Activity panel.
- The "Load more" button appears about 45% less often than before.
- Issue transfers, title changes, locks and unlocks, conversions to discussions, and comment deletions are back in the timeline.
- The "Mentioned in" block lists all issues and pull requests that reference the issue.
- Project changes, parent or sub-issue changes, milestone changes, issue type or field changes, and pinning or unpinning now appear only in the Activity panel. Current values still show on the issue.
- Fixes: layout and rendering issues while loading, "Unhide" available right after hiding a comment without a refresh, and Activity panel comments now match the timeline's header styling.

To opt out, choose "Turn off Issue timeline preview" from the menu at the top of an issue's conversation, or turn off "New issue timeline" in Feature preview.

## Draft status and repository boards

- Issues can be marked as drafts while still being refined, signaling they are not ready to pick up. Agents can create draft issues for you to review before work begins. On repository boards, the Draft column is collapsed by default.
- A new merge status field shows a pull request's state on the board, such as merge conflicts, awaiting approval, or ready to merge. It appears by default on new repository saved views and can be toggled in the Fields menu.
- Board items can be sorted by issue fields such as Priority, swimlane groups for items without a field value appear at the bottom, and cards show a blocked indicator when another issue blocks them.

GitHub collects feedback in community discussions for the issue timeline and for issue statuses and repository boards.
