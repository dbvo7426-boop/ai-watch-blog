---
title: "Gemini API、マネージドエージェントに永続環境とテンプレートを追加。base_environmentは1月15日に廃止"
description: "エージェントが専用のサンドボックスを持ち、やり取りをまたいで使い続けられるようになった。複数の利用者向けにはバージョン管理できるテンプレートを用意。従来のbase_environmentは移行が必要。"
pubDate: 2026-12-22
category: gemini
type: news
tags: [Gemini API, エージェント, 開発者向け]
source: https://ai.google.dev/gemini-api/docs/changelog
draft: false
importance: medium
---

Googleは、Gemini APIのマネージドエージェントに新しい構成方法を追加しました。あわせて、従来の指定方法の廃止日を示しています。

**追加された機能**

- **永続環境を持つエージェント**: `environment`を指定して作ると、エージェント専用のサンドボックスが用意され、やり取りをまたいで自動的に再利用されます。エージェントを削除すると、環境も削除されます。
- **Agent templates**: バージョン管理できるエージェントのひな形です。
- **更新用のAPI**: 既存のエージェントを`PATCH`で更新できます。

いずれも`v1beta`での提供です。

**廃止される機能**

- `Agent.base_environment`は非推奨となり、2027年1月15日に削除される予定です。
- それまでは既存の呼び出しも動作しますが、同じ作成リクエストで`environment`や`template`と併用することはできません。

**移行先の選び方**

- 1人の利用者が使い続けるエージェントは`environment`に移行します。
- 複数の利用者や顧客が使うエージェントは、利用者ごとに環境を分けられるAgent templatesへの移行が推奨されています。
