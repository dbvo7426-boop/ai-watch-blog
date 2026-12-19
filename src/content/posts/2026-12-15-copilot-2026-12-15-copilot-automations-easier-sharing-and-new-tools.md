---
title: "Copilot Automations、共有が簡単に&新ツールを追加"
description: "Automationをリポジトリ間でコピー、またはリンクで共有可能に。IssueやPRのアーティファクト操作とブランチ切り替えにも対応しました。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, Automations, クラウドエージェント]
source: https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/
importance: medium
---

Automationsは、プロンプト・トリガー・ツールを組み合わせたワークフローで、許可したツールだけを使ってCopilotがクラウド上で自律的に実行します。

## コピーと共有

- **コピー:** 書き込み権限のある別のリポジトリへAutomationをコピーできます。
- **共有:** リンクを生成すると、他のユーザーが自分のリポジトリへインポートできます。

どちらもトリガー、ツール、プロンプトが保持されます。共有リンクは作成時点のスナップショットで、その後の変更を反映するには新しいリンクが必要です。

## IssueとPRのアーティファクト

Automationから、IssueやプルリクエストのアーティファクトをRead/作成/管理できるようになり、Copilotが成果や調査結果を直接添付できます。たとえば `bug` ラベル付きのIssueが開かれたときに再現を試みて手順と証拠を添付したり、PRがレビュー準備完了になったときにブラウザでテストし、動画を含む結果を添付したりできます。利用するには「Read issue artifacts」「Write issue artifacts」「Read PR artifacts」「Write PR artifacts」のいずれかのツールを追加します。

## ブランチ切り替えツール

実行はデフォルトで1つのブランチに固定されます。プルリクエストをトリガーとする場合はそのPRのブランチ、それ以外はデフォルトブランチから作られるランダム名の新規ブランチです。新しい**Change branch**ツールを使うと、スケジュール実行のたびに同じ長期PRを更新したり、チームのブランチ命名規則に従ったりできます。

## 提供状況

すべての有料Copilotプランの、プライベートおよびinternalリポジトリで利用可能です。github.comのAgentsタブ、GitHub CopilotアプリのAutomationsタブ、Visual Studio CodeのAgentsウィンドウのAutomationsタブから管理できます。
