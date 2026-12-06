---
title: "Copilotの利用状況メトリクスAPI、ユーザー別レポートにプルリクエスト活動を追加"
description: "ユーザー単位の1日・28日レポートに、作成・レビュー・マージしたPR数とCopilot関与分が含まれるようになりました。"
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Copilot, 利用状況メトリクス, REST API, プルリクエスト]
source: https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/
importance: medium
---

Copilot利用状況メトリクスAPIのユーザー単位の1日・28日レポートに、エンタープライズと組織向けのプルリクエスト活動が追加されました。各ユーザーの行には `pull_requests` オブジェクトが含まれ、ユーザーが作成・レビュー・マージしたPRの数と、そのうちCopilotクラウドエージェントやCopilotコードレビューが関わった数がわかります。

**`pull_requests` のフィールド**

- `total_created`: その日にユーザーが作成したPR数。Copilotクラウドエージェントが作成したPRは、エージェントを起動したユーザーの分として数えます。
- `total_created_by_copilot`: `total_created` のうち、ユーザーのためにCopilotクラウドエージェントが作成した分。
- `total_reviewed`: その日にユーザーがレビューしたPR数(自分のPRを除く)。
- `total_reviewed_by_copilot`: その日にCopilotコードレビューがレビューした、ユーザーのPR数。
- `total_merged`: その日にマージされたユーザーのPR数。
- `total_merged_created_by_copilot`: `total_merged` のうち、Copilotクラウドエージェントが作成した分。
- `total_merged_reviewed_by_copilot`: `total_merged` のうち、Copilotコードレビューがレビューした分。

**意義**

これまでPRのメトリクスは、エンタープライズ・組織・リポジトリ単位の集計レポートでしか取得できませんでした。ユーザー別の数値により、別々のAPI呼び出しを組み合わせなくても、ユーザーやチーム間でスループットやCopilot支援の作業を比較できます。

**アクセス権**

エンタープライズオーナー、請求マネージャー、組織オーナー、および「View Organization Copilot Metrics」または「View Enterprise Copilot Metrics」権限を持つカスタムロールのユーザーが閲覧できます。Copilot利用状況メトリクスのポリシーを有効にする必要があります。

**注意点**

- その日にCopilotを使ったユーザーのみがレポートに表示されます。
- Copilotクラウドエージェント以外のボットによるPRはユーザーに紐づかないため、ユーザー別の合計がエンタープライズや組織の合計より少なくなることがあります。
- レビュアーが2人いるPRは各レビュアーに1件ずつ数えられるため、`total_reviewed` の合計が集計値を上回る場合があります。
- PR活動がないユーザーは0で表示されます。
- マージまでの中央値は含まれず、エンタープライズ・組織・リポジトリのレポートでのみ取得できます。
