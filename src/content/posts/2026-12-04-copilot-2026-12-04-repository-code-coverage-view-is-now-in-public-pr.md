---
title: "GitHub Code Qualityにリポジトリのコードカバレッジビューがパブリックプレビューで登場"
description: "デフォルトブランチの行カバレッジ、履歴グラフ、表示専用のカバレッジ目標を確認できる新ビュー。"
pubDate: 2026-12-04
category: copilot
type: news
tags: [GitHub Code Quality, コードカバレッジ, パブリックプレビュー, テスト]
source: https://blog.github.com/changelog/2026-12-04-repository-code-coverage-view-is-now-in-public-preview/
draft: false
importance: medium
---

GitHub Code Qualityに、リポジトリごとの「Code coverage」ビューがパブリックプレビューで追加されました。コードカバレッジは、報告されたソースコードの行のうち、テストが実行した割合を示します。

**ビューの内容**

- 現在のカバレッジ: 最新のレポートに基づく、デフォルトブランチの行カバレッジの割合です。複数のレポートは統合され、複数のレポートでカバーされた行は1回として数えられます。
- カバレッジの履歴: デフォルトブランチの行カバレッジを、直近30日の折れ線グラフで表示します。14日・90日にも切り替えられ、1日1回更新されます。
- カバレッジ目標: 管理者とメンテナーが全体の行カバレッジ目標を設定でき、Code Qualityの結果を見られる人なら誰でも確認できます。表示専用で、マージはブロックしません。

**セットアップ**

リポジトリでGitHub Code Qualityを有効にし、デフォルトブランチからCobertura XML形式のカバレッジレポートをアップロードします。

**提供範囲**

GitHub Enterprise CloudとGitHub Team(データレジデンシー対応のEnterprise Cloudを含む)で利用できます。GitHub Enterprise Serverでは使えません。
