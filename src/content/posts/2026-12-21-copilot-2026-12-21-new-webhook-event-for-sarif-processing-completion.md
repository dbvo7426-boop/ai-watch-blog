---
title: "完了したSARIFアップロード向けのコードスキャンWebhook"
description: "新しいcode_scanning_analysis Webhookが、GitHubによるSARIFアップロードの処理完了を連携先に通知します。APIのポーリングは不要になります。"
pubDate: 2026-12-21
category: copilot
type: news
tags: [コードスキャン, Webhook, SARIF, アプリケーションセキュリティ, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/
draft: false
importance: low
---

GitHubは2026年12月21日、コードスキャン向けの新しい`code_scanning_analysis` Webhookを発表しました。GitHubがSARIFアップロードの処理を終えたことを連携先に通知するため、APIをポーリングする必要がなくなります。

## イベントの内容

処理が成功しても失敗しても`completed`イベントが送られます。アップロードの処理が終わる前に個々のアラートを処理するのではなく、このイベントを待つことができます。

- 成功時: ペイロードに、そのアップロードによる分析へのAPI URLが含まれます。生成されたアラートもAPIから取得できます。
- 失敗時: ペイロードに、無害化されたエラーメッセージが含まれます。
- GitHub Actionsからのアップロード: ペイロードにワークフロー実行の詳細が含まれ、アップロードを生成した実行と突き合わせられます。

## 提供状況

GitHub.comでパブリックプレビューです。利用するには、Webhookを設定して`code_scanning_analysis`を購読します。GitHub Enterprise Serverでの提供有無は発表に記載がありません。
