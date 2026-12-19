---
title: "Copilot利用状況メトリクスAPIにアプリのバージョンを追加、VS Codeエージェントの二重カウントも修正"
description: "ユーザー別のCopilot利用メトリクスに最後に確認したアプリのバージョンが加わり、VS Codeエージェントの編集は12月11日分から二重に数えられなくなりました。"
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub Copilot, 利用メトリクス, REST API, VS Code]
source: https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/
draft: false
importance: low
---

GitHubは2026年12月17日、Copilot利用状況メトリクスに関する2つの変更を発表しました。

## ユーザー別レポートにCopilotアプリのバージョン

新しいフィールド `totals_by_copilot_app.last_known_app_version` が、その日に確認されたユーザーごとの最新のアプリバージョンを示します。`app_version` と、UTCの `sampled_at` タイムスタンプが含まれます。展開状況の把握、古いバージョンを使うユーザーの特定、トラブルシューティング時の確認に使えます。

- エンタープライズおよび組織のユーザー別1日レポートと、28日ユーザー別レポートの日次レコードに含まれます。集計レポートには含まれません。
- その日にアプリのバージョンが確認されなかった場合、フィールドはnullまたは省略されます。過去分の補完はありません。
- エンタープライズオーナー、エンタープライズ課金マネージャー、組織オーナー、`View Copilot Metrics` を付与されたカスタムロールのユーザーが参照できます。Copilot利用メトリクスのポリシーを有効にする必要があります。

## VS Codeエージェント数の修正

VS CodeでのCopilotエージェント活動が二重に数えられていたバグが修正されました。開発者の実際の利用や課金には影響せず、変わるのはメトリクスの計算のみです。

- 修正前は、エージェントの編集が `agent_edit` と `chat_panel_agent_mode` の両方で数えられ、一部の編集はプロンプトとしても数えられていました。
- 2026年12月11日分のレポートから、編集は `agent_edit` のみで1回数えられます。`chat_panel_agent_mode` の `loc_added_sum`、`loc_deleted_sum`、`user_initiated_interaction_count` と、全体の合計値は減少します。
- 原因は、2026年9月中旬にVS CodeのエージェントモードがCopilot SDKに移行し、SDK経由と既存の編集テレメトリの両方で編集が報告されたことです。現在はSDKのみから数えられ、JetBrains IDEやVisual Studioと同じ方式になりました。
- 過去のデータは修正されません。9月中旬から12月10日までのレポートには二重カウントが残るため、該当日が期間から外れるまで、28日・週次・月次の合計には修正済みと未修正の値が混在します。
