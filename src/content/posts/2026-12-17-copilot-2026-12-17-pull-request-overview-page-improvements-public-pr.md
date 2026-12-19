---
title: "プルリクエストのOverviewページで、チェックの再実行とレビューの却下が可能に"
description: "パブリックプレビュー中のOverviewページで、失敗したActionsジョブの再実行とレビューの却下ができ、説明の履歴、ブランチ復元、Copilotフィードバックも復活しました。"
pubDate: 2026-12-17
category: copilot
type: news
tags: [GitHub, プルリクエスト, GitHub Actions, コードレビュー, パブリックプレビュー]
source: https://blog.github.com/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/
draft: false
importance: low
---

GitHubは2026年12月17日、新しいプルリクエストのOverviewページを更新しました。

## 失敗したチェックの再実行

展開したChecksリストで、失敗したチェックの横のメニューから「Re-run job」を選びます。対象のGitHub Actionsジョブであれば、チェックの詳細ページを開かずに再実行できます。リポジトリへの書き込み権限が必要です。

## レビューカードからの却下

Commentsで、レビューカード右上の「More actions」メニューから「Dismiss review」を選び、理由を入力します。理由は却下されたレビューに表示されます。マージボックスは不要ですが、レビューを却下する権限が必要です。

## 修正と復活した動作

- **説明の履歴:** 説明欄の「Edited」を選ぶと過去のバージョンを確認できます。最終編集時刻も正しく表示されるようになりました。
- **Copilotフィードバック:** Copilotのレビュー要約に、高評価・低評価で役に立ったかを付けられます。
- **ブランチの復元:** Activityの削除エントリに、削除されたブランチが表示され、可能な場合は「Restore」が使えます。
- **レビュアー一覧:** 候補の読み込みを待ってから表示するため、Copilotなど遅れて出る候補で名前の位置がずれなくなりました。

## 提供範囲

新しいOverviewページはGitHub Free、Team、Enterpriseの各プランでパブリックプレビューです。ヘッダーの「Try the Overview page」から参加でき、同じメニューから従来のOverviewに戻せます。フィードバックはOverviewプレビューのフィードバックディスカッションへ。
