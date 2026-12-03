---
title: "GitHubの課金利用レポートとAPIが変更、トークン数・ユーザーID列・24か月制限"
description: "AI利用REST APIにモデル別トークン数が追加され、利用レポートにuser_id列が加わり、課金利用レポートAPIは2027年1月1日から過去24か月分に限定されます。"
pubDate: 2026-12-02
category: copilot
type: news
tags: [GitHub Copilot, 課金, REST API, 利用レポート, AIクレジット]
source: https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/
draft: false
importance: medium
---

GitHubは2026年12月2日、課金利用データに関する3つの関連する変更を発表しました。

## AI利用REST APIにモデル別トークン内訳

エンタープライズ、組織、ユーザーの各AIクレジット利用エンドポイントがトークン数を返すようになりました。

- `GET /enterprises/{enterprise}/settings/billing/ai_credit/usage`
- `GET /organizations/{org}/settings/billing/ai_credit/usage`
- `GET /users/{username}/settings/billing/ai_credit/usage`

追加フィールドは料金や割引を反映しない生のカウントで、`tokenInput`、`tokenOutput`、`tokenImageInput`、`tokenImageOutput`、`tokenCacheRead`、`tokenCacheWrite`(拡張キャッシュ作成を除く)です。定義はAI利用レポートと同じで、期間・ユーザー・モデルの既存フィルターも使えます。権限は変わらず、Copilot Business/Enterpriseの管理者とCopilot個人向けのユーザーが取得できます。

トークン数は原則として2026年12月1日の利用分から記録されます。早期アクセスの顧客には、それ以前の部分的なデータがある場合があります。記録開始前の期間ではトークンのフィールドは`0`を返すため、それ以前の詳細は課金設定のAI利用レポートをダウンロードして確認してください。

## 利用レポートに新しいuser_id列

`username`の隣に`user_id`列が追加されました。利用を発生させたアカウント(ボットを含む)のIDが入り、アカウントに紐づかない利用では空になります。削除済みアカウントの利用の特定、ユーザー名変更後の利用の追跡、監査ログのイベントとの突き合わせに使えます。

- `username`より後ろの列がすべて1つ右にずれたため、列位置で読むスクリプトはヘッダー名で読むよう修正が必要です。
- 異なる削除済みアカウントの利用は、1行にまとめられず別々の行で表示されます。
- 金額の計算方法は同じですが、行ごとの丸めにより合計の末尾の桁がわずかに変わる場合があります。
- 対象は、詳細利用レポート、AI利用レポート、プレミアムリクエスト利用レポート、およびREST APIで作成するエクスポートで、すべてのEnterprise Cloudアカウント種別とTeamの単独組織が対象です。要約利用レポートは変わりません。

## 課金利用レポートAPIは過去24か月に限定

2027年1月1日から、Get billing usage report REST APIは過去24か月分のデータのみを返します。AIクレジットやプレミアムリクエストの利用レポートなど、他の課金利用レポートのエンドポイントの保持期間に揃えるものです。全プランのユーザーと組織、データレジデンシーを含むEnterprise Cloudのエンタープライズが対象です。それより古いデータが必要な場合は、2027年1月1日までにエクスポートしてください。
