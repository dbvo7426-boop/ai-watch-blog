---
title: "クラウドのAgent Mergeがレビュー対応に拡張、大規模展開も容易に"
description: "クラウド版Agent Mergeがレビュー指摘やコードスキャンアラートにも対応。プルリクエストポリシーで複数リポジトリへ自動的に有効化できます。"
pubDate: 2026-12-15
category: copilot
type: news
tags: [GitHub Copilot, Agent Merge, プルリクエスト, クラウドエージェント]
source: https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/
importance: medium
---

Agent Mergeは、Copilotがプルリクエストを監視し、マージを妨げる問題を自動で修正する機能です。クラウドのほか、GitHub Copilot AppとVisual Studio Codeのローカルでも利用できます。

## 新たに対応した修正対象

クラウド版はこれまで、失敗したActionsワークフローの修正とマージコンフリクトの解消に対応していました。今回から次も扱えます。

- Copilotコードレビューによるレビュー指摘
- 人間のレビュアーによるレビュー指摘
- GitHub Advanced Securityのコードスキャンアラート

有効化の際、Copilotに自動対応させる問題の種類を選べます。該当の問題が起きるとCopilotがクラウド開発環境で作業を開始し、プルリクエストのタイムラインに通知を投稿、進捗はマージボックスで確認できます。

## ポリシーによる自動有効化

プルリクエストポリシーでAgent Mergeを自動的に有効にし、対応する問題を設定できるため、開発者が毎回「Watch and fix」をクリックする必要がなくなります。リポジトリ管理者は、そのリポジトリの対象プルリクエスト全件に有効化できます。組織オーナーは、リポジトリ名やプロパティで対象を選び(ルールセットに近い方式)、1つのポリシーを複数リポジトリに適用できます。

## 課金と提供状況

利用分はプルリクエストを作成したユーザーに課金されます。Copilotライセンスを持たないユーザー(ボットを含む)が作成したプルリクエストは自動では対象になりません。クラウド版Agent Mergeはすべての有料Copilotプランで利用可能です。マージボックスの「Watch and fix」から開始でき、ユーザー設定で自分の全プルリクエストに有効化することもできます。
