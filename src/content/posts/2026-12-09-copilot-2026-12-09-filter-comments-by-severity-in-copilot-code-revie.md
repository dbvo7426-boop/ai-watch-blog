---
title: "GitHub Copilotコードレビューに、重要度によるコメントのフィルターが追加"
description: "リポジトリの新設定で、Copilotコードレビューがプルリクエストに投稿するコメントの重要度を選べるようになりました。軽微な指摘に重要な指摘が埋もれにくくなります。"
pubDate: 2026-12-09
category: copilot
type: news
tags: [GitHub Copilot, コードレビュー, プルリクエスト]
source: https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/
draft: false
importance: medium
---

GitHubは、Copilotコードレビューがプルリクエストに投稿するコメントの重要度を選べる、リポジトリ設定を追加しました。コードレビュー自体を止めずに、優先度の低い提案だけを非表示にできます。GitHubは、軽微な提案のせいで重要なフィードバックを見つけにくい場合に役立つとしています。

## フィルターの選択肢

- **すべてのコメントを表示(既定):** すべての重要度のコメントを投稿します。今までの動作を保つのに変更は不要です。
- **中・高を表示:** 重要度が低いコメントを省きます。
- **高のみ表示:** 重要度が高いコメントだけを投稿します。

## 設定方法

1. リポジトリの設定を開きます。
2. **Copilot**、**Code review**の順に選びます。
3. 「Filter comments by severity」でフィルターを選びます。

設定の変更にはリポジトリの管理者権限が必要です。

## 提供状況

Copilotコードレビューが使えるリポジトリ(Copilot Pro、Pro+、Max、Business、Enterprise)のgithub.comで、一般提供されています。
