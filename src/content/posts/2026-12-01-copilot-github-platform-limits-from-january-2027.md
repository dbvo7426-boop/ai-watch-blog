---
title: "GitHub、2027年1月5日から組織・エンタープライズにプラットフォーム上限を導入"
description: "ユーザー数・チーム数・組織数に対するソフト/ハード上限が、2027年1月5日からgithub.comとghe.comのEnterprise Cloudで適用されます。"
pubDate: 2026-12-01
category: copilot
type: news
tags: [GitHub, Enterprise Cloud, プラットフォーム上限, ガバナンス]
source: https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/
draft: false
importance: medium
---

GitHubは2027年1月5日から、エンタープライズと組織の主要機能にプラットフォーム上限を導入します。GitHubによると、目的はプラットフォームの安定性、可用性、パフォーマンスの維持です。

**上限値(ソフト / ハード)**

| 項目 | ソフト上限 | ハード上限 |
|---|---|---|
| 組織あたりのユーザー数 | 25,000 | 50,000 |
| 組織あたりのチーム数 | 25,000 | 50,000 |
| エンタープライズあたりの組織数(Enterprise Cloud) | 500 | 1,000 |
| エンタープライズあたりのユーザー数(Enterprise Cloud) | 50,000 | 100,000 |

**上限の仕組み**

- **ソフト上限:** 上限に近づくと、管理者にアプリ内バナーとメール通知で対応の案内が表示されます。
- **ハード上限:** 既存の組織、ユーザー、チーム、リソースが削除されることはありません。ただし、メンバーの追加や組織の作成など利用量が増える操作は、使用量が上限を下回るまでブロックされる場合があります。
- **監査ログ:** ソフト上限・ハード上限に達した時点でエントリが記録されます。

**すでに上限を超えている利用者**

変更の適用時点で標準上限を超えている組織やエンタープライズには、現在の利用状況に基づくカスタム上限が設定される場合があります。利用が中断されないよう、アカウントチームと調整することになります。

**対象範囲**

github.comのFree、Team、Enterprise Cloudの各プラン、およびデータレジデンシー対応のghe.com Enterprise Cloudが対象です。GitHub Enterprise Serverは対象外です。
