---
title: "Perplexity reports faster session loading on web, iOS and Android, with median web load down 15%"
description: "Lazy history loading, a separate metadata endpoint, hover prefetching and virtualization cut web median session load from 1.34 s to 1.14 s. iOS tap-to-position fell from 4,675 ms to 1,275 ms in tests."
pubDate: 2026-12-23
category: perplexity
type: news
tags: [Perplexity, Performance, Search, Computer, Engineering]
source: https://www.perplexity.ai/hub/blog/how-perplexity-made-sessions-faster
draft: false
importance: low
---

Perplexity described how it sped up session loading and rendering, mainly for its Search and Computer products.

**Changes**

- Only one page of history loads at first, with older pages fetched on scroll. A new `entry-metadata/` endpoint serves sources, files and usage separately.
- Session data prefetches after about 100 ms of hovering over a sidebar item (skipped on data-saving and slow connections), and Search and Computer routes preload session data before the app mounts.
- Workflow entries are virtualized as a group, re-renders were reduced, and a Safari style-recalculation problem in a scroll component was fixed.
- iOS uses larger history batches and requests the session earlier on tap. Android reuses unchanged workflow steps.

**Reported results**

- Web median session load for signed-in users: 1.34 s to 1.14 s (15% lower). In-app navigation: 860 ms to 545 ms (37% lower).
- Web p95 session blocking: 3.35 s to 2.65 s. WebKit median frame gap: 119 ms to 13 ms.
- Computer median session-loaded: 2,063 ms to 1,618 ms.
- iOS median tap-to-position: 4,675 ms to 1,275 ms. Android aggregate processing: 34.1 s to 8.0 s.

The changes shipped behind feature flags with held-out experiments. A general availability date is undisclosed, and the mobile figures come from simulator and device tests rather than broad production rollout.
