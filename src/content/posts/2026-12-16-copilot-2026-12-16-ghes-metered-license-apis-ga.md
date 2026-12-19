---
title: "GitHub Enterprise ServerのライセンスをREST APIでダウンロード可能に"
description: "Enterpriseオーナーが、最新の従量課金型GitHub Enterprise ServerライセンスをREST APIでダウンロードできるようになりました。"
pubDate: 2026-12-16
category: copilot
type: news
tags: [GitHub Enterprise Server, REST API, ライセンス, 一般提供]
source: https://blog.github.com/changelog/2026-12-16-ghes-metered-license-apis-ga/
draft: false
importance: low
---

GitHub Enterpriseのオーナーが、最新の従量課金型GitHub Enterprise ServerライセンスをREST APIでダウンロードできるようになりました。Webサイトにアクセスしたり、ライセンス参照を指定したりせずに、ライセンスの取得を自動化できます。

## 利用できる人

github.comとghe.comで、Enterpriseオーナー、課金マネージャー、カスタムのEnterprise権限`billing-read`または`billing-write`を持つユーザーが利用できます。

## 制限

このAPIは既存のライセンスファイルをダウンロードするだけで、ライセンスの作成や更新は行いません。詳しくは、GitHub Enterprise Serverライセンスのダウンロードに関するドキュメントと、REST APIのライセンスエンドポイントを参照してください。
