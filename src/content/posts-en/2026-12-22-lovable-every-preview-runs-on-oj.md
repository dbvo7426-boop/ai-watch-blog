---
title: "Lovable finishes moving every preview from Vite to OJ, its open-source Rust dev server"
description: "OJ is one Rust binary with built-in TypeScript compile, type check and lint. Lovable reports median first contentful paint of 9.1 s versus 16.5 s on Vite and median memory of 409 MiB versus 933 MiB. OJ is MIT licensed."
pubDate: 2026-12-22
category: lovable
type: news
tags: [Lovable, OJ, Rust, Vite, Dev server, Open source]
source: https://lovable.dev/blog/every-preview-runs-on-oj
draft: false
importance: medium
---

Lovable said every preview now runs on OJ, its Rust-native dev server, completing the migration from Vite. OJ also builds Lovable's own app.

**Rollout**

- Shipped behind a flag: internal users first, then 10% of users in late October, 50% in early November, then everyone.
- Paused twice: at 10% some previews showed stale code, and at 50% one kind of TanStack Start app failed to hydrate.

**How OJ works**

- One Rust binary that compiles TypeScript and JSX with Oxc, keeps a module graph and caches results. Median module response is 0.2 ms and p95 is 4.2 ms.
- Embeds V8 and the Deno runtime, so Node, Bun or Deno need not be installed. A Lovable app runs as 2 processes instead of 6, and the binary grew from about 30 MB to about 98 MB.
- Simple React apps can boot without a JavaScript engine (first page in roughly 27 to 39 ms in the fastest cases). Configs that need JavaScript start the engine, pushing boot to 385 to 649 ms.
- Includes a type checker (`oj typecheck`) and a linter (`oj lint`). Runtime `import.meta.env` values can change without restarting.

**Results reported by Lovable (production, not a controlled comparison)**

- Median first contentful paint: 9.1 s on OJ versus 16.5 s on Vite.
- p95 server time to first byte: 1.36 s versus 2.87 s.
- Median resident memory: 409 MiB versus 933 MiB.
- Hot-update median latency: 82 ms versus 157 ms.
- Production build of Lovable's app: 83 s versus 180 s in one run, and 109 s versus 134 s against Vite 8.4.0 in a later run.
- Type-aware lint: 22.4 s and 3.9 GB peak memory versus 80.5 s and 23.9 GB with tsgolint.

**Availability**

OJ is open source under the MIT license (github.com/lovablelabs/oj). Install with `brew install lovable-oj`, `cargo install oj --locked` or the AUR package `lovable-oj-bin`, then run `oj dev`. Next, Lovable apps will move from `vite build` to `oj build`, and a WebAssembly build is in development.
