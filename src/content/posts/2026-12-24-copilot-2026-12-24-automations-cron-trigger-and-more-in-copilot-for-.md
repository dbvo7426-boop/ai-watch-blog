---
title: "Copilot for JetBrainsにオートメーションのcronトリガーなどを追加"
description: "Copilot for JetBrainsで、インラインチャットの引き継ぎ、プレビュー中のオートメーションのcronトリガー、リモートセッションの新しい開始方法、MCPエリシテーション、プロキシ除外設定が使えるようになりました。"
pubDate: 2026-12-24
category: copilot
type: news
tags: [GitHub Copilot, JetBrains, Automations, MCP, Remote Sessions]
source: https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/
draft: false
importance: medium
---

GitHubは2026年12月24日、JetBrains IDE向けGitHub Copilotの更新を公開しました。インラインチャットの引き継ぎ、オートメーションのスケジュール指定の拡充、リモートセッションの新しい開始方法、MCPエリシテーション対応、プロキシ除外設定が加わります。

## 新機能

- **インラインチャットをCopilot Chatで続行:** 進行中のインラインチャットをCopilot Chatに移せます。未承認の変更も一緒に移り、インラインセッションはチャット履歴に残ります。
- **オートメーション(プレビュー):** cronトリガーで、決まった時刻にタスクを実行できます。実行詳細から、動作中の実行を停止することもできます。
- **リモートセッションの開始:** ホストが許可していれば、接続中のリモート環境でチャットセッションを開始できます。リモートアクセスを有効にすると、他のCopilotクライアントから自分のPC上でセッションを開始できます。「Allow creating new sessions」設定は既定で有効で、こうしたセッションは最初のメッセージ後に共有状態として表示されます。
- **エージェントのリクエスト確認:** Copilotがツールの実行を求めたとき、Commentで拒否理由などのフィードバックを残したり、Copy Commandでコマンドをコピーして確認したりできます。
- **MCPエリシテーション:** ツール呼び出し中にMCPサーバーが入力を求めた場合、チャット内のフォームまたはブラウザーで応答できます。キャンセルや拒否も可能です。
- **プロキシ除外:** 「Settings > GitHub Copilot > Network」の「No proxy for」欄に指定したホスト(社内MCPサーバーなど)には直接接続し、それ以外にはカスタムHTTPプロキシが適用されます。

## 使い勝手と品質

- エージェントモードの選択にAutopilotが表示されます。権限の選択はManual ApprovalsとAllow Allのままで、説明が分かりやすくなりました。
- 「Try again」で、進行中の会話を失わずにリモート環境へ再接続できます。
- 「Load Copilot Sessions」(Tools > GitHub Copilot)で、見当たらないセッションを現在のプロジェクトのチャット履歴に復元できます。
- 繰り返し編集した後や、編集済みファイルを開き直したときのインライン変更レビューが安定しました。チャット操作へのキーボード移動が復旧し、IDEテーマとエディターのカラースキームが異なる場合でも文字が読みやすくなりました。

## 変更点

- Copilotエージェントセッションでの支援付き承認(assisted approvals)が一般提供になりました。
- 共有されたリモートアクセスのセッションはIDE再起動後も保持され、別のデバイスで開くと再開されます。
- エンタープライズの管理設定でサンドボックスを有効にすると、ローカルハーネスは無効になります。

## 未公表の点

プラグインのバージョン番号、対象プラン、料金は発表では示されていません。最新のGitHub Copilotプラグインは、JetBrains Marketplaceから入手できます。
