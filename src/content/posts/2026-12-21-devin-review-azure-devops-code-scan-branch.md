---
title: "Devin、Devin ReviewのGitLab・Azure DevOps対応を改善し、Code Scanでブランチ指定が可能に"
description: "Devin ReviewはAzure DevOpsのPRラベルとワークアイテムに対応し、Devinがレビュアーとして再指定されると新しいレビューを始める。ベータのv3 APIでCode Scanの指摘のアクティビティ履歴を取得でき、API作成のスキャンではブランチを指定できる。"
pubDate: 2026-12-21
category: devin
type: news
tags: [Devin, Devin Review, Azure DevOps, Code Scan]
source: https://docs.devin.ai/release-notes/overview
draft: false
importance: low
---

Devinの2026年12月21日付リリースノートには、次の3点が載っています。

**Devin Review**

- GitLabとAzure DevOpsとの互換性が向上しました。Azure DevOpsのプルリクエストのラベルや、既存の接続を通じたワークアイテムに対応します。
- Devinがレビュアーとして再指定されると、新しいDevin Reviewを開始します。

**セキュリティ**

- ベータ版のv3 APIエンドポイントで、組織または企業レベルでCode Scanの指摘のアクティビティ履歴を取得できます。直近最大1,000件のイベントと、参照されるボードのステータス、タグ、ユーザーが含まれます。
- 単一リポジトリのスキャン(Normal、Deep、Threat Model)は、API経由の作成時に`branch`を指定できます。最初の実行と再実行の両方で、そのブランチをチェックアウトします。
